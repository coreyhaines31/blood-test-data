# blood-test-data

A seeded fake data generator for [Blood](https://github.com/anomalyco/blood): names, email addresses, US-style street addresses, cities, postal codes, phone numbers, company names, dates, and whole person records. The same seed gives the same values on every run and platform, so fixtures, tests, and demos stay reproducible.

It is a library that other Blood code can call, plus a small `testdata` command-line tool. It makes no network calls, reads no clock or system randomness, and needs no account or service.

> **Blood is pre-alpha.** The language and its standard library change between releases with no backward compatibility before 1.0. This project was built and tested with **Blood 0.0.24**, which `workspace.blood` pins.

## Generated data cannot reach real people

- Emails use only `example.com`, `example.org`, and `example.net`, which RFC 2606 and RFC 6761 reserve for documentation.
- Phone numbers use `555-0100` through `555-0199`, the range the North American Numbering Plan reserves for fictional use, in the form `(AAA) 555-01NN`. Area codes never take the `N11` service form.
- Cities and companies are assembled from generic words, so they are made up. Street names and ZIP-style codes look real and may match a real street or ZIP code, but never a real person's full address and name.

## Build

You need Blood 0.0.24 and Clang 16 or newer.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build testdata_cli.main -o build/testdata
```

The workspace has two packages: `testdata/` is the library and `cli/` is the `testdata` program (`testdata_cli`), which depends on it.

## CLI

```sh
testdata person --seed 42
testdata people --seed 42 --count 5 --format csv
testdata email --seed "demo"
testdata date --seed 7 --from 2020-01-01 --to 2026-12-31
testdata person --seed 42 --json
```

```text
$ testdata person --seed 42
first_name: Anna
last_name: Collins
full_name: Anna Collins
email: anna.collins@example.com
phone: (250) 555-0162
street: 9083 Union Ave
city: Rockwood
state: NV
postal_code: 43699
birth_date: 1962-01-11

$ testdata email --seed demo --json
{"email": "malik.williams@example.com"}

$ testdata company --seed 2 --count 4 --format csv
company
Fern Ventures
Pine Software Co.
"Perez, Flores & Miller"
Ridge Tools
```

Kinds: `person`, `people`, `first-name`, `last-name`, `name`, `email`, `phone`, `street`, `city`, `state`, `postal-code`, `address`, `company`, `date`.

| Option | Meaning |
|---|---|
| `--seed <S>` | Integer or text seed, default `0`. Digits that fit in 64 bits are that integer; anything else is hashed as text. |
| `--count <N>` | How many values or records, 0 to 100000. `people` defaults to 10, every other kind to 1. |
| `--format <F>` | `text` (default), `json`, or `csv`. |
| `--json` | Same as `--format json`. |
| `--from`, `--to` | Inclusive date range, `YYYY-MM-DD`. For `date` the default is 2000-01-01 to 2026-12-31; for the birth dates of `person` and `people` it is 1950-01-01 to 2005-12-31. |
| `-h`, `--help`, `--version` | Help and version. |

Options also accept `--name=value`. JSON prints one object for a single value and an array when the kind is `people` or `--count` is given. CSV prints a header row and quotes fields per RFC 4180. The exit status is 0 on success and 2 on bad input, such as an unknown kind or option, a bad number, date, or format, or `--from` after `--to`; the message goes to stderr.

`testdata person --seed 42` prints the same person as the first record of `testdata people --seed 42`, because records are drawn in order from one generator.

## Library

Add the library to your package as a dependency, for example from Git:

```blood
Dep { name: "testdata", source: .Git { url: "https://github.com/coreyhaines31/blood-test-data", branch: "main", path: "testdata" }, caps: [] }
```

Then call it. Every generator takes the `Rng` by `mut` and draws from it:

```blood
namespace app

test "fixtures are reproducible" {
    let r = testdata.Rng.from_seed("demo")      // or Rng.from_u64(42), Rng.from_text("x")
    let name = testdata.full_name(mut r)
    let email = testdata.email_for(mut r, "Ana", "Lee")   // ana.lee@example.org and similar
    let home = testdata.address(mut r)               // Address { street, city, state, postal_code }
    assert home.to_str().contains(", ")

    let from = testdata.Date.parse("2020-01-01")?
    let to = testdata.Date.parse("2026-12-31")?
    let day = testdata.date(mut r, from, to)         // uniform and inclusive
    assert day.to_str().len() == 10

    // 5 people with birth dates in the 1990s.
    let options = testdata.PersonOptions { birth_from: testdata.Date.parse("1990-01-01")?, birth_to: testdata.Date.parse("1999-12-31")? }
    let crowd = testdata.people("42", 5, options)
    let records: Vec<testdata.Record> = []
    for p in crowd {
        records.push(p.to_record())
    }
    let csv = testdata.render(records, .Csv, true)
    assert csv.lines().len() == 6
}
```

Main entry points (see the doc comments for the rest):

- `Rng.from_seed`, `Rng.from_u64`, `Rng.from_text`, `Rng.next_u64`, `Rng.below`, `Rng.between`, `Rng.pick`
- `first_name`, `last_name`, `full_name`, `email`, `email_for`, `phone`, `street`, `city`, `state`, `postal_code`, `address`, `company`, `date`, `person`, `people`
- `Date.parse`, `Date.new`, `Date.to_str`, `Date.to_days`, `Date.from_days`, `date_between`
- `Format.parse`, `Person.to_record`, `Record.single`, `render`, `csv_field`, `json_string`

## How the randomness works

The generator is SplitMix64 (Steele, Lea and Flood, 2014): a 64-bit counter advanced by `0x9E3779B97F4A7C15`, then mixed. Integer seeds become the starting state directly. Text seeds are hashed with 64-bit FNV-1a over their UTF-8 bytes. Bounded draws reject the short biased tail of the 64-bit range, so `between(1, 6)` is exactly uniform. Everything is fixed-width integer arithmetic, so output is the same on every platform. The tests check SplitMix64 against its published reference outputs.

SplitMix64 is not cryptographic. Do not use this library for passwords, tokens, or anything secret.

## Limits of v1

- US English only: US-style names, addresses with USPS state codes, ZIP-style postal codes, and North American phone numbers. There is no locale option yet.
- Names are drawn uniformly from short lists (120 given names, 106 family names), not weighted by real frequency, so repeats show up after a few hundred records.
- Street numbers, cities, states, and ZIP-style codes are drawn independently, so a city does not match its state or ZIP code.
- Dates are calendar dates from year 1 to 9999 with no time of day or time zone.
- Changing a word list changes generated output for every seed. Output for a given seed is stable within a release, not guaranteed across releases.
- No custom word lists, templates, or other record types yet.

## Data source and license

All word lists in [`testdata/data.blood`](testdata/data.blood) (given names, family names, street names, city and company name parts) were written by hand for this project. They were not copied from any faker library, census file, or other dataset, and they are released under this project's MIT license. The two-letter state codes, street suffix abbreviations, reserved email domains, and reserved phone range encode public standard definitions (USPS, RFC 2606, RFC 6761, and the North American Numbering Plan). [`testdata/NOTICE`](testdata/NOTICE) records the same.

## License

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Corey Haines.

## Related

[TestDummy](https://github.com/coreyhaines31/testdummy) is a Chrome extension that fills forms with test data on local and staging sites.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
