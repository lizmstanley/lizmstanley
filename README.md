## Hi, I'm Liz.

I'm a backend and database engineer focused on schema design, migrations, multi-tenancy, transactions, and the data access layers that talk to them. Most of my work is PostgreSQL, Python, TypeScript, AWS, and Terraform. I use AI as a force multiplier for my engineering judgment: I own the architecture and design, and I verify what it produces the way I'd review a teammate's code.

My resume and writing are at [lizstanley.com](https://lizstanley.com) ([resume](https://lizstanley.com/resume/)).

I've also been the compiler for the [Bloomington, MN Christmas Bird Count](https://www.bloomingtoncbc.org/) since 2020. It's a complex circle with 24 areas and 80+ observers, so a lot of what I build outside of work solves real problems for it and for Minnesota birding.

### Featured projects

- [kysely-transactional](https://github.com/lizmstanley/kysely-transactional) - Spring-style declarative transaction boundaries for Kysely and PostgreSQL using `AsyncLocalStorage` and standard TC39 decorators. Supports `REQUIRED`, `REQUIRES_NEW`, `MANDATORY`, `NEVER`, and savepoint-backed `NESTED` propagation, lifecycle hooks, row-level security context, and `neverInTransaction` guards. Published on [npm](https://www.npmjs.com/package/kysely-transactional) with a one-command Docker demo.
- [birdspotter](https://github.com/lizmstanley/birdspotter) - Browser-only birding apps with no backend server, so volunteer data stays on your device (bring your own eBird API key). Uses PGlite (PostgreSQL in the browser) with versioned migrations, database-enforced constraints and views, and an optional local database server (`@lizmstanley/cbc-local-db`) compiled to single-file binaries. Includes:
  - [CBC Circle Manager](https://lizstanley.com/birdspotter/cbc/manager/) - For compilers: roster, area assignments, outreach, maps, and results.
  - [CBC Scout](https://lizstanley.com/birdspotter/cbc/scout/) - Phone PWA for field counters: loads an area via QR code, tracks position and party effort, and shows nearby eBird sightings.
  - [Birdspotter](https://lizstanley.com/birdspotter/app/) - Phone PWA for any birder showing recent eBird sightings and hotspots nearby.
- [loon-graphrag](https://github.com/lizmstanley/loon-graphrag) - Hybrid keyword + vector search (OpenSearch with reciprocal rank fusion) and a Neo4j knowledge graph over nearly a century of *The Flicker* and *The Loon* (the Minnesota Ornithologists' Union journal), with volume-and-page citations and held-out F1 evaluation against the human species index.

### More projects

- [birding-schema](https://github.com/lizmstanley/birding-schema) - Shared JSON Schema (draft 2020-12), cross-language conformance test cases, and generated TypeScript and Python types keeping `birdspotter` and `qbird` in sync.
- [cbc-forecast](https://github.com/lizmstanley/cbc-forecast) - Analyzing how count-day weather and land cover shape Christmas Bird Count results using PostGIS, ASOS airport weather, and Annual NLCD raster data.
- [qbird](https://github.com/lizmstanley/qbird) - QGIS plugin in Python for eBird hotspots/sightings and Christmas Bird Count mapping tools.
- [webcam-weather](https://github.com/lizmstanley/webcam-weather) - Overlays live data from my Davis Vantage Pro2 weather station on an Axis webcam stream.
- [cbc_utils](https://github.com/lizmstanley/cbc_utils) and [mou-utils](https://github.com/lizmstanley/mou-utils) - Earlier Python/TypeScript/Puppeteer automation utilities for CBC and MOU data.

### Writing

I write about architecture, data engineering, and building software with AI at [lizstanley.com/blog](https://lizstanley.com/blog/):

- [Making 95 years of The Loon searchable](https://lizstanley.com/blog/searching-the-loon/) - Layout-aware OCR extraction, OpenSearch hybrid search, historical bird name resolution, and held-out evaluation against a hand-built index.
- [Building tools for my bird count, with an AI that doesn't get to make the decisions](https://lizstanley.com/blog/circle-scout-with-claude-code/) - How I plan, scope, prove constraints on real devices, and review while AI writes most of the code.
- [Coordinating 80+ counters across 24 areas for the Bloomington CBC](https://lizstanley.com/blog/coordinating-a-24-area-cbc/) - Reconciling five signup channels with human-gated MCP automation.

When I'm not writing code, I'm probably out watching birds.
