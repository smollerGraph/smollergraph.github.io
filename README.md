# smollergraph.github.io

[![Pages](https://github.com/smollerGraph/smollergraph.github.io/actions/workflows/pages.yml/badge.svg)](https://github.com/smollerGraph/smollergraph.github.io/actions/workflows/pages.yml)
[![CI](https://github.com/smollerGraph/smollerGraph/actions/workflows/ci.yml/badge.svg)](https://github.com/smollerGraph/smollerGraph/actions/workflows/ci.yml)
[![Stars](https://img.shields.io/github/stars/smollerGraph/smollerGraph?style=flat&logo=github&label=stars)](https://github.com/smollerGraph/smollerGraph)

This is the built website of smollerGraph, a small graph database being built from scratch in C++ in a
YouTube series. It is deployed to [smollergraph.github.io](https://smollergraph.github.io), and each deploy
replaces what's here.

| Branch | What it has | Where it comes from |
|---|---|---|
| `docs` | the home page, the docs, the explorer and the test coverage report | [`docs/`](https://github.com/smollerGraph/smollerGraph/tree/main/docs) in smollerGraph/smollerGraph, pushed by the CI there |
| `main` | the episodes | the repository the videos are made in |

A push to one of them runs `.github/workflows/pages.yml`, where `.github/compose.py` joins them. It
stops when an address in `.github/addresses.txt` has no page, since the videos link to those.

To change the home page or the docs, open a pull request in
[smollerGraph/smollerGraph](https://github.com/smollerGraph/smollerGraph). The episodes are also in
[the playlist on YouTube](https://www.youtube.com/playlist?list=PLXdS55uOLqMw).
