This protocol is used by the `sRPC` client and server to transmit single messages over the streams.

Each message has a 4 byte header with an int32 (lowest byte first) encoded length of the message itself. The request message that is sent on the wire looks like this:

```protobuf
message NetworkRequest {
	// the name of the api function to request
	string api_function = 1;
	// the request object with the data
	google.protobuf.Any request = 2;
	// the token to identify the response with the request
	int64 token = 3;
}
```

The `api_function` defines the RPC call. This is inherited from the service declaration in the proto file. The argument of this RPC call is packed in `request`.

The response message that is sent on the wire looks like this:

```protobuf
message NetworkResponse {
	// the response object with the data
	google.protobuf.Any response = 2;
	// the token to identify this response
	int64 token = 3;
}
```

## Token

Both request and response send a single int64 token. This is used to identify the response with the request. The tokens are created from the client at the same time when the request is created. The server put the same token from the request in the response.

The current implementation increments the token with each request but there is no need to do so. The tokens can be reused but there should never two messages with the same token at the same time (this will confuse the client).
