+++
title = "About"
template = "info-page.html"
path = "about"

[extra]
toc = false
quick_navigation_buttons = false
+++

I'm **HoanNV** (Nguyen Van Hoan), a systems and storage engineer based in Vietnam.

Most of my work revolves around distributed storage internals, Linux I/O paths (`io_uring`, NVMe, NVMe-oF), RDMA RoCEv2, Raft consensus, OpenStack, and Kubernetes storage infrastructure.

### What I Build

- **[RustStor](https://ruststor.com)** — Distributed block storage engine written in Rust (`io_uring` raw NVMe, Dual-Stack RDMA RoCEv2/QUIC, OpenRaft, OpenStack Cinder, Kubernetes CSI).
- **[RustStorFS](https://ruststorfs.com)** — Distributed file system written in Rust (Zero-PG placement, 64-shard in-memory MDS, ParallelRaft, unified S3 + POSIX / pNFS / PyO3, OpenStack Manila).

### What This Blog Is For

This site is my personal engineering notebook: debugging war stories, benchmark audits, distributed systems trade-offs, and Linux storage notes. Product architecture docs and raw benchmark suites live in their respective GitHub repositories ([github.com/ruststor](https://github.com/ruststor) and [github.com/ruststorfs](https://github.com/ruststorfs)).

### Contact

- GitHub: [github.com/ruststor](https://github.com/ruststor) / [github.com/ruststorfs](https://github.com/ruststorfs)
- Email: `contact@ruststor.com`
