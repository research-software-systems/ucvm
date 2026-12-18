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
sfcvm answers at the reference points before it is used (bbpservices-dev BT3).

## Large files

The model tarballs, the model data their build scripts fetch, and the libraries are not
in git. They are kept, md5-checked and with a manifest, in our reference-data archive
under `ucvm/<base commit>/` (bbpservices-dev BT3, T241), so a build does not depend on
SCEC's servers.

## Changes carried

None yet.
