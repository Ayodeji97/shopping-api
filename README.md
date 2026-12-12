# Shopping API

> A Kotlin + Spring Boot backend for a mobile shopping app: browse, search and filter products, and keep a wishlist. Modular monolith, Clean Architecture, coroutines end to end.

![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F) ![JDK](https://img.shields.io/badge/JDK-21-orange)

## Run

```bash
./gradlew :app:bootRun
```

API on http://localhost:8080 · Swagger UI at `/swagger-ui.html` · Health at `/actuator/health`

## Endpoints

| Method | Path | Returns |
|---|---|---|
| GET | `/products?page=&size=&brand=&category=&price_min=&price_max=` | Page of products |
| GET | `/products/search?query=` | Page of products (partial match on name or description) |
| GET | `/products/{id}` | Product details, or 404 |
| GET | `/wishlist` | `{ "productIds": [...] }` |
| POST | `/wishlist/{productId}` | 201, 404 (unknown product) or 409 (already added) |
| DELETE | `/wishlist/{productId}` | 204, or 404 |

Wishlist calls need an `X-Session-Id` header. Errors use RFC 9457 `application/problem+json`.

## Architecture

A **modular monolith**: one deployable split into `catalog` and `wishlist` modules, each with `domain → usecase → data / presentation` layers. Modules talk only through a public `api` interface, and Konsist tests fail the build if a rule is broken. Decisions are in [`adr/`](adr/).

```
app/              entry point, HTTP + architecture tests
common/           errors, pagination, problem+json handler
modules/catalog   products
modules/wishlist  wishlist
tools/bruno/      API collection (27 checked requests)
```

## Test

```bash
./gradlew build                                      # 62 tests + detekt + ktlint
cd tools/bruno && npx @usebruno/cli run --env local  # against the running API
```

Tests cover the use cases (with fakes, not mocks), concurrency (500 parallel wishlist adds lose nothing), every endpoint through the full Spring context, and the architecture rules.

## Tech stack

Kotlin · Spring Boot (MVC with `suspend` controllers) · Coroutines & Flow · JUnit 6 · kotest · Konsist · Bruno

Built by [Daniel Ogunleye](https://www.linkedin.com/in/daniel-ayodeji/).
