# Installation

Use **Linux** with Bash and Conda.
Install [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html);
Bash, system `python3` and Conda must be on PATH.

**Tested platform:** Ubuntu 24.04 under WSL (Windows Subsystem for Linux),
which provides a Linux environment on Windows. Other Linux configurations have
not been validated for this release.

Run in order; **stop at the first error**.

## 1. Download and unpack

Download the named **`VRILE-Structure-v1.0.0.tar.gz`** attachment from the
[v1.0.0 Release](https://github.com/chenyw-insar/VRILE-Structure/releases/tag/v1.0.0).
Do not substitute GitHub's automatic “Source code” archive.

Set your paths in Bash; change `ARCHIVE` if your browser saved it elsewhere:

```bash
WORK_DIR="$HOME/vrile"
ARCHIVE="$HOME/Downloads/VRILE-Structure-v1.0.0.tar.gz"
PACKAGE_DIR="$WORK_DIR/software/VRILE-Structure-v1.0.0"
```

Use a new installation directory:

```bash
test ! -e "$PACKAGE_DIR" && test ! -L "$PACKAGE_DIR" && \
  mkdir -p "$WORK_DIR/software" && tar -xzf "$ARCHIVE" -C "$WORK_DIR/software"
cd "$PACKAGE_DIR"
ls README.md RUNBOOK.md run_stage1.sh run_stagex.sh
```

These four files should be listed. If extraction fails or the destination
already exists, stop and choose a different installation location.

## 2. Create the environments

Create these two Conda environments from the supplied locks. Run the commands
in the extracted package directory.

| Environment | Purpose |
| --- | --- |
| **`vrile`** | Scientific Python processing: Stage 1 event catalogues, Stage 3 spatial components and plotting-input preparation. |
| **`gmt`** | Atmospheric diagnostics and floor015 calculations, M023 cross-scale analysis, plus GMT/Ghostscript figure production. |

```bash
SCI_ENV=vrile
GMT_ENV=gmt
conda create -y -n "$SCI_ENV" --file config/environment-lock-linux-64.explicit.txt
conda run -n "$SCI_ENV" python -m pip install --no-deps -r config/requirements-lock-pip.txt
conda create -y -n "$GMT_ENV" --file config/gmt-lock-linux-64.explicit.txt
bash scripts/runner/setup_plotting_runtime.sh --create --gmt-env "$GMT_ENV"
```

Pip supplies pinned supplemental science packages. Plotting setup creates a
separate **PyMuPDF 1.28.2** venv for vector assembly, without changing either
Conda environment.

Environment names are configurable: change `SCI_ENV` / `GMT_ENV` before creating
them and use the same names when running. Set these variables again in any new
terminal. If an environment already exists, reuse it only if it matches the
supplied lock; otherwise use a different name. Do not upgrade locked packages
in place.

## 3. Check the installation

```bash
./run_stage1.sh --help
conda run -n "$SCI_ENV" python -c 'import sys,numpy,pandas,scipy; print(sys.version.split()[0],numpy.__version__,pandas.__version__,scipy.__version__)'
conda run -n "$GMT_ENV" gmt --version
conda run -n "$GMT_ENV" gs --version
bash scripts/runner/setup_plotting_runtime.sh --gmt-env "$GMT_ENV"
```

Expected: Python **3.10.20**, NumPy **2.2.6**, pandas **2.3.3**, SciPy **1.15.2**;
GMT **6.6.0**, Ghostscript **10.07.1**, and a successful plotting-runtime check.
The runner checks full locks and source integrity automatically. These
installation checks do not start science.

<details>
<summary>Optional: verify the downloaded archive</summary>

Before unpacking, download `SHA256SUMS` from the same Release beside the archive.
With `ARCHIVE` set as above:

```bash
(cd "$(dirname "$ARCHIVE")" && sha256sum --check --ignore-missing SHA256SUMS)
```

The downloaded archive must report `OK`. This optional download check does not
replace the software's automatic runtime checks.

</details>

Next: [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data).
