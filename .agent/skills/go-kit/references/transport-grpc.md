# gRPC Transport — Deep Dive

The gRPC transport mirrors the HTTP transport shape exactly — same `endpoint.Endpoint`, different encode/decode pair, plus a `grpctransport.Server` per method and a generated service registration.

## Layout

1. Define the service in `.proto`, generate Go stubs (`protoc` + `protoc-gen-go` + `protoc-gen-go-grpc`).
2. Reuse the *same* Service interface and Endpoint layer already built for HTTP — this is the point of the architecture: transports are additive, not duplicative.
3. Write `encodeGRPCRequest`/`decodeGRPCRequest` (and response equivalents) that convert between the domain request/response structs and the generated protobuf types.
4. Implement the generated gRPC server interface with a thin adapter that delegates to `grpctransport.Server.ServeGRPC`.

## Example

```go
type grpcServer struct {
	uppercase grpctransport.Handler
	count     grpctransport.Handler
	pb.UnimplementedStringServiceServer
}

func NewGRPCServer(svc StringService) pb.StringServiceServer {
	return &grpcServer{
		uppercase: grpctransport.NewServer(
			makeUppercaseEndpoint(svc),
			decodeGRPCUppercaseRequest,
			encodeGRPCUppercaseResponse,
		),
		count: grpctransport.NewServer(
			makeCountEndpoint(svc),
			decodeGRPCCountRequest,
			encodeGRPCCountResponse,
		),
	}
}

func (s *grpcServer) Uppercase(ctx context.Context, req *pb.UppercaseRequest) (*pb.UppercaseReply, error) {
	_, resp, err := s.uppercase.ServeGRPC(ctx, req)
	if err != nil {
		return nil, err
	}
	return resp.(*pb.UppercaseReply), nil
}

func decodeGRPCUppercaseRequest(_ context.Context, grpcReq interface{}) (interface{}, error) {
	req := grpcReq.(*pb.UppercaseRequest)
	return uppercaseRequest{S: req.S}, nil
}

func encodeGRPCUppercaseResponse(_ context.Context, response interface{}) (interface{}, error) {
	resp := response.(uppercaseResponse)
	return &pb.UppercaseReply{V: resp.V, Err: resp.Err}, nil
}
```

## Client side

`grpctransport.NewClient` produces an `endpoint.Endpoint` from a `grpc.ClientConn` — callers on the consuming service treat a remote gRPC method exactly like any other endpoint, which means the same endpoint-level middleware (rate limiting, circuit breaking, retries via `sd`/`lb`) applies uniformly whether the endpoint is local or remote:

```go
conn, _ := grpc.Dial(addr, grpc.WithInsecure())
uppercaseEndpoint := grpctransport.NewClient(
	conn,
	"pb.StringService",
	"Uppercase",
	encodeGRPCUppercaseRequest,
	decodeGRPCUppercaseResponse,
	pb.UppercaseReply{},
).Endpoint()
```

## Error semantics differ from HTTP

gRPC has its own status-code model (`codes.NotFound`, `codes.InvalidArgument`, etc.) via `google.golang.org/grpc/status`. Map domain errors to gRPC status codes in the encode step rather than embedding an `Err string` field in the protobuf response, since gRPC clients expect errors as part of the RPC status, not the payload — this is the one place the HTTP convention ("errors live in the response struct") does not carry over verbatim. Keep the Service and Endpoint layers transport-agnostic; do this translation only in the gRPC-specific encode/decode functions.
