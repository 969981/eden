# TZDB 230326 dependency archive

This file is a base64 transport encoding of the **unaltered** public release artifact from the official Eden dependency repository. It contains generated public-domain time-zone data, not firmware, keys, game data, or converter source code.

- Official project: https://git.eden-emu.dev/eden-emu/tzdb_to_nx
- Release: https://git.eden-emu.dev/eden-emu/tzdb_to_nx/releases/tag/230326
- Exact source URL: https://git.eden-emu.dev/eden-emu/tzdb_to_nx/releases/download/230326/230326.tar.gz
- Tag Git object: d548b3bca566a5224468e77f275437b990bd147d
- Official attachment ID: 944
- Size in bytes: 113905
- SHA512: cce65a12bf90f4ead43b24a0b95dfad77ac3d9bfbaaf66c55e6701346e7a1e44ca5d2f23f47ee35ee02271eb1082bf1762af207aad9fb236f1c8476812d008ed
- Eden pinned SHA512: https://github.com/969981/eden/blob/b0af49172778b3a99fde10f8d164c0a2b88e4b00/cpmfile.json

The official project's version-tagged [README](https://git.eden-emu.dev/eden-emu/tzdb_to_nx/src/tag/230326/README.md) identifies the generated time-zone data in its release archives as public domain and documents its origin in the IANA time-zone database (https://www.iana.org/time-zones; https://github.com/eggert/tz). The converter CMake/C++ source code is MIT licensed (copyright © 2023 lat9nq); three source files in its eggert/tz submodule are BSD-3-Clause licensed. Those converter/submodule source files are not contained in this unmodified data archive. Original notices and terms are at https://git.eden-emu.dev/eden-emu/tzdb_to_nx/src/tag/230326/LICENSE and https://github.com/eggert/tz/blob/main/LICENSE.

Archive inspection: 622 entries, comprising directories, binaryList.txt, version.txt (230326), and generated zoneinfo data only; no symlinks, hardlinks or unsafe paths. No contents have been edited. The Linux workflow verifies the exact metadata, byte count and SHA512 against the checked-out upstream source before pre-seeding CPM's archive cache. The upstream CPM still performs its own expected-hash check and archive extraction. If a future upstream revision changes the dependency metadata or digest, normal upstream fetching is used instead.
