# The sourced middleware set

v1.middleware adopts CORS, real client IP, and compression as declared dependencies
(`go-web-sdk/context/middleware-sourcing.md` holds the sourcing convention). Rate limiting has
landed as `go-web-sdk/middleware/rate-limit`.

## Rate limiting's next release

rate-limit's main carries, untagged since v0.5.0, the go-web-sdk v0.18.0 requirement; its next
release tags it.

## CORS

CORS's trigger is the first client served cross-origin, such as an external client or a
Pages-hosted page that calls a service. v1.client.reference's embedded client is same-origin and
sends no cross-origin requests (`web-client.md`). The trigger has fired: spike-html-apps' external
client calls two services. It needed:

- one allowed-origins list shared by the CORS middleware and the NATS WebSocket listener;
- Authorization and Content-Type allowed;
- a preflight on every upload sent with a progress listener;
- the caller naming the methods.

rs/cors reads an empty list as admitting every origin, which the spike's wrapper turns into a
pass-through. rs/cors's latest tag is v1.11.1 while its main stays active, with #220 (credentialed
wildcard) and #222 (malformed origins) open. jub0bs/cors is the alternative to weigh, and herald's
CORS middleware (`HERALD_CORS_*`) is prior art.

## Real client IP and compression

Neither has a live consumer, so each waits for one, and becomes a v1.middleware task when its
trigger fires:

- **Real client IP**: a reverse proxy in front of the service (v1.deployment), or a consumer beyond
  logging that needs a trusted client identity, such as geo-blocking, per-client abuse detection, or
  an audit trail keyed on IP. Until then `RemoteAddr` serves the request logger, the recoverer, and
  rate limiting's key.
- **Compression**: a response large enough to pay for the wrapping and content negotiation, such as
  the data layer's paginated lists once more domains exist, or a bulk admin export.
