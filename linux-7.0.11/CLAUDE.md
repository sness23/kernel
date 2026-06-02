# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The complete Linux kernel source tree (`VERSION 7.0.11`, NAME "Baby Opossum Posse") — ~93k
files across all 24 architectures, with Rust support present under `rust/`. There is no
application here: the build product is `vmlinux` plus loadable modules (`*.ko`). A `.config`
is already checked in, configured for **x86 / x86_64** (`# Linux/x86 7.0.11 Kernel Configuration`).
The tree is currently unbuilt (no `vmlinux`/`System.map`).

## Contribution attribution (repo-specific — read first)

This tree ships `Documentation/process/coding-assistants.rst`, and the `README` directs AI
assistants to it. Its rules govern any commit you author here:

- **Never add a `Signed-off-by:` tag.** Only a human can certify the Developer Certificate of
  Origin. The human submitter reviews the change and adds their own `Signed-off-by:`.
- **Do add an `Assisted-by:` tag** in the form
  `Assisted-by: AGENT_NAME:MODEL_VERSION [tool1] [tool2]`, e.g.
  `Assisted-by: Claude:claude-opus-4-8 coccinelle sparse`. List only specialized analysis
  tools (coccinelle, sparse, smatch, clang-tidy) — not git/gcc/make/editors.
- All code must be GPL-2.0-only compatible and carry an appropriate `SPDX-License-Identifier`.

This overrides the global default commit trailer for work done in this tree.

## Build / configure

Kbuild is the build system; invoke `make` from the tree root. The architecture comes from the
`.config` (x86_64 here); cross-compile with `ARCH=<arch> CROSS_COMPILE=<prefix>`.

```sh
make x86_64_defconfig      # regenerate a default x86_64 .config (configs in arch/<arch>/configs/)
make olddefconfig          # reconcile existing .config after pulling new options (use after edits)
make menuconfig            # interactive config TUI
make -j$(nproc)            # build vmlinux + all in-tree modules
make -j$(nproc) modules    # modules only
make path/to/file.o        # compile a single object (fastest way to check one file builds)
make drivers/net/          # build just one subdirectory
make M=drivers/foo         # build an external/out-of-tree module dir
make O=../build ...        # out-of-tree build (keeps the source tree clean)
make clean                 # drop build artifacts; `make mrproper` also removes .config
```

Rust is **not** enabled in the current `.config` (`CONFIG_RUST` unset). To work on `rust/`
you must `make rustavailable` to verify the toolchain, then enable `CONFIG_RUST`.

## Tests

- **KUnit** (in-kernel unit tests): `tools/testing/kunit/kunit.py run` builds a UML kernel and
  runs registered suites. Filter with `tools/testing/kunit/kunit.py run '<suite>.*'`.
- **kselftest** (userspace selftests): `make -C tools/testing/selftests run_tests`, or build a
  single group with `make -C tools/testing/selftests/<group>`.
- Boot-testing a built kernel is typically done under QEMU/UML, not on the host.

## Static analysis & style (run before proposing a patch)

```sh
scripts/checkpatch.pl --strict -g HEAD     # lint your most recent commit
scripts/checkpatch.pl --strict <file.patch># lint a patch file
git diff | scripts/checkpatch.pl -          # lint unstaged changes
make C=1                                    # sparse on rebuilt files (C=2 = all files)
make coccicheck                             # Coccinelle semantic patches (scripts/coccinelle/)
make M=drivers/foo CHECK=smatch C=1         # smatch, if installed
make clang-format                           # apply .clang-format
```

`scripts/get_maintainer.pl <file-or-patch>` lists the maintainers and mailing lists a change
must be sent to — use it to find ownership before touching an unfamiliar subsystem.

## Architecture map (where things live)

Subsystem roots, each largely self-contained with its own `Kconfig`/`Makefile`:

| Path | Subsystem |
|------|-----------|
| `kernel/` | Core: scheduler (`kernel/sched/`), RCU, locking, time, tracing, cgroups |
| `mm/` | Memory management — page allocator, slab, VM, page cache |
| `fs/` | VFS layer + individual filesystems (`fs/ext4/`, `fs/btrfs/`, …) |
| `net/` | Networking stack (`net/ipv4/`, `net/core/`, …) |
| `drivers/` | Device drivers (largest tree by far — ~147 subdirs) |
| `arch/<arch>/` | Per-architecture code; boot, asm, arch-specific syscalls |
| `include/linux/` | Core kernel-internal headers; `include/uapi/` is the userspace ABI |
| `block/` | Block layer / I/O scheduling |
| `io_uring/` | io_uring async I/O |
| `ipc/`, `virt/`, `crypto/`, `security/`, `sound/` | IPC, virtualization (KVM), crypto API, LSMs, ALSA |
| `rust/` | Rust abstractions, bindings, and the `kernel` crate |
| `lib/` | In-kernel library code (data structures, helpers) |
| `tools/` | Userspace tooling: `kunit`, `selftests`, `perf`, `bpf`, etc. |
| `scripts/` | Build/lint/maintenance scripts (checkpatch, kconfig, coccinelle) |
| `samples/`, `Documentation/` | Example code; reStructuredText docs (`make htmldocs`) |

Cross-cutting conventions that span many files: the `Kconfig` symbol graph gates what compiles;
`MAINTAINERS` maps paths → owners/lists; subsystem behavior often depends on config options, so
when reading code check the relevant `CONFIG_*` guards. The userspace ABI lives in
`include/uapi/` and must never be broken.

## Patch workflow

Kernel development is patch/email based, not pull-request based. One logical change per commit;
commit messages explain *why*. Validate with `checkpatch.pl`, identify recipients with
`get_maintainer.pl`, and format series with `git format-patch`. See
`Documentation/process/submitting-patches.rst` and `coding-style.rst`.
