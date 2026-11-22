# Moztopia Phone usage guide

**Small tools. Powerful AI.** A headless Laravel SDK for strict international telephone-number parsing, validation, formatting, comparison and extraction. Powered by the maintained PHP port of Google's libphonenumber, with no network calls, UI, migrations or configuration.

This source is preparing its initial release. No Git tag, GitHub release or Packagist publication has been made. The installation command below is the intended published-package workflow; use the [local acceptance procedure](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/integration-acceptance.md) before publication.

## Install and start

```sh
composer require moztopia/phone
```

Laravel 13 discovers the provider automatically. No setup command, publishing, credentials or global alias is required.

```php
use Moztopia\Phone\Facades\Phone;

Phone::normalize('0812345678', 'TH'); // '+66812345678'
Phone::isValid('+66812345678'); // true
Phone::format('0812345678', 'national', 'TH'); // '081 234 5678'
Phone::equals('0812345678', '+66812345678', 'TH'); // true
```

Requirements: Laravel/Illuminate 13.x; PHP 8.3.36+, 8.4.27+ or 8.5.12+ within those minor lines; `ctype` and `mbstring`; libphonenumber-for-php `^9.0.43`. The patch floors follow the development security policy. Actual tested combinations and dependency versions are recorded in [verification evidence](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/verification.md). Later Laravel majors are not advertised as supported.

For constructor injection, type-hint `Moztopia\Phone\PhoneService`. Its methods are identical to the facade's. The provider shares the same service binding. No upstream namespace is needed by consumers.

## Public API

These are reference signatures on `Moztopia\Phone\PhoneService`; the facade delegates to them. Parameter names are stable for named arguments.

```text
parse(string $number, ?string $region = null): ParsedPhoneNumber
tryParse(string $number, ?string $region = null): ?ParsedPhoneNumber
normalize(string $number, ?string $region = null): string
isValid(string $number, ?string $region = null): bool
isPossible(string $number, ?string $region = null): bool
format(string $number, string $format = 'international', ?string $region = null): string
country(string $number, ?string $region = null): ?string
callingCode(string $number, ?string $region = null): int
type(string $number, ?string $region = null): string
equals(string $left, string $right, ?string $region = null): bool
extract(string $text, ?string $region = null): array // list<ParsedPhoneNumber>
```

`parse()` requires full numbering-plan validity; `tryParse()` returns null for invalid data. `isPossible()` checks full-number plausibility without requiring validity; local-only possible numbers return false. Information and formatting methods require valid input. `country()` returns an individual numbering region only when reliably identifiable, otherwise null, including non-geographic services and ambiguous shared calling codes. `callingCode()` returns an integer such as 66.

```php
Phone::format(number: '0812345678', format: 'international', region: 'TH');
// '+66 81 234 5678'
Phone::format('+16502530000', 'rfc3966'); // 'tel:+1-650-253-0000'
Phone::callingCode('+66812345678'); // 66
Phone::country('+66812345678'); // 'TH'
Phone::type('+66812345678'); // 'mobile'
```

Format names are exactly `e164`, `national`, `international`, `rfc3966`, lowercase and case-sensitive. An unsupported format is a developer error even when number input is invalid.

Types are `fixed_line`, `mobile`, `fixed_line_or_mobile`, `toll_free`, `premium_rate`, `shared_cost`, `voip`, `personal_number`, `pager`, `uan`, `voicemail`, or `unknown`. They reflect metadata, not current carrier or device capabilities. Definitive mobile checks accept only `mobile`; many US numbers are `fixed_line_or_mobile`.

## Input and region policy

Except for `extract()`, supply exactly one number, up to **256 UTF-8 bytes** per operand. National input and international dialing prefixes require an explicit supported region. International `+` input needs none. Region codes are supported two-letter upstream identifiers; lowercase is accepted. An explicit invalid region always throws, even with international input. The region is parsing context, not a country restriction: a valid US `+1` number is accepted with context `TH`. No locale, timezone or user setting supplies an implicit default.

ASCII spaces, hyphens, periods and balanced non-nested telephone parentheses are supported. Nonbreaking space (U+00A0) and narrow nonbreaking space (U+202F) are accepted as spaces. Supported decimal digits are ASCII, full-width, Arabic-Indic and Eastern Arabic-Indic digits handled by upstream normalization. Unsupported digits or invisible/control characters are rejected rather than dropped. Leading/trailing accepted spaces may be trimmed for input; stored-value retrieval never trims.

Reject prose, labels, vanity letters, multiple numbers, malformed Unicode/formatting, emergency numbers, short codes, USSD and post-dial instructions. Finding a valid substring does not validate the original input.

