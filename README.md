# Open-API-Kundenbeziehung Implementation

Alpha reference server for the Open API Kundenbeziehung, written in Java 25 with Spring Boot 3.5. It sits behind an nginx proxy that terminates TLS and checks client certificates, and it runs its own OAuth 2.0 authorization server.

This server implements the older process-based API (v1): one onboarding process per `processId`, with a fixed endpoint per step. It does not follow the resource-based v2 spec in `Open-API-Kundenbeziehung` yet.

## What's implemented

All routes live under `/onboarding` in `OnboardingController`:

| Step | Endpoint |
| --- | --- |
| Start a process | `POST /onboarding/initialization` |
| Product selection | `PUT`/`GET /onboarding/{processId}/product-selection` |
| Consent | `PUT`/`GET /onboarding/{processId}/consent` |
| Self declaration | `PUT`/`GET /onboarding/{processId}/self-declaration` |
| Base data | `PUT`/`GET /onboarding/{processId}/base-data` |
| Financial profile | `PUT`/`GET /onboarding/{processId}/financial-profile` |
| Identification | `PUT`/`GET /onboarding/{processId}/identification` |
| Background checks | `GET /onboarding/{processId}/background-checks` |
| Contract acceptance | `PUT`/`GET /onboarding/{processId}/contract-acceptance` |
| Signature | `PUT`/`GET /onboarding/{processId}/signature` |
| Metadata and audit trail | `GET /onboarding/{processId}/metadata` |

Some caveats:

- Sessions are kept in memory (`OnboardingStore`) and are gone after a restart.
- Background checks are stubbed. The endpoint always returns "passed" with low risk.
- There is no validation of step order or payload content yet.

## Security setup

- **nginx** (`infra/nginx/nginx.conf`) listens on 443, requires a client certificate signed by the CA in `infra/certs/ca-bundle.pem`, and forwards the certificate to the app in `X-SSL-*` headers. Port 80 redirects to HTTPS.
- **mTLS filter** (`config/mtls`) only trusts those headers when the request comes from a proxy in the trusted ranges (`openapi.mtls.trusted-proxies`). Requests from anywhere else that carry the headers are rejected.
- **Authorization server** (`config/auth`) is Spring Authorization Server with PAR, PKCE, JARM-signed authorization responses and certificate-bound access tokens (the `cnf.x5t#S256` claim). One client, `demo-tpp`, is registered in memory in `RegisteredClientLoader`.
- **Resource server**: every `/onboarding/**` route needs a valid JWT access token.

The authorization code flow isn't usable end to end yet. Spring Security points to `/login`, but there's no login page in `src/main/resources/templates`.

## Running it

### With Docker

1. Generate the dev certificates as described in `infra/certs/README.md`. They are gitignored.
2. Add the host entry:
   ```
   127.0.0.1  api.openapi.local
   ```
3. Start it:
   ```bash
   docker compose up --build
   ```

The API is then reachable at `https://api.openapi.local`. Requests without a client certificate fail the TLS handshake, and requests with a certificate but no access token get a 401.

### Without Docker

You need JDK 25.

```bash
cd api
./mvnw spring-boot:run -Dspring-boot.run.arguments=--openapi.mtls.enabled=false
```

The app listens on port 8080. Turning off mTLS is required here, because without nginx in front no request carries a verified certificate and the filter would reject everything.

## Configuration

Settings live in `api/src/main/resources/application.yml`:

| Property | Default | Purpose |
| --- | --- | --- |
| `openapi.auth-server.issuer` | `https://api.openapi.local` | Issuer in tokens and discovery metadata |
| `openapi.mtls.enabled` | `true` | Turns the client certificate filter on or off |
| `openapi.mtls.require-client-cert` | `true` | Reject requests without a verified certificate |
| `openapi.mtls.trusted-proxies` | localhost and private ranges | Where `X-SSL-*` headers are accepted from |

In Docker Compose, `OPENAPI_TRUSTED_PROXIES` overrides the trusted ranges.

Request logs go to `api/logs/` with a request ID per call (`RequestLoggingFilter`).

## Layout

```
api/                      Spring Boot application (Maven)
  src/main/java/ch/openapi/api/
    controller/           onboarding endpoints
    config/auth/          authorization server, JWKs, JARM, token customiser
    config/mtls/          client certificate header filter
    model/                request and response records
    store/                in-memory session store
infra/nginx/              reverse proxy image and config
infra/certs/              how to create dev certificates
infra/dnssec/             DNSSEC, CAA and HSTS notes for production
documentation/            architecture and design notes
docker-compose.yml
```

`documentation/implementation` was written when the plan was to use Javalin. The code has since moved to Spring Boot, so treat the class diagram there as outdated.
