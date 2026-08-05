# Errors and Middleware — Deep Dive

## Business errors vs. transport errors

Go Kit draws a hard line between two kinds of failure:

- **Business error** — an expected, domain-level outcome (validation failure, "not found", empty input). This must be encoded *inside* the response struct, not returned as the endpoint's `error`.
- **Transport/infrastructure error** — something went wrong before a response could even be formed (bad JSON, context cancelled, downstream RPC failure). This is returned as the endpoint's `error` and typically maps to a 5xx / gRPC `Internal`.

Why: `httptransport.Server` treats a non-nil `error` from the endpoint as a failure to encode a normal response at all, and routes it to the `ErrorEncoder` (default: plaintext 500). If you return domain errors this way, callers lose the ability to get a well-formed JSON body with a 4xx status.

```go
type uppercaseResponse struct {
	V   string `json:"v"`
	Err string `json:"err,omitempty"` // business error, present but response still "succeeds" at transport level
}

func makeUppercaseEndpoint(svc StringService) endpoint.Endpoint {
	return func(_ context.Context, request interface{}) (interface{}, error) {
		req := request.(uppercaseRequest)
		v, err := svc.Uppercase(req.S)
		if err != nil {
			return uppercaseResponse{v, err.Error()}, nil // endpoint error stays nil
		}
		return uppercaseResponse{v, ""}, nil
	}
}
```

## Mapping business errors to HTTP status codes

If a response implements `StatusCoder` (a project-defined interface, e.g. `StatusCode() int`), a custom `EncodeResponseFunc` can read it and set `w.WriteHeader` accordingly before falling through to JSON encoding — this is how you get 404/422/etc. for domain errors while still using the endpoint's own `error` only for transport failures.

For actual transport failures, provide a custom `ErrorEncoder` via `httptransport.ServerErrorEncoder`:

```go
func encodeError(_ context.Context, err error, w http.ResponseWriter) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(codeFrom(err))
	json.NewEncoder(w).Encode(map[string]interface{}{"error": err.Error()})
}

func codeFrom(err error) int {
	switch err {
	case ErrNotFound:
		return http.StatusNotFound
	case ErrAlreadyExists:
		return http.StatusConflict
	default:
		return http.StatusInternalServerError
	}
}
```

## Full instrumenting middleware with Prometheus

```go
type instrumentingMiddleware struct {
	requestCount   metrics.Counter
	requestLatency metrics.Histogram
	countResult    metrics.Histogram
	next           StringService
}

func (mw instrumentingMiddleware) Uppercase(s string) (output string, err error) {
	defer func(begin time.Time) {
		lvs := []string{"method", "uppercase", "error", fmt.Sprint(err != nil)}
		mw.requestCount.With(lvs...).Add(1)
		mw.requestLatency.With(lvs...).Observe(time.Since(begin).Seconds())
	}(time.Now())
	output, err = mw.next.Uppercase(s)
	return
}

func (mw instrumentingMiddleware) Count(s string) (n int) {
	defer func(begin time.Time) {
		lvs := []string{"method", "count", "error", "false"}
		mw.requestCount.With(lvs...).Add(1)
		mw.requestLatency.With(lvs...).Observe(time.Since(begin).Seconds())
		mw.countResult.Observe(float64(n))
	}(time.Now())
	n = mw.next.Count(s)
	return
}
```

Wiring in `main()`:

```go
fieldKeys := []string{"method", "error"}
requestCount := kitprometheus.NewCounterFrom(stdprometheus.CounterOpts{
	Namespace: "my_group",
	Subsystem: "string_service",
	Name:      "request_count",
	Help:      "Number of requests received.",
}, fieldKeys)
requestLatency := kitprometheus.NewSummaryFrom(stdprometheus.SummaryOpts{
	Namespace: "my_group",
	Subsystem: "string_service",
	Name:      "request_latency_microseconds",
	Help:      "Total duration of requests in microseconds.",
}, fieldKeys)

var svc StringService = stringService{}
svc = loggingMiddleware{logger, svc}
svc = instrumentingMiddleware{requestCount, requestLatency, countResult, svc}
```

## Endpoint-level middleware (rate limiting, circuit breaking)

Endpoint middleware has the shape `func(endpoint.Endpoint) endpoint.Endpoint` and doesn't need to know the concrete request/response types — use it for concerns that apply uniformly regardless of payload:

```go
import (
	"golang.org/x/time/rate"
	"github.com/go-kit/kit/ratelimit"
	"github.com/sony/gobreaker"
	kitbreaker "github.com/go-kit/kit/circuitbreaker"
)

e := makeUppercaseEndpoint(svc)
e = ratelimit.NewErroringLimiter(rate.NewLimiter(rate.Every(time.Second), 1))(e)
e = kitbreaker.Gobreaker(gobreaker.NewCircuitBreaker(gobreaker.Settings{}))(e)
```

Chain several at once with `endpoint.Chain`:

```go
e := endpoint.Chain(
	loggingEndpointMiddleware,
	rateLimitMiddleware,
	circuitBreakerMiddleware,
)(makeUppercaseEndpoint(svc))
```

Order matters: the first middleware in `Chain` is outermost and runs first on the way in, last on the way out.
