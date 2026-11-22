# Executable Laravel examples for agents

Run two small consumer recipes in one disposable Laravel 13 application. Docker publishes only **http://localhost:8080**; SQLite lives in container tmpfs. The application uses the actual package source through Composer path installation and normal provider discovery. No host PHP/Composer, external database, UI, credentials or tunnel is required.

The owner explicitly exempts these localhost examples from cloudflared. This scoped fixture does not change application deployment policy or add routes/migrations to the SDK.

## Run, verify, remove

Clone the package source and use Docker Engine, Compose v2+ and host curl. Keep port 8080 free and run one example session at a time. From the checkout root:

```sh
sh examples/laravel/test.sh
```

The first run downloads the PHP image and Composer dependencies. The command builds, starts Laravel, waits for readiness, exercises the actual published HTTP endpoints and removes its own container, network and temporary database. Success ends with `PASS: 14 HTTP cases`. Test failure returns a nonzero status and still tears down. Handled INT/TERM/HUP also trigger cleanup; SIGKILL or an unavailable Docker daemon requires later `sh examples/laravel/down.sh`.

The test refuses to take over an existing example session. Stop a manual session before testing. It never prunes unrelated containers/networks. The small default private subnet is `10.253.247.0/28`; if this overlaps local routes, supply another unused private CIDR via `PHONE_EXAMPLE_SUBNET` consistently for startup/test and shutdown. No SDK configuration is involved. The image cache remains for reuse; example data does not survive shutdown.

## Example 1 — SDK operations

For manual inspection, start the fixture:

```sh
sh examples/laravel/up.sh
curl -H 'Accept: application/json' http://localhost:8080/
curl -H 'Accept: application/json' http://localhost:8080/examples/basic
```

Wait until `GET /` succeeds; `data.package_discovered` must be true. The operations response uses Laravel's ordinary `data` envelope and demonstrates:

- Thai national input normalizing to `+66812345678` with explicit `TH` context.
- International validity/possibility, national formatting, region, calling code and definitive mobile classification.
- Semantic equality between national and international forms, plus `tryParse()` returning null for invalid input.
- Extension-preserving parsing/RFC formatting: `ext. 0012` remains `0012`. The explicitly named parsed object's `e164()` yields the main number separately.
- Occurrence-ordered extraction from prose using the published SDK contract.

Both the facade and constructor-injected typed `PhoneService` are demonstrated. Copy documented calls into your application; do not import upstream classes or infer regions from locale. Validity is metadata-based and proves neither ownership nor reachability.

## Example 2 — validation and Eloquent storage

```sh
curl -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"phone":"0812345678","mobile":null}' \
  http://localhost:8080/examples/contacts
```

Expect HTTP 201, a UUID in `data.id`, canonical `data.phone` of `+66812345678` and `data.mobile` of null. Read the saved row with `GET /examples/contacts/{id}` using the returned ID. This exercises real SQLite persistence and a fresh cast read, not an in-memory imitation.

`phone` uses `required` plus `ValidPhone(region: 'TH')`. The optional `mobile` uses `nullable` plus strict mobile-only validation. Missing/nullable values follow Laravel's conventional non-implicit behavior. International numbers from other countries remain acceptable because region is parsing context, not a country restriction. Non-string input is rejected instead of coerced.

The model uses `E164Phone::class . ':TH'` for both attributes. Assignment validates and normalizes; retrieval checks only canonical stored shape and does not depend on later metadata changes. The fixture's single application-owned migration creates the host table; the SDK requires no migration.

Try an invalid value:

```sh
curl -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"phone":"invalid"}' http://localhost:8080/examples/contacts
```

Expect HTTP 422 with `errors.phone`. Missing phone, unsupported mixed values and a non-definitive mobile value also produce ordinary field errors. A valid extension-bearing phone passes `ValidPhone` but cannot fit E.164-only storage. This example deliberately maps `UnrepresentablePhoneNumberException` to HTTP 422 rather than dropping the extension or returning a server error. Applications needing extensions must preserve them in an appropriate separate field/schema.

## Always stop a manual session

```sh
sh examples/laravel/down.sh
```

This removes the example container/network and discards all example rows. The automated test already performs this cleanup, including after failures. These are disposable integration recipes, not a production application scaffold or deployment template.

## Agent navigation

Read [the scoped example instructions](https://github.com/moztopia/moztopia-phone/blob/910bd255129513f7669686501e3b6a73e4bbfcbb/examples/laravel/AGENTS.md). The source recipes are [SDK operations](https://github.com/moztopia/moztopia-phone/blob/910bd255129513f7669686501e3b6a73e4bbfcbb/examples/laravel/routes/basic.php) and [validation/casting](https://github.com/moztopia/moztopia-phone/blob/910bd255129513f7669686501e3b6a73e4bbfcbb/examples/laravel/routes/validation-and-casting.php). Consult [Agent Integration](Agent-Integration) for task recipes and [Usage Guide](Usage-Guide) for exact signatures, errors, supported input, extensions and extraction limits. No source exploration is necessary to integrate the package.

This guide describes source 0.4.0 at [revision 910bd25](https://github.com/moztopia/moztopia-phone/tree/910bd255129513f7669686501e3b6a73e4bbfcbb). The package has not been tagged or published.

by-dolly
