---
name: go-kit
description: Use when building microservices (or "elegant monoliths") in Go with the Go Kit toolkit. Invoke to structure business logic behind a Service interface, wire the Endpoint layer, implement HTTP/gRPC Transports, and layer in middleware for logging, metrics, tracing, rate limiting, and circuit breaking. Also covers service discovery/load balancing via the sd package.
license: MIT
metadata:
  author: https://github.com/go-kit/kit
  version: "1.0.0"
  domain: language
  triggers: Go Kit, gokit, Go microservices, endpoint.Endpoint, httptransport, grpctransport, stringsvc, addsvc
  role: specialist
  scope: implementation
  output-format: code
  related-skills: java-architect, spring-boot-engineer
---

# Go Kit

Toolkit for building microservices in Go. Go Kit is not a framework — it has "few opinions, lightly held." It fills gaps the standard library leaves around RPC safety, observability, and infrastructure integration, so business logic stays in plain Go interfaces. It only targets RPC-style messaging; it is not for pub/sub or CQRS.

## Core Workflow

Every Go Kit service is built in this order, and layers must not be skipped or collapsed:

1. **Service** — define the business logic as a plain Go interface, with a concrete implementation that has zero knowledge of transport, RPC, or middleware.
2. **Endpoint** — wrap each service method in an `endpoint.Endpoint` adapter (`func(ctx, request interface{}) (response interface{}, err error)`), with a request/response struct per method.
3. **Transport** — bind endpoints to a wire protocol (HTTP, gRPC, Thrift, NATS) via encode/decode functions. Transport code only marshals/unmarshals; it holds no business logic.
4. **Middleware** — wrap the Service (business-domain concerns: logging, auth, business metrics) and/or wrap the Endpoint (transport-domain concerns: rate limiting, circuit breaking, per-call tracing).
5. **Wire in `main()`** — construct the concrete service, apply middleware innermost-out, build endpoints from the wrapped service, attach transports, and start listening.

Never let a later layer leak into an earlier one — no `http.Request` in the Service layer, no business logic in a decode/encode function.

## The Three Layers

```
Transport  →  Endpoint  →  Service
(HTTP/gRPC)   (RPC-shaped)  (business logic, plain Go)
```

**Service** — the interface your domain code implements. No context, no errors-as-transport-codes, just the operation:

```go
type StringService interface {
	Uppercase(string) (string, error)
	Count(string) int
}

type stringService struct{}

func (stringService) Uppercase(s string) (string, error) {
	if s == "" {
		return "", ErrEmpty
	}
	return strings.ToUpper(s), nil
}

func (stringService) Count(s string) int { return len(s) }

var ErrEmpty = errors.New("empty string")
```

**Endpoint** — one request/response struct pair per method, one adapter per method. The adapter's only job is to type-assert the request and call the service:

```go
type uppercaseRequest struct{ S string `json:"s"` }
type uppercaseResponse struct {
	V   string `json:"v"`
	Err string `json:"err,omitempty"`
}

func makeUppercaseEndpoint(svc StringService) endpoint.Endpoint {
	return func(_ context.Context, request interface{}) (interface{}, error) {
		req := request.(uppercaseRequest)
		v, err := svc.Uppercase(req.S)
		if err != nil {
			return uppercaseResponse{v, err.Error()}, nil
		}
		return uppercaseResponse{v, ""}, nil
	}
}
```

Business errors go **in the response struct** (`Err string`), not as the endpoint's `error` return — the endpoint's `error` is reserved for transport-level failure. This is the detail people get wrong most often; see `references/errors-and-middleware.md`.

**Transport (HTTP example)** — decode reads the wire format into the request struct, encode writes the response struct back out. Nothing else happens here:

```go
func decodeUppercaseRequest(_ context.Context, r *http.Request) (interface{}, error) {
	var request uppercaseRequest
	if err := json.NewDecoder(r.Body).Decode(&request); err != nil {
		return nil, err
	}
	return request, nil
}

func encodeResponse(_ context.Context, w http.ResponseWriter, response interface{}) error {
	return json.NewEncoder(w).Encode(response)
}

// in main():
uppercaseHandler := httptransport.NewServer(
	makeUppercaseEndpoint(svc),
	decodeUppercaseRequest,
	encodeResponse,
)
http.Handle("/uppercase", uppercaseHandler)
```

