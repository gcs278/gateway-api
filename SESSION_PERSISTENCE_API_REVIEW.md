# Session Persistence API Review

**Goal**: Assess any current problematic API designs of the session persistence Experimental API before we go GA

**Reference:**

```yaml
sessionPersistence:
  # Absolute lifetime of the session.
  # Type: Duration (GEP-2257): ^([0-9]{1,5}(h|m|s|ms)){1,4}$
  # Optional.
  # Required when cookie.lifetimeType is Permanent.
  # Support:
  #   Core     when cookie.lifetimeType: Permanent
  #   Extended when cookie.lifetimeType: Session, or type: Header
  absoluteTimeout: 30s

  # Union discriminator. Default: Cookie.
  # Enum: Cookie | Header
  # Support: Core for Cookie; Extended for Header.
  type: Cookie

  # Cookie-specific configuration. Only valid when type: Cookie.
  # Support: Core.
  cookie:
    # Optional. If omitted, a unique cookie name SHOULD be generated.
    # Type: CookieName (RFC 6265 token), 1-256 characters.
    # Pattern: ^[A-Za-z0-9!#$%&'*+\-.^_`|~]+$
    # Support: Core.
    name: x-gateway-session

    # Optional. Default: "/".
    # Max length: 1024.
    # Support: Extended.
    path: /

    # Optional. Default: Session.
    # Enum: Session | Permanent
    # Support: Core.
    lifetimeType: Session
    # Session:   cookie MUST NOT contain Expires or Max-Age.
    #            absoluteTimeout, if set, is tracked by the gateway.
    # Permanent: cookie MUST contain Expires or Max-Age.
    #            absoluteTimeout is required and drives those attributes.

  # Header-specific configuration. Only valid when type: Header.
  # Support: Extended.
  # Uncomment this block for header-based persistence.
  # header:
  #   # Required when type: Header.
  #   # Type: HeaderName (RFC token), 1-256 characters.
  #   # Pattern: ^[A-Za-z0-9!#$%&'*+\-.^_`|~]+$
  #   # Support: Core within the Extended Header feature.
  #   name: x-session-id
```

## Potential Problem 1: Envoy LifetimeType Coupling

**Envoy has one TTL knob, but the API needs two independent behaviors:** client-side cookie expiry and server-side session expiry.

- `Permanent`: cookie MUST have `Expires`/`Max-Age`; `absoluteTimeout` drives them. Client-side expiry.
- `Session`: cookie MUST NOT have `Expires`/`Max-Age`; `absoluteTimeout` must be enforced server-side.

Envoy's `CookieBasedSessionState` exposes only `cookie.ttl`, which controls both:

| `ttl` | `Max-Age` | Embedded `expires` | Result |
| :---- | :---- | :---- | :---- |
| non-zero | yes | yes, validated server-side | Permanent with both |
| zero | no | no | Session with no timeout |

With `ttl != 0`, Envoy adds `Max-Age=ttl` and embeds `expires = now + ttl` in the cookie value, rejecting replayed expired cookies. With `ttl == 0`, it does neither.

**So Envoy cannot express Session + `absoluteTimeout`:** setting `ttl` to get the embedded expiry also adds `Max-Age`, making it Permanent; setting `ttl: 0` leaves no server-side timeout. That is why GEP-1619 lists Envoy as not supporting `SessionCookieAbsoluteTimeout`, despite its server-side replay check.

HAProxy does not have this problem because its knobs are independent: `maxlife` for server-side expiry and `attr Max-Age=...` for the client-side attribute. Envoy's single TTL couples the two.

## Potential Problem 2: AbsoluteTimeout on Header

The API allows `absoluteTimeout` with `type: Header` (Extended), but headers have no client-side expiry, so the gateway must enforce it server-side. No current dataplane does: Envoy's `HeaderBasedSessionState` has no TTL, and GEP-1619 marks HAProxy and NGINX as not supporting header persistence at all. There is also no conformance test for this combination; the header test does not set `absoluteTimeout`. The configuration is valid but likely to be ignored.

```yaml
sessionPersistence:
  type: Header
  header:
    name: x-session-id
  absoluteTimeout: 30s
```

## Potential Problem 3: AbsoluteTimeout+Session Lack of Support

`lifetimeType: Session` plus `absoluteTimeout` requires the gateway to enforce the timeout server-side while keeping the cookie a session cookie (no `Expires`/`Max-Age`). Of Envoy, HAProxy, and NGINX, **only HAProxy has a native primitive**: `cookie ... maxlife` embeds the issue date in the cookie value and ignores the cookie after the absolute lifetime.

Envoy cannot because its single TTL also sets `Max-Age` (lifetime coupling). NGINX Plus only has client-side `sticky cookie expires`, and `sticky learn` is backend-initiated; NGINX OSS has no cookie persistence. The API still exposes this as the Extended `SessionCookieAbsoluteTimeout` feature, so most dataplanes cannot claim it.

Gateway API config:

```yaml
sessionPersistence:
  type: Cookie
  cookie:
    lifetimeType: Session
  absoluteTimeout: 30s
```

## Potential Problem 4: AbsoluteTimeout is Overloaded

A single `absoluteTimeout` field means different things depending on `lifetimeType` and `type`:

| Mode | Enforced by | Mechanism | Support |
| :---- | :---- | :---- | :---- |
| Cookie + `Permanent` | Client | `Expires`/`Max-Age` | Core |
| Cookie + `Session` | Gateway | Server-side tracking or embedded expiry | Extended |
| Header | Gateway | Server-side tracking or embedded expiry | Extended, no known dataplane |

So the same value can select a client-side cookie attribute, a server-side session check, or an unimplemented header check. The observable behavior differs too: a Permanent cookie is dropped by the browser at expiry, while a Session cookie keeps being sent and must be rejected by the gateway. An implementation may also validate a Permanent cookie server-side, so the field can be enforced by both client and server. One field carries three support levels and several different mechanisms.

Example: the same `absoluteTimeout: 30s` means "set `Max-Age=30`" here:

```yaml
sessionPersistence:
  type: Cookie
  absoluteTimeout: 30s
  cookie:
    lifetimeType: Permanent
```

and "track the session for 30s and reject the old cookie" here:

```yaml
sessionPersistence:
  type: Cookie
  absoluteTimeout: 30s
  cookie:
    lifetimeType: Session
```
