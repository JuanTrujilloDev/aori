<div align="center">

<img src="assets/aori-feather.png" alt="Aori" width="180" />

# Aori

**An async-first Python web framework.**
Combining what its author loves about Python's most famous web frameworks. Built from scratch for the love of building.

[![PyPI](https://img.shields.io/pypi/v/aori.svg)](https://pypi.org/project/aori/)
[![Python](https://img.shields.io/pypi/pyversions/aori.svg)](https://pypi.org/project/aori/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-pre--alpha%20%C2%B7%20Phase%200-orange.svg)](#status)

</div>

---

## What is this?

Aori is a from-scratch async-first Python web framework that combines what its author loves about Python's most famous web frameworks:

- **Reusable REST views and serializers** with permissions, authentication, and pagination built in
- **An async-first ORM** that doesn't compromise on ergonomics
- **An admin interface** that's actually extensible
- **Migration UX that's pleasant** instead of painful
- **Auto-generated OpenAPI / Swagger** out of the box
- **First-class auth, CORS, websockets, SSE, background tasks, caching, SSR** — batteries included

Built on top of Starlette for ASGI plumbing; everything that *is* the framework's identity is built from scratch.

> ⚠️ **Pre-alpha.** Aori is currently in **Phase 0 — Foundations**. The PyPI release exists to reserve the namespace; the framework is not yet usable. See [Status](#status) below for what's actually working.

## Why "Aori"?

A coined name from the Japanese phrase **Aoi Tori** (青い鳥) — "Blue Bird" — after the [Naruto Shippuden Opening 3 by Ikimono Gakari](https://www.youtube.com/watch?v=I8gxr8KiQOg). The song is about a bird taking flight on its own wings, leaving the cage, choosing its own path. That's the spirit of this project: building a web framework from scratch instead of using somebody else's, the same way Dumbledore's Army taught themselves what the Ministry wouldn't.

The blue feather logo is your reminder that small things, light enough to carry, can still take you far.

## Install

```bash
pip install aori     # or:
uv add aori
```

```python
import aori
print(aori.__version__)
```

## Quickstart

> Coming with Phase 1. The Phase 0 release is a namespace placeholder.

The eventual API will look something like this:

```python
from aori import Application, Response

app = Application(title="My API")

@app.route("/hello")
async def hello(request):
    return Response.json({"message": "habataitara modorenai"})
```

## Status

| Phase | Scope | Status |
|---|---|---|
| **0** | Foundations: ASGI primer, Application class, request/response, middleware base, TestClient, CI | 🚧 In progress |
| 1 | REST layer: views, serializers, permissions, OpenAPI | ⏳ Planned |
| 2 | ORM: models, fields, querysets, relationships, migrations | ⏳ Planned |
| 3 | ModelSerializer + generic views | ⏳ Planned |
| 4 | Auth + User | ⏳ Planned |
| 5 | Jinja templating / SSR | ⏳ Planned |
| 6 | Admin interface | ⏳ Planned |
| 7 | WebSockets / SSE / Webhooks | ⏳ Planned |
| 8 | Background tasks (Redis-backed + Celery adapter) | ⏳ Planned |
| 9 | Caching | ⏳ Planned |
| 10 | Driver expansion (MySQL, MSSQL) + v0.1 polish | ⏳ Planned |

Estimated path to a v0.1 release: 7–9 months of consistent evening-and-weekend work. Aori is a learning-driven personal project; it builds in public so the journey is shared even if the destination shifts.

## Architecture

The full design lives in the planning workspace (not committed here yet). Highlights:

- **Wraps Starlette** for ASGI plumbing (request, response, routing, websocket primitives) — building only the layers that are the framework's identity.
- **Builds from scratch** what is the framework's identity: the ORM, the serializer/REST layer, the admin, the migration tool.
- **Async-first** with sync support via threadpool fallback (Starlette's pattern).
- **Test utilities ship with every phase** — every phase's PR includes its own testing surface.

## Contributing

Aori is a personal learning project. Contributions aren't being accepted yet — but you're welcome to watch, star, or open an issue if you want to follow along or suggest something. Once the framework reaches v0.1, contribution guidelines will land in `CONTRIBUTING.md`.

## License

Apache 2.0 — see [LICENSE](LICENSE).

---

<div align="center">
<sub>Habataitara modorenai. ✈️</sub>
</div>
