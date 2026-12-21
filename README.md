# Gumlet

This library provides convenient access to the Gumlet REST API from Go.

The full API of this library can be found in [api.md](./api.md).

<br />

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [API Reference](./api.md)
- [Signed uploads](#signed-uploads)
- [Authentication](#authentication)
- [File uploads](#file-uploads)
- [Errors](#errors)
- [Client Options](#client-options)
- [Request Options](#request-options)
- [Retries and Timeouts](#retries-and-timeouts)
- [Webhooks](#webhooks)
- [Raw responses](#raw-responses)
- [Undocumented requests](#undocumented-requests)
- [Helpers](#helpers)
- [Logging](#logging)
- [Requirements](#requirements)

<br />

## Installation

```sh
go get github.com/gumlet/golang-sdk
```

<br />

## Usage

```go
package main

import (
	"context"
	"fmt"
	"os"

	sdk "github.com/gumlet/golang-sdk"
	"github.com/gumlet/golang-sdk/option"
)

func main() {
	client := sdk.NewClient(
		option.WithAPIKey(os.Getenv("API_KEY")),
	)

	videoAsset, err := client.VideoAssets.New(context.Background(), sdk.VideoAssetNewParams{
		Input:       sdk.F[string]("http://devimages.apple.com/iphone/samples/bipbop/bipbopall.m3u8"),
		WorkspaceID: sdk.F[string]("<your workspace id>"),
		Format:      sdk.F[sdk.VideoAssetNewParamsFormat](sdk.VideoAssetNewParamsFormat("ABR")),
		Title:       sdk.F[string]("Example Title"),
	})
	if err != nil {
		panic(err)
	}

	fmt.Println(videoAsset)
}
```

The examples in the following sections assume a `client` configured as shown above.

See the [API reference](./api.md) for every available operation.

<br />

## Signed uploads

Some methods ask the API for a pre-signed URL and send a file to it. The URL's query is its own credential and points at another host, so the upload is built from nothing: it carries the file and the headers the response names, never the client's credentials, default headers or query, middleware or cookie jar, and a redirect is not followed. It takes the client's network setup only when that is a plain `*http.Transport`, which it clones for its proxy and TLS settings. A `RoundTripper` or `option.WithHTTPClient` client of your own may add headers of its own to whatever it sends, so the upload never goes through one unless you mark it (below), and uses a transport of its own and the proxy settings in the environment instead.

An `*os.File` over a regular file with a non-zero size and blocks on disk is sent from the disk as the upload goes out rather than read into memory first, from where the file stands to its end, and a retry reads it again; the file is left at its end and never closed. Its size and modification time are taken when the call starts, and the upload stops with an error rather than send other bytes when either has changed before it has all gone out, or the file ends early. Any other `io.Reader`, such as a `bytes.Reader`, a pipe, a terminal, a file under `/proc` or `/sys` (whose stated size is not what it holds) or a type wrapping an `*os.File`, is read into memory once, before the first request.

When your own `RoundTripper` or `HTTPClient` is how your application reaches the network (a proxy or TLS setup only it knows), also implement `option.SignedUploadTransport` on it, and signed uploads are sent through it. Implement it only on one that sends each request as it is handed over and follows no redirect: every header it adds reaches the upload host, and a redirect it follows re-sends the file to a host the API never named. The SDK fails the upload only when it can see that redirect, as in the response of an `*http.Client`. A type that embeds a marked one is marked too, since embedding promotes the method. Without a request timeout, each upload attempt through it fails after 10 minutes without progress, and the SDK gives up on an attempt whose timeout or cancel came even if your code ignores the request's context, leaving that attempt to finish in your code. Marking `http.DefaultTransport` has no effect: the process's transport is never lent to an upload, nor is one of its type that cannot be compared with it, such as a func.

<br />

## Authentication

Pass credentials to the generated client constructor. Environment variables are read automatically when supported by the target runtime.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithAPIKey` | `func(string) option.RequestOption` | - | Credential for the API_KEY client option. Defaults to API_KEY. |

Declared schemes:

- `API_KEY` bearer token

<br />

## File uploads

A file field is `param.Field[io.Reader]`. The part's file name comes from the reader's `Filename() string` method, or else its `Name() string` method, as an `*os.File` from `os.Open` has (only the base name is sent), and is `anonymous_file` otherwise. Its content type comes from a `ContentType() string` method, and is `application/octet-stream` otherwise. `sdk.FileParam(reader, filename, contentType)` wraps any reader with both, already as a field.

```go
channelViewer, err := client.ChannelViewers.InviteCsv(context.Background(), "videoWorkspaceId", sdk.ChannelViewerInviteCsvParams{
	ViewersCsv: sdk.F[io.Reader](strings.NewReader("")),
})
if err != nil {
	panic(err)
}

fmt.Println(channelViewer)

// imports: "context", "fmt", "io", "strings", sdk "github.com/gumlet/golang-sdk"
```

<br />

## Errors

Non-success responses return generated API errors. Error objects expose status, headers, response body, and request metadata where the target runtime supports it. When a request times out, the call fails with a `*sdk.TimeoutError`, which `errors.As` finds. That covers a timeout the SDK set (`option.WithRequestTimeout`, a configured timeout, or the bound on reading a response body), whose length is its `Duration`, and a timeout the transport reports (connecting, the TLS handshake, or the default HTTP client's 10-minute wait for response headers), whose `Duration` is zero. It unwraps to the failure the timeout caused, so `errors.Is(err, context.DeadlineExceeded)` still matches, as does an `errors.As` to the transport's `*url.Error` when the transport is what failed (a type assertion on the returned error no longer finds it); `TimeoutError` is itself a `net.Error` whose `Timeout()` is true. A cancellation or deadline of your own `context.Context` is returned as the context's error, not as a `TimeoutError`.

```go
videoAsset, err := client.VideoAssets.New(context.Background(), sdk.VideoAssetNewParams{
	Input:       sdk.F[string]("http://devimages.apple.com/iphone/samples/bipbop/bipbopall.m3u8"),
	WorkspaceID: sdk.F[string]("<your workspace id>"),
	Format:      sdk.F[sdk.VideoAssetNewParamsFormat](sdk.VideoAssetNewParamsFormat("ABR")),
	Title:       sdk.F[string]("Example Title"),
})
if err != nil {
	var apiErr *sdk.Error
	if errors.As(err, &apiErr) {
		fmt.Println(apiErr.StatusCode, apiErr.JSON.RawJSON())
	}
	panic(err)
}

// imports: "context", "errors", "fmt", sdk "github.com/gumlet/golang-sdk"
```

Documented error statuses: `400`, `401`, `402`, `403`, `404`, `413`, `422`, `500`.

<br />

## Client Options

Configure the generated client by setting any of these options when you create it.

```go
client := sdk.NewClient(
	option.WithBaseURL("https://api.example.com"),
	option.WithMaxRetries(2),
	option.WithRequestTimeout(60*time.Second),
)

// imports: sdk "github.com/gumlet/golang-sdk", "github.com/gumlet/golang-sdk/option", "time"
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithAPIKey` | `func(string) option.RequestOption` | `os.Getenv("API_KEY")` | Credential for the API_KEY client option. |
| `option.WithEnvironmentProduction` | `func() option.RequestOption` | - | Select the production API environment. |
| `option.WithBaseURL` | `func(string) option.RequestOption` | `os.Getenv("GUMLET_BASE_URL")` | Override the default API base URL. |
| `option.WithRequestTimeout` | `func(time.Duration) option.RequestOption` | - | Maximum time to wait for each request attempt. |
| `option.WithMaxRetries` | `func(int) option.RequestOption` | `2` | Number of retries for temporary failures. |
| `option.WithHTTPClient` | `func(option.HTTPClient) option.RequestOption` | - | Custom HTTP client or transport implementation. |

<br />

## Request Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `option.WithHeader` | `func(string, string) option.RequestOption` | - | Set a per-request header. |
| `option.WithQuery` | `func(string, string) option.RequestOption` | - | Set a per-request query parameter. |
| `option.WithRequestBody` | `func(string, any) option.RequestOption` | - | Override the serialized request body and content type. |
| `option.WithResponseInto` | `func(**http.Response) option.RequestOption` | - | Capture the raw HTTP response. |
| `option.WithResponseBodyInto` | `func(any) option.RequestOption` | - | Override the response deserialization target. |

<br />

## Retries and Timeouts

Generated clients support request timeouts and retry temporary failures such as network errors, 408, 409, 429, and 5xx responses. Retry delays honor `Retry-After` headers when present. Tune the retry and timeout client options shown above, or override them per request.

<br />

## Webhooks

The webhook helper verifies the signature of each delivery your server receives, then decodes its body into a typed event. Pass it the request body exactly as it arrived, before any JSON parsing, together with the request headers: the signature covers the raw body, so one that was parsed and re-serialized fails verification. A delivery whose signature does not verify is rejected before it is decoded.

```go
// `payload` is the raw request body; `r` is the *http.Request it arrived on.
event, err := client.Webhooks.Unwrap(payload, r.Header)
if err != nil {
	// The signature did not verify, or the payload did not decode.
}
```

The signing secret comes from the client's `option.WithWebhookSecret` option, which defaults to the `GUMLET_WEBHOOK_SECRET` environment variable. Pass `option.WithWebhookSecret(secret)` to use a different secret for one call.

The same resource also has:

- `client.Webhooks.VerifySignature(payload, r.Header, secret, time.Now())` checks a delivery's signature, and fails when it does not verify.
- `client.Webhooks.ParseUnsafe(payload)` decodes a body into a typed event without checking its signature. Use it only for a body verified elsewhere, or in tests.

<br />

## Raw responses

Pass `option.WithResponseInto` to capture the `*http.Response` a call received, alongside the value it returns:

```go
var httpResponse *http.Response
videoAsset, err := client.VideoAssets.New(context.Background(), sdk.VideoAssetNewParams{
	Input:       sdk.F[string]("http://devimages.apple.com/iphone/samples/bipbop/bipbopall.m3u8"),
	WorkspaceID: sdk.F[string]("<your workspace id>"),
	Format:      sdk.F[sdk.VideoAssetNewParamsFormat](sdk.VideoAssetNewParamsFormat("ABR")),
	Title:       sdk.F[string]("Example Title"),
}, option.WithResponseInto(&httpResponse))
if err != nil {
	panic(err)
}

fmt.Println(videoAsset)
fmt.Println(httpResponse.StatusCode, httpResponse.Header)

// imports: "context", "fmt", "github.com/gumlet/golang-sdk/option", "net/http", sdk "github.com/gumlet/golang-sdk"
```

The response body has already been read into the returned value. To decode it into a type of your own instead, pass `option.WithResponseBodyInto(&dst)`.

<br />

## Undocumented requests

For an endpoint the SDK has no method for, call the client’s `Get`, `Post`, `Put`, `Patch` or `Delete`, or `Execute` with any method, with a path relative to the base URL. A params value that is not one of the SDK’s params types is sent as a JSON body, and the response is decoded into the value you point at:

```go
var result map[string]any
err := client.Post(context.TODO(), "/undocumented/endpoint", map[string]any{"name": "value"}, &result)
if err != nil {
	panic(err)
}
fmt.Println(result)

// imports: "context", "fmt"
```

These calls go through the client’s authentication, retries and timeouts like any generated method. To send what the document does not describe on a generated call, pass request options to it: `option.WithJSONSet(key, value)` sets a property of the JSON body, `option.WithQuery(key, value)` a query parameter, and `option.WithHeader(key, value)` a header.

<br />

## Helpers

- Use the generated `F`, `Null`, `Raw`, `Int`, `String`, `Float`, `Bool`, and `FileParam` helpers when setting optional params.

<br />

## Logging

- Wrap the HTTP client with `option.WithMiddleware(...)` to add request logging or tracing.

<br />

## Requirements

- Go 1.22 or newer

Powered by Scalar.
