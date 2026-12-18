# Changes from upstream

This repository, `research-software-systems/ucvm`, is SCEC's Unified Community Velocity
Model software ([SCECcode/ucvm](https://github.com/SCECcode/ucvm), BSD-3-Clause), pinned
at a known commit, with any changes of ours documented on top. It is not a SCEC release.
We use this build until SCEC tags an equivalent release, then move to that tag. Any pull
request to SCEC is opened by the maintainer of this fork personally.

## Base

| | |
|---|---|
| Upstream | `https://github.com/SCECcode/ucvm`, branch `main` |
| Base commit | `ea26c74` (SCEC `main`, 2026-12-10, "Merge pull request #77 from SCECcode/target_v2610"), the candidate for UCVM 26.10 (SCEC's changelog: "TARGET release UCVM_2610"; not tagged at the base) |
| Previous base | `172fdee` (SCEC `main`, 2026-08-21, UCVM 25.7 line): what the SW4 3D install and the Vs30 service ran until this base replaced it. Tagged here as `ucvm-2026.08-172fdee` |
| Our branch | `bt3-scec-main`; tag `ucvm-2026.12-ea26c74` |
| Models built | `cvmsi` (CVM-S4.26.M01), `sfcvm` (SF Bay CVM), `sfcvm211` (SFCVM 21.1, new at this base), `shakeout2` (cvmsi with the Ely taper GTL, new at this base). The Vs30 and elevation etrees `ucvm.e` and `ucvm_utah.e` are always installed |
| Upstream checked | 2026-12-18: SCEC `main` at `ea26c74`, 0 commits past the base |

## What changed upstream between the two bases (87 commits)

For cvmsi and sfcvm, the changes are packaging and build fixes, not model changes. The
tarballs are repackaged at `v26_10` with new md5s. The model repositories add python3,
stricter-gcc casts and geomodelgrids `v26_10` for sfcvm. cvmsi's `make_data_files.py` is
unchanged since 2026-08-07. Core UCVM adds a floating-point tolerance on the interpolation
depth check (`src/ucvm/ucvm.c`), MPI and `ucvm2mesh` work, and fetches netcdf-c from
SCEC's Globus. New: the `sfcvm211` and `shakeout2` models, updated CVM-H basin models and
the TileDB library. A build on this base must reproduce the previous base's cvmsi and
sfcvm answers at the reference points before it is used.

## Large files

The model tarballs, the model data their build scripts fetch, and the libraries are not
in git. They are kept, md5-checked and with a manifest, in our reference-data archive
under `ucvm/<base commit>/`, so a build does not depend on
SCEC's servers.

## How changes are referenced

Each change of ours has an id in the table below (`UCVM-RSS-n`). Commit messages and these
notes cite only those ids and a plain reason; they do not refer to private trackers or
repositories. (Commits before 2026-12-18 still carry such references; history is not rewritten.)

## Changes carried

| Id | Summary | Files | Upstream |
|---|---|---|---|
| UCVM-RSS-1 | sfcvm211: build from SCECcode/sfcvm211 `e7bc695` (packaged by us), not the stale served tarball | `setup/setup.list` (SFCVM211 md5sum) | Not offered; for the maintainer to report |

### UCVM-RSS-1: sfcvm211 tarball

- **Problem.** At `ea26c74`, `setup.list` gives SFCVM211 md5 `88bea0b896334cfe9f3d3f7c1b12e4ab`,
  but the file SCEC serves at `ucvm/v26_8_1/model/sfcvm211.tar.gz` (checked 2026-12-18) has
  md5 `a65ab2c95dc012a6fafcb168668dc21d`. Its newest file is dated 2026-08-28, before
  SCECcode/sfcvm211 `2998b5d` (python3), `c236b03` (missing import) and `e7bc695`
  (casts for stricter gcc, dependencies `Makefile.am`). `check_largefiles_md5.py`
  therefore rejects it, and no file matching SCEC's md5 is published.
- **Change.** We package SCECcode/sfcvm211 at `e7bc69550496762f557757e196ca687f0a4dc895`
  with entries `./sfcvm211/…`, as SCEC packages it (`ucvm_setup.py` extracts with
  `--strip 2`; a first package with entries `sfcvm211/…` lost a level and failed the
  2026-12-18 build), mtime 0 and owner 0. It is kept in our reference archive as
  `ucvm/ea26c74…/largefiles/sfcvm211-e7bc69550496-dot.tar.gz` (staged as
  `sfcvm211.tar.gz` for a build), and the md5 here is that file's. The URL is
  unchanged, so a download from SCEC's server fails the check: a build of this fork
  takes the archived file. The served tarball is archived beside it.
- **Effect on results.** None on the model data, which `make_data_files.py` downloads
  separately (`USGS_SFCVM_v21-1_detailed.h5`, `USGS_SFCVM_v21-0_regional.h5`).
- **Drop when** SCEC publishes a tarball matching its `setup.list`.
