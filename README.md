# fesghel

<p align="center">
<img alt="fesghel: long links in, short links out. A shaggy dog holds a chain of two golden links in its mouth, and a panda behind it holds a very long chain." src=".github/assets/banner.webp" width="100%">
</p>

[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/fesghel/ci.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/fesghel/actions/workflows/ci.yaml)
[![Rust 2024](https://img.shields.io/badge/rust-2024-F97316?style=flat-square&logo=rust&logoColor=white)](Cargo.toml)
[![MongoDB](https://img.shields.io/badge/mongodb-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-FBBF24?style=flat-square)](LICENSE)

Fesghel (فسقل) makes long links short. I wrote it to learn how the things I do every day in Go look in Rust, so the code is small and full of comments that explain the language.

- ✂️ **Short links.** Six random letters and digits, or a name you choose.
- 🎓 **Made for reading.** The comments explain borrowing, traits, macros and the rest, right where the code uses them.
- 📈 **Metrics included.** Prometheus can read the requests, the links and the database times at `/metrics`.
- 🍃 **Small.** [Actix Web](https://actix.rs) in front, MongoDB behind.

## Quick start

**1. Start it.** You need Rust and Docker; Docker runs MongoDB.

```bash
git clone https://github.com/1995parham/fesghel.git
cd fesghel
docker compose up -d
cargo run
```

**2. Shorten a link.** Leave out `name` to get a random one.

```bash
curl -X POST http://127.0.0.1:1378/api/urls \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://github.com/1995parham/fesghel", "name": "dog"}'
```

**3. Open it**: <http://127.0.0.1:1378/api/dog>.

## The API

| Request | Answer |
| --- | --- |
| `POST /api/urls` | `200` with the key, `400` when the link is not valid, `409` when the name is taken |
| `GET /api/{key}` | `307` to the long link, or `404` |
| `GET /healthz` | `204` |
| `GET /metrics` | the metrics, for Prometheus |

A link needs its `https://`: `example.com` alone is refused.

## Settings

They are in [`config/default.toml`](config/default.toml). To change one on your computer, put it in a `settings.toml` next to `Cargo.toml`; it wins over the default.

```toml
[server]
host = "0.0.0.0"
port = 1378

[database]
address = "mongodb://127.0.0.1:27017"
name = "fesghel"
```

Environment variables work too: start with `FESGHEL_` and put two underscores between the levels.

```bash
FESGHEL_SERVER__PORT=8000 cargo run
```

<details>
<summary><b>Load test</b></summary>

[`k6/script.js`](k6/script.js) makes links and opens them, with ten users for 30 seconds:

```bash
k6 run k6/script.js
```

An older run, with 100 users and 1,000 rounds, gave these numbers:

| | |
| --- | --- |
| Requests | 4,000, about 130 each second |
| Time for one request | 14 ms in the middle, 195 ms for 95% of them |
| Checks passed | 99.6% |

</details>

## Who is Fesghel?

This is Fesghel, the haapoo 🐶 behind the name, hard at work.

<p align="center">
<img alt="Fesghel, a shaggy brown dog, asleep on a step beside an open laptop." src=".github/assets/haapoo.jpg" width="60%">
</p>

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