For gRPC/Thrift, the same shape applies but decode/encode convert to/from generated protobuf/IDL types instead of JSON — see `references/transport-grpc.md`.

## Middleware Pattern

Middleware wraps an interface of the same type it decorates, holding a reference to `next`, and every method follows the same `defer func(begin time.Time){...}(time.Now())` shape. Compose by reassigning the `svc` variable — order matters, outermost-applied-last runs first:

```go
type loggingMiddleware struct {
	logger log.Logger
	next   StringService
}

func (mw loggingMiddleware) Uppercase(s string) (output string, err error) {
	defer func(begin time.Time) {
		mw.logger.Log("method", "uppercase", "input", s, "output", output, "err", err, "took", time.Since(begin))
	}(time.Now())
	output, err = mw.next.Uppercase(s)
	return
}

// main():
var svc StringService = stringService{}
svc = loggingMiddleware{logger, svc}
svc = instrumentingMiddleware{requestCount, requestLatency, countResult, svc}
```

Use **service-level middleware** for anything that should read/reason about business-domain values (input strings, counts, domain errors). Use **endpoint-level middleware** (`endpoint.Middleware`, i.e. `func(endpoint.Endpoint) endpoint.Endpoint`) for generic, transport-agnostic concerns that don't need typed access to the request — rate limiting (`ratelimit` package), circuit breaking (`circuitbreaker` package, wraps gobreaker/hystrix), auth token checks, per-request tracing spans. Endpoint middleware composes via `endpoint.Chain(outer, ...middlewares)`.

## Observability

- **Logging** — `log.Logger` interface, structured key-value pairs (`logfmt` or JSON). Never use the stdlib `log` package directly inside service/endpoint code; accept a `log.Logger` and log via middleware, not inline in business logic.
- **Metrics** — `metrics.Counter` / `metrics.Histogram` / `metrics.Gauge` interfaces, backend-agnostic (Prometheus, statsd, dogstatsd, expvar, InfluxDB adapters exist). Wire counters/histograms in `main()`, pass them into an `instrumentingMiddleware`, tag with `.With("method", ..., "error", ...)` label pairs before `.Add()`/`.Observe()`.
- **Tracing** — `tracing/opentracing` or `tracing/opencensus` packages provide endpoint middleware that starts/finishes spans and propagates context across transport boundaries automatically.

## Service Discovery & Load Balancing

The `sd` package abstracts service registries (Consul, etcd, ZooKeeper, DNS SRV, Eureka) behind a common `sd.Instancer`. Pair it with the `lb` package (`lb.NewRoundRobin` / `lb.NewRandom`) to turn a set of discovered instances into a single `endpoint.Endpoint` a caller can invoke without knowing which instance served it. Combine with `sd.NewEndpointer` + a factory function that builds an endpoint per discovered instance, then feed the endpointer into the load balancer.

## Anti-Patterns to Avoid

- Business logic in a decode/encode function or an HTTP handler — it belongs only in the Service implementation.
- Returning business errors as the endpoint's `error` — that field is for transport/infrastructure failures (a non-nil `error` from an HTTP endpoint typically becomes a 5xx). Put domain errors in the response struct's own error field and translate them explicitly in an `ErrorEncoder`.
- One giant request/response struct shared across methods — each method gets its own, even if it duplicates a field.
- Reaching for Go Kit for pub/sub, event sourcing, or CQRS — it is explicitly scoped to RPC-style request/response only.
- Skipping the Endpoint layer "to save boilerplate" — it's what makes the service transport-agnostic and testable without spinning up HTTP.
- Doing `http.ListenAndServe` setup or dependency wiring anywhere but `main()` (or a dedicated composition root) — every layer above should be constructible and testable in isolation.

## References

- `references/errors-and-middleware.md` — full error-handling conventions (business vs transport errors, `ErrorEncoder`, `StatusCoder`) and the complete instrumenting-middleware example with Prometheus wiring.
- `references/transport-grpc.md` — gRPC transport wiring (`grpctransport.NewServer`/`NewClient`), converting between protobuf types and domain request/response structs.
