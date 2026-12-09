# Docker/apptainer version of simcodes for SIMBA

The simulation codes that [SIMBA](https://github.com/astec-stfc/simba) drives, in one image
(`ghcr.io/astec-stfc/simcodes-docker:<tag>`, built by `.github/workflows/deploy.yaml`, which also flattens it to an
Apptainer image). With it a machine needs Docker, and its own copies of the codes the image cannot carry (below).

The codes are compiled in a `build` stage; the image keeps only their install trees and the libraries they link
(about 7 GB, most of it the conda environment). Running the workflow by hand on `master` publishes `:master`, which
moves; publishing a GitHub release publishes `:<release tag>`, which does not, so pin that for reproducible runs.

## Available codes

Compiled, under `/simcodes`:

 * [Elegant](https://github.com/rtsoliday/elegant) and Pelegant (with [SDDS](https://github.com/rtsoliday/SDDS))
 * [OPAL](https://github.com/OPALX-project/OPAL.git)
   * [OpenMPI 4.0.3](https://www.open-mpi.org/software/ompi/v4.0/)
   * [H5Hut](https://github.com/eth-cscs/h5hut) Not authorative
 * [Genesis](https://github.com/svenreiche/Genesis-1.3-Version4)
 * [HiPACE++](https://github.com/Hi-PACE/hipace) (conda-forge, CPU with OpenMP, in its own conda environment), `hipace` on `PATH`
 * [Ptarmigan](https://github.com/tgblackburn/ptarmigan) (serial, with HDF5 output), `ptarmigan` on `PATH`

Python, in the image's own Python (`/opt/conda/bin/python`, first on `PATH`):

 * [Bmad](https://www.classe.cornell.edu/bmad/) with Tao, through `pytao`
 * [SIMBA](https://github.com/astec-stfc/simba) itself (the latest release at build time), with its `simcodes` and
   `fbpic` extras: [Ocelot](https://github.com/ocelot-collab/ocelot), [Xsuite](https://github.com/xsuite),
   [Cheetah](https://github.com/desy-ml/cheetah), [Wake-T](https://github.com/AngelFP/Wake-T) and
   [FBPIC](https://github.com/fbpic/fbpic) (on the CPU), at the versions that SIMBA release asks for
   (`--build-arg SIMBA_SPEC=...` picks another), but not `cpymad` (below)
 * [ImpactX](https://github.com/BLAST-ImpactX/impactx) (conda-forge, without MPI)
 * [TBB](https://github.com/uxlfoundation/oneTBB) (`tbb`), so that numba (FBPIC, Wake-T) uses its TBB threading layer:
   numba's OpenMP layer would reset the OpenMP thread count that ImpactX shares, and ImpactX then fails with "Not
   enough tiles for the number of OpenMP threads"
 * [Slipstream](https://github.com/astec-stfc/slipstream) (a GitHub release, `--build-arg SLIPSTREAM_VERSION=...`)

The conda-forge builds of ImpactX and HiPACE++ need an x86-64-v3 (AVX2) CPU.

Not in the image:

 * [ASTRA](https://mpy.desy.de/astra/) and [CSRTrack](https://www.desy.de/xfel-beam/csrtrack/): DESY allows free
   non-commercial use but not redistribution. Download them from DESY yourself and mount them into the image (see
   [Codes you install yourself](#codes-you-install-yourself)); the libraries they need (OpenMPI 4.0.3 for parallel
   ASTRA) are in it
 * [MAD-X](https://github.com/MethodicalAcceleratorDesign/MAD-X), which SIMBA runs through `cpymad`: CERN's licence
   does not allow passing MAD-X on without permission, and `cpymad` has it built in. Install it yourself from PyPI (see
   [Codes you install yourself](#codes-you-install-yourself))
 * [GPT](https://www.pulsar.nl/gpt/), which is licensed: mount your own installation (see
   [Codes you install yourself](#codes-you-install-yourself))
 * [RF-Track](https://gitlab.cern.ch/rf-track): its licence (CERN proprietary) allows free use but does not say it may
   be redistributed. Install it yourself from PyPI, like `cpymad` (see
   [Codes you install yourself](#codes-you-install-yourself))
 * [BDSIM](https://github.com/bdsim-collaboration/bdsim): it needs Geant4 and ROOT, which would make the image several
   GB larger

## Using it

From SIMBA on the host, with the compiled codes in the image (the Python codes, ImpactX, FBPIC, Slipstream and Bmad
included, then run in the host's Python, so they have to be installed there):

```python
Framework(directory=..., container_runtime="docker")   # SIMBA runs `docker run ... ghcr.io/astec-stfc/simcodes-docker:<tag>`
```

Inside the image, with the image's SIMBA: nothing runs in a second container, and the Python
codes are the image's. `SIMCODES=/simba-codes` holds links named as SIMBA expects its `posix` layout (`OPAL/bin/opal`,
`Genesis/genesis4`, `Bmad/lib/libtao.so`, and empty `ASTRA`, `CSRTrack` and `python` directories to mount those on), `elegant`,
`Pelegant`, `ptarmigan`, `hipace` and the SDDS toolkit (`sdds2stream`, `sddsprocess`, ...) are on `PATH`, and `TAO_DIR` is set:

```python
Framework(directory=..., simcodes=os.environ["SIMCODES"])   # no container_runtime
```

## Testing the image

`.github/tests/smoke.sh` starts every code and makes it do one small real thing (a tracked beam, a twiss, an MPI start).
The workflow runs it on the freshly built image before the image is pushed; by hand:

```bash
docker run --rm -v "$PWD/.github/tests:/tests:ro" --entrypoint bash IMAGE /tests/smoke.sh
```

It is not a physics test: the [integration tests](https://github.com/astec-stfc/simba-integration-tests) compare the codes with each other.

## Codes you install yourself

DESY's licence lets anyone download ASTRA and CSRTrack for non-commercial use, but not pass them on, so they are not in the
image. Download them from DESY's pages, then mount the directories holding them on the empty `/simba-codes/ASTRA` and
`/simba-codes/CSRTrack`, where SIMBA looks for them:

```bash
docker run -v ~/astra:/simba-codes/ASTRA:ro -v ~/csrtrack:/simba-codes/CSRTrack:ro ... IMAGE
apptainer run --bind ~/astra:/simba-codes/ASTRA,~/csrtrack:/simba-codes/CSRTrack simcodes-apptainer.sif
```

`~/astra` holds `Astra` and `generator`, `~/csrtrack` holds `csrtrack_1.204_Linux_x86_64_serial`, all executable.
ASTRA (v4.0, 64-bit Linux) is on [DESY's ASTRA page](https://mpy.desy.de/astra/); to fetch it into `~/astra`:

```bash
ASTRA_URL=https://mpy.desy.de/sites/sites_desygroups/sites_extern/site_mpy/content/e329535/e329669/toggle_text329670
mkdir -p ~/astra && cd ~/astra && \
    curl -fsSL -o Astra "$ASTRA_URL/text329671/Astr.Astra" && \
    curl -fsSL -o generator "$ASTRA_URL/text329672/generato.generator" && \
    chmod +x Astra generator
```

The parallel ASTRA (OpenMPI) is on the same page, under "Parallel ASTRA for 64bit Linux".

GPT is licensed by Pulsar Physics and comes with its licence key. Mount your installation (the directory with `bin/gpt`,
`bin/gdfa`, `bin/mr`, ...) on the empty `/simba-codes/GPT`, and pass the key in `GPTLICENSE`:

```bash
docker run -e GPTLICENSE -v ~/gpt:/simba-codes/GPT:ro ... IMAGE
```

SIMBA, with `container_runtime`, mounts all three from its SimCodes directory (`<simcodes>/ASTRA`, `<simcodes>/CSRTrack`,
`<simcodes>/GPT`) itself; `simba-codes fetch` downloads ASTRA and CSRTrack there from DESY.

MAD-X (through `cpymad`) and RF-Track are Python packages on PyPI that the image cannot carry either. With
`container_runtime`, SIMBA runs them in the host's Python, so `pip install cpymad RF_Track` there is all it takes. For
SIMBA inside the image, install them (from PyPI, with the image's own pip, so they are built for the image's Python) into
a directory of your own, and mount that on `/simba-codes/python`, which is on the image's Python path after its own
packages:

```bash
mkdir ~/simba-python
docker run --rm --user "$(id -u):$(id -g)" -v ~/simba-python:/simba-codes/python IMAGE \
    -c 'pip install --no-cache-dir --no-deps --target /simba-codes/python cpymad RF_Track'
docker run -v ~/simba-python:/simba-codes/python:ro ... IMAGE
```

(`--no-deps`: what they need besides themselves, NumPy and `cpymad`'s `minrpc`, is in the image.) With Apptainer, the
same with `apptainer exec --bind ~/simba-python:/simba-codes/python simcodes-apptainer.sif pip install ...`.

The smoke test runs ASTRA, CSRTrack and MAD-X when they are mounted, and skips them otherwise.

## Licences and sources

The licence of every code is in [`LICENSES/`](LICENSES/), and in the image under `/simcodes/LICENSES` (`GPL-3.0.txt` is
the GPL for the codes that only refer to it). The texts are taken at the versions below; update them when a version
changes. The GPL codes' source is at the version named here.

| code | version | licence | source |
|------|---------|---------|--------|
| Elegant, Pelegant | 2026.4.0 | Argonne/UChicago open licence | [`elegant-2026.4.0`](https://github.com/rtsoliday/elegant/tree/elegant-2026.4.0) |
| SDDS (in Elegant, the toolkit in `/simcodes/SDDS/bin/Linux-x86_64`, and `defns.rpn`) | `master` at build time | Argonne/UChicago open licence | [SDDS](https://github.com/rtsoliday/SDDS) |
| OPAL | 2024.1.0 | GPL-3 | [`OPAL-2024.1.0`](https://github.com/OPALX-project/OPAL/tree/OPAL-2024.1.0), built by this repo's Dockerfile |
| H5hut | `master` at build time | BSD-3-Clause-LBNL | [H5hut](https://github.com/eth-cscs/h5hut) |
| OpenMPI | 4.0.3 | BSD-3-Clause | [openmpi-4.0.3.tar.gz](https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.3.tar.gz) |
| Genesis 1.3 v4 (conda-forge) | 4.6.16 | GPL-3 | [`v4.6.16`](https://github.com/svenreiche/Genesis-1.3-Version4/tree/v4.6.16) |
| Bmad, Tao (conda-forge) | the latest at build time (`conda list bmad`) | GPL-3 | the [bmad-ecosystem](https://github.com/bmad-sim/bmad-ecosystem/releases) release of that version |
| HiPACE++ (conda-forge) | 26.11 | BSD-3-Clause-LBNL | [`v26.11`](https://github.com/Hi-PACE/hipace/tree/v26.11) |
| ImpactX (conda-forge) | 26.11 | BSD-3-Clause-LBNL | [`26.11`](https://github.com/BLAST-ImpactX/impactx/tree/26.11) |
| Ptarmigan | 1.6.1 | Apache-2.0 | [`v1.6.1`](https://github.com/tgblackburn/ptarmigan/tree/v1.6.1) |
| Ocelot, Cheetah, Wake-T | as SIMBA asks (`pip show`) | GPL-3 | in the image (Python), and on PyPI |
| Xsuite, SIMBA | as SIMBA asks (`pip show`) | Apache-2.0 | in the image (Python), and on PyPI |
| FBPIC | as SIMBA asks (`pip show`) | BSD-3-Clause-LBNL | in the image (Python), and on PyPI |
| Slipstream | 1.3.0 | Apache-2.0 | [`v1.3.0`](https://github.com/astec-stfc/slipstream/tree/v1.3.0) |

The libraries the codes link come from AlmaLinux 9 and EPEL packages (sources in their source RPMs) and from
conda-forge (`conda list` gives each package's version; its licence is on its conda-forge feedstock). The Python packages
installed with pip carry their licences in their `*.dist-info` directories.

## Known issues

 * Pelegant is linked against MPICH, but the `mpiexec` first on `PATH` is the OpenMPI 5 one of the conda environment, so
   `mpiexec -np 2 Pelegant` fails. `/usr/lib64/mpich/bin/mpiexec` launches it, and is what SIMBA's `Executables.yaml` uses
   (SIMBA versions that still call plain `mpiexec` cannot run Pelegant in the image).