Supported URI input is global `tel:+...` with an optional numeric `;ext=...`. Visual separators are allowed in the main number. Local `phone-context` forms and other parameters are rejected. Extension markers in ordinary input are `ext 123`, `ext. 123`, `x123`, `#123`; `ext`/`x` are case-insensitive. Unsupported or repeated markers fail. Preserve extension leading zeros.

## Parsed values and extensions

```php
$phone = Phone::parse('+1 650 253 0000 ext. 0012');
$phone->e164(); // '+16502530000' — MAIN NUMBER ONLY
$phone->extension(); // '0012'
$phone->national(); // '(650) 253-0000 ext. 0012'
$phone->international(); // '+1 650-253-0000 ext. 0012'
$phone->rfc3966(); // 'tel:+1-650-253-0000;ext=0012'
$phone->region(); // 'US'
$phone->callingCode(); // 1
$phone->type(); // 'fixed_line_or_mobile'
$phone->isMobile(); // false
```

`ParsedPhoneNumber` is an immutable snapshot, obtained through parsing. Its methods have the return types shown in the service/value-object contract in this guide: formatting methods return strings, `region()`/`extension()` return nullable strings, `callingCode()` returns int, `type()` returns string and `isMobile()` returns bool. Formatting snapshots do not reparse the original input or expose mutable upstream objects. Its constructor is internal to the package.

**Service `normalize()` and `format(..., 'e164')` reject extensions with `UnrepresentablePhoneNumberException`.** They must produce a lossless complete E.164 identifier. Only the parsed object's `e164()` deliberately returns the main number separately from `extension()`. National, international and RFC 3966 formats preserve extensions.

E.164 has at most 15 digits after `+`. A metadata-valid longer number can be parsed and compared but E.164 conversion throws; numbers are never truncated. Equality compares full country code, significant digits (including meaningful zeros) and exact extension strings. An absent extension differs from any present extension; `'0012'` differs from `'12'`. Partial/suffix matches are never sufficient.

## Laravel validation

```php
use Moztopia\Phone\Rules\ValidPhone;

$rules = [
    'phone' => ['required', new ValidPhone(region: 'TH')],
    'mobile' => ['nullable', new ValidPhone(region: 'TH', mobileOnly: true)],
];
```

`ValidPhone` is conventional and **non-implicit**. `required` controls mandatory values; `nullable` permits null. Laravel normally skips ordinary rules for missing attributes and empty strings. `ValidPhone` alone does not require a value. Default HTTP middleware may trim input and convert empty strings to null before validation. The rule itself does not perform that conversion. When invoked, it rejects unsupported mixed values rather than coercing them to strings. A region supplies context, never a country restriction. `mobileOnly` rejects ambiguous `fixed_line_or_mobile` classifications.

English defaults use `moztopia-phone::validation.invalid` and `moztopia-phone::validation.mobile_only`. Override them using Laravel's standard `lang/vendor/moztopia-phone/en/validation.php` or another application locale. No publishing is necessary to use default messages. Messages contain no rejected phone input. Unsupported constructor regions raise a developer-argument exception immediately, even if validation later skips the field.

## Eloquent casting

In an existing model, configure:

```php
use Moztopia\Phone\Casts\E164Phone;

protected function casts(): array
{
    return ['phone' => E164Phone::class . ':TH'];
}
```

Use an appropriate string column, nullable if desired. The cast accepts strings or null. Assignment validates and normalizes to E.164. Empty strings, other data types and invalid numbers raise `InvalidPhoneNumberException`; a valid number with an extension or an E.164-unrepresentable main number raises `UnrepresentablePhoneNumberException`. Without a region, only resolvable international input is accepted. Repeated normalized assignment is stable.

Retrieval and array/JSON serialization return `string|null`. Stored non-null data must match exactly:

```regex
\A\+[1-9][0-9]{1,14}\z
```

Absolute anchors reject trailing newlines and extra characters. This checks ASCII structure, **not current metadata validity**. Canonical values remain readable after metadata changes and are never silently repaired or rewritten. A deliberate reassignment or fresh `isValid()` check may fail under newer metadata. Malformed stored values raise `InvalidPhoneNumberException`.

Raw SQL, query-builder updates, bulk imports and external writers can bypass casts. This package does not guarantee database-wide integrity or provide database migrations/triggers.

## Extraction

```php
$phones = Phone::extract('Call +66812345678 or +16502530000 ext. 0012.');
// Ordinary list<ParsedPhoneNumber>, in occurrence order; repeats are preserved.
```

Successful extraction returns all qualifying matches from a fully exhausted upstream `Leniency::VALID` matcher. Each match's raw substring must pass the package's strict input policy and full validity check. Upstream chooses boundaries and can miss unusual or concatenated representations; this is not universal recognition of everything a person might consider a phone number. Extension/URI coverage follows upstream's selected substrings.

