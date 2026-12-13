# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

Each release lists code changes and, under `Map`, changes to `data/outlets.json`. A map change that moves existing keys is called out, because stored keys move with it.

## [Unreleased]

### Fixed

- README: the Composer install now adds the GitHub repository as a `vcs` source with `"no-api": true` before `composer require`, because the package is not on Packagist yet; with `no-api` no GitHub token is needed (#4).

### Map

- Version `2026.12.13`: `timesofindia.com` is an alias of `timesofindia.indiatimes.com`, so the legacy domain and its `www` and `m` hosts key as one outlet with the main host, and the `articleshow` id rule applies to them (#11). This moves keys: every `timesofindia.com` URL keyed as `timesofindia.com` before. Indian Express gets an article-id rule for `/article/...-<id>` paths, with an optional trailing `/lite` (its AMP variant), so an article and its `/lite/` form give one key, `indianexpress.com/a/<id>` (#12). This moves keys: Indian Express article URLs keyed by their full path before; other sections keep plain path keys. If you store keys, re-key those rows or check both forms during the transition.
- Version `2026.12.04`: `twitter.com` is an alias of `x.com`, so a post linked through the legacy host and through the new one gets one outlet key and one article key (#6). This moves existing keys: every `twitter.com` URL (and its `www`, `mobile` and `m` hosts) now keys as `x.com`, and its outlet and article hashes change with it. If you store keys, re-key stored `twitter.com` rows or check both forms during the transition. `t.co` is a link shortener and is deliberately not an alias. The media hosts `pic.twitter.com` and `pic.x.com` and the API hosts `api.twitter.com` and `api.x.com` are added to the pass-through list and keep their own key, so a media id never shares an article key with a profile (`pic.twitter.com/abc` and `x.com/abc` stay apart). This also moves keys: those four hosts keyed as `twitter.com` or `x.com` before and now key as themselves.

## [0.1.0] - 2026-11-13

### Added

- `OutletResolver`: URL or bare host to outlet key, with mirror labels, pass-through hosts, registrable domains, portal bases, language labels and one-hop aliases. IDN hosts keyed as A-labels without `ext-intl`. IPv4 and IPv6 literals kept as they are. Google AMP cache URLs unwrapped once.
- `ArticleKeyer`: URL to article key, with AMP and index path rewrites, tracking parameters dropped, id parameters kept on slug paths, per-outlet article-id rules and slug matching.
- `OutletMap`: bundled, file, JSON and array maps, validated on load, with `withOverrides()`.
- Optional `PublicSuffixList`, ICANN section by default.
- `KeyHash` and hash helpers on every entry point, `explain()` traces, and the `OutletKey` facade with `SCHEME_VERSION` 1.
- `bin/outlet-key` command: keys, `--explain`, stdin, `--map`, `--psl` and `validate`.
- `data/outlets.schema.json` (JSON Schema draft-07) and a validator for the rules the schema cannot express.

### Map

- First map, version `2026.11.12`: mirror, language and second-level labels, portal bases, `news.google.com` as pass-through, aliases for `economictimes.com`, `ndtv.in` and `bbc.co.uk`, seven aggregators, id rules for six outlets and two slug outlets.

[Unreleased]: https://github.com/IndianOpinion/outlet-key/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/IndianOpinion/outlet-key/releases/tag/v0.1.0
