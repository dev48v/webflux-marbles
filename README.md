# 〰️ WebFlux Marbles

> **A live marble diagram for Spring WebFlux / Project Reactor.** A `Flux` emits values over time; toggle operators and press play to watch `map`, `filter`, `take`, and `delay` transform the stream marble by marble — including how `take` completes it early.

<p align="center">
  <a href="https://dev48v.github.io/webflux-marbles/"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
  <a href="#what-it-shows">What it shows</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run locally</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-d946ef" />
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-d946ef" />
  <img alt="Project Reactor" src="https://img.shields.io/badge/Project-Reactor-6db33f" />
</p>

---

## Why

Reactive code reads like a list of operators but *behaves* like a stream over time — which is exactly what a plain code sample can't show. Marble diagrams are the canonical way to explain Reactor/RxJS; this one is animated and interactive, aimed at the Spring WebFlux `Flux`/`Mono` API.

## What it shows

A `Flux.range(1, 8)` emitting over time, with a live source lane and output lane:

- **`.filter(n -> n % 2 == 0)`** — drops odd values before they continue.
- **`.map(n -> n * 2)`** — transforms each value that passes.
- **`.take(N)`** — takes the first N, then **completes the stream early** (the green `onComplete` bar) — later source values never even run.
- **`.delayElements(300ms)`** — shifts the whole output lane to the right.
- **`Mono` toggle** — switch the source to a `Mono` that emits **at most one** value then completes.

Press **play** and a playhead sweeps the timeline, revealing each marble as the stream reaches it.

## The reactive idea it drives home

- **Operators are lazy.** Nothing runs until you `subscribe()` — building the pipeline just describes it. The code panel calls this out (`// nothing runs until here`).
- **`take` short-circuits upstream.** Once satisfied, it cancels the source — so a `take(3)` over an expensive/infinite source only ever produces 3.
- **Everything is a stream over time**, not a collection you loop — which is why order + timing (`delayElements`) matter.

## Run it locally

```bash
open index.html          # macOS
start index.html         # Windows
python -m http.server 8000   # or serve → http://localhost:8000
```

## Note

A teaching model — the operator semantics match Project Reactor; timings are illustrative. For real streams, `Flux`/`Mono` from `reactor-core` behave exactly this way (and Spring WebFlux controllers return them directly).

## Contributing

Ideas: `flatMap`/`concatMap` (inner streams), `merge`/`zip` (two sources), backpressure/`onBackpressureBuffer`, error + `onErrorResume`, hot vs cold. PRs welcome.

**If this made reactive streams click, a ⭐ helps others find it.**

## License

MIT © [dev48v](https://github.com/dev48v)
