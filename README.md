# NOMESS Adapters

> **NOMESS** is Not Only a Metadata Extraction and Scrubbing Service.  
> NOMESS 不止是一个元数据提取与清理服务。

YAML source adapters for [NOMESS](https://github.com/oh-zgl-s-fish/NOMESS). This repository contains **only** adapter rules, fixtures, and documentation — no Go application code, no credentials, and no runtime data. The parent project consumes these rules directly; upstream API changes should normally require a YAML change here, not a Go change.

## Included adapters

| Adapter | Source | Tags | Cover | Lyrics | Notes |
| --- | --- | --- | --- | --- | --- |
| `netease` | 网易云音乐 | ✓ | ✓ | ✓ | Search, song detail, lyrics; album detail can intermittently return risk-control errors. |
| `qq` | QQ音乐 | ✓ | ✓ | ✓ | Search requires Referer; cover host is separate. |
| `kugou` | 酷狗音乐 | ✓ | ✓ | ✓ | Anonymous search/detail/lyrics; time-aligned LRC. |
| `migu` | 咪咕音乐 | ✓ | ✓ | ✓ | Anonymous search/detail/lyrics. |
| `musicbrainz` | MusicBrainz | ✓ | — | — | Tag metadata. |
| `coverartarchive` | Cover Art Archive | — | ✓ | — | Independent cover chain. |
| `lrclib` | LRCLIB | — | — | ✓ | Independent lyrics chain. |

Capabilities follow the sections present in each YAML (`search`, `detail`, `cover`, `lyrics`). The table is a map, not a guarantee: upstream endpoints and access rules can change. Run `nomess rules check` after every edit and use fixtures for deterministic tests.

## Use as a NOMESS submodule

The main repository includes this repository at `adapters/`:

```bash
git clone --recurse-submodules https://github.com/oh-zgl-s-fish/NOMESS.git
cd NOMESS
```

If it was cloned without submodules:

```bash
git submodule update --init --recursive
```

Point the application at the checkout:

```toml
[rules]
dir = "adapters"
secrets_file = "secrets.yaml"
```

Then validate and run:

```bash
nomess --config config.toml rules check
nomess --config config.toml doctor --provider netease
```

The production deployment may keep its own copy of these files under `rules.dir`; keep that copy in sync with the submodule commit. `secrets.yaml` is intentionally **not** part of this repository.

## Layout

```text
.
├── netease.yaml
├── qq.yaml
├── kugou.yaml
├── migu.yaml
├── musicbrainz.yaml
├── coverartarchive.yaml
├── lrclib.yaml
├── fixtures/              # captured, redacted response fixtures for deterministic tests
├── LICENSE
└── README.md
```

## Rule contract

Each adapter is a declarative rule consumed by the NOMESS YAML engine:

- `id` / `name` — stable source identity and display name.
- `enabled`, `rate_per_sec`, `allowed_hosts` — activation and network boundary. Only listed hosts are fetched.
- `base_url`, `headers` — source origin and required request headers.
- `search`, `detail`, `cover`, `lyrics` — ordered HTTP / transform / bind steps.
- `fixtures` and `tests` — deterministic request/response cases for `rules test`.
- `bind` — maps upstream fields into NOMESS candidates; no application code is generated from it.

Rules must not contain access tokens, cookies, signatures, account credentials, or real library paths. If a source needs a secret, reference it through the application's `secrets_file`/`cookie_ref` mechanism and keep that file outside Git. Never commit captured private data; fixtures must be redacted.

## Test an adapter

```bash
nomess --config config.toml rules check
nomess --config config.toml rules test netease --section search
nomess --config config.toml rules test lrclib --section lyrics
```

`rules check` validates shape, IDs, hosts, and enabled state. `rules test` uses the fixture declared in the rule or a fixture override. Live `doctor --provider` checks are useful but not a substitute for fixtures.

## Add or update an adapter

1. Add or edit the YAML; keep the change scoped to the adapter.
2. Add or update a redacted fixture under `fixtures/` and a `tests` case.
3. Run `rules check` and the relevant `rules test` cases.
4. Update this table if capabilities or access assumptions changed.
5. Submit a pull request with the upstream change and test evidence.

An adapter update should not require changing NOMESS Go code. If a new upstream field or response shape cannot be expressed by the existing YAML engine, document the gap in the parent repository instead of embedding source-specific logic in Go.

## Safety and etiquette

- Use only endpoints and access paths you are permitted to use; respect upstream terms and rate limits.
- Keep anonymous/rate-limited defaults; do not add credential bypasses, signature cracking, or scraping shortcuts.
- Do not fetch audio or modify files from this repository; it only describes metadata sources.
- Treat upstream changes as expected: fail visibly, log the source error, and keep the library untouched.

## License

[MITNC-1.1](LICENSE) — MIT + No Capture. `NC` means **No Capture**, not NonCommercial. This repository is source-available, not OSI open source. The same license as the parent NOMESS repository applies to these adapters and fixtures.