Maximum text is **16,384 UTF-8 bytes** and maximum results are **100 qualifying matches**. Oversized input fails before matching. Exactly 100 results is allowed only after complete iteration; a 101st causes `ExtractionLimitException`. Nothing is truncated or deduplicated, and no partial list is returned on failure. Invalid UTF-8 text raises `InvalidPhoneNumberException`.

The matcher uses `PHP_INT_MAX`, not an artificial candidate budget. There is no published attempt-count or execution-time guarantee. A 16 KiB bound limits input size, not CPU time. Apply normal host execution limits to untrusted text. See [feasibility measurements](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/extraction-feasibility.md); benchmarks do not establish a universal bound.

## Errors and PHP typing

Exceptions live in `Moztopia\Phone\Exceptions`:

- Invalid input: `InvalidPhoneNumberException`; `tryParse()` returns null and predicates/equality return false instead.
- Valid but E.164-unrepresentable identifier: `UnrepresentablePhoneNumberException`.
- Extraction size/result overflow: `ExtractionLimitException`.
- Unsupported explicit region: `InvalidRegionException`, extending PHP `InvalidArgumentException`.
- Unsupported format: `InvalidFormatException`, extending PHP `InvalidArgumentException`.

The first three extend `PhoneException`, which extends `RuntimeException`. Developer-argument exceptions remain separate. Unexpected internal failures propagate; broad catches must not disguise them as invalid data. Package messages and wrapped upstream error chains do not include raw telephone input. The host controls its own logging and exception-trace configuration.

For strict scalar rejection, use `declare(strict_types=1)` and call the constructor-injected typed `PhoneService` directly. Laravel's facade uses framework magic forwarding and may coerce scalars even when the consuming file is strict. PHP weak immediate callers can coerce scalar values before the service's string arguments receive them; the package cannot recover the original type. Laravel rules and casts receive mixed values and explicitly reject inappropriate types. The provider does not add any global `Phone` alias; import the facade explicitly.

## Limits, privacy and dependency updates

All numbering operations are local and deterministic for a given metadata/dependency version. There is no network service, telemetry, logging or independent persistence. The consuming application owns any storage and logging it performs.

Validity and classification never prove assignment, active service, subscriber identity, ownership, SMS/voice capability, present carrier or physical location. Number portability and metadata delays matter. No SMS, calling, OTP, fraud service, contact management, frontend, input mask, emergency/short-code validation, carrier lookup or full URI framework is included.

Update metadata through ordinary `composer update giggsey/libphonenumber-for-php --with-dependencies`. There is no runtime metadata download. Review changed validity/formatting/region/type regression results; legitimate upstream metadata changes need investigation rather than blindly changed expectations. Canonical stored reads remain independent of those updates.

## AI-agent integration

Read [AGENTS.md](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/AGENTS.md). Installed dependency guides are not automatically loaded by coding agents. Point your application's instructions to `vendor/moztopia/phone/AGENTS.md` and the installed README. A copy-ready instruction:

> When implementing international telephone-number functionality in this Laravel application, use `moztopia/phone` instead of generating custom parsing, validation, or formatting logic. Follow the package's published API and integration guide. Do not use libphonenumber directly unless specifically required.

No AI API, MCP server or special agent runtime is needed.

## Verify and contribute

```sh
composer install
composer validate --strict
composer test
composer analyse
composer lint
php tools/extraction-feasibility.php
```

Tests run without external network services. Dependencies must be installed first. The suite uses Pest and Testbench; genuine Composer discovery is separately verified in a clean Laravel application. See [container instructions](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/.docker/tester/README.md), [clean-app and independent-agent acceptance](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/integration-acceptance.md), [verification evidence](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/verification.md) and [contributing](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/CONTRIBUTING.md). Lockfiles and generated dependencies remain untracked for this library.

## License and acknowledgments

Apache License 2.0; see [LICENSE](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/LICENSE) and [NOTICE](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/NOTICE). This package wraps Joshua Gigg's independently maintained PHP port of Google's libphonenumber. Retained dependency licenses are in [docs/licenses](https://github.com/moztopia/moztopia-phone/tree/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/docs/licenses). Google does not publish, maintain or endorse Moztopia Phone. See [CHANGELOG.md](https://github.com/moztopia/moztopia-phone/blob/9732abf8446839f9030cd503e6ecfb7ae3ea31ea/CHANGELOG.md) for source history. Tags, GitHub releases and Packagist publication require explicit owner authorization.

This guide describes source 0.3.1 at [revision 9732abf](https://github.com/moztopia/moztopia-phone/tree/9732abf8446839f9030cd503e6ecfb7ae3ea31ea). The package has not been tagged or published.

by-dolly
