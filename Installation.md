# Installation

Use a **Linux/WSL Bash terminal**, not PowerShell. WSL2 with Ubuntu is the
recommended Windows setup. Install [Conda](https://docs.conda.io/projects/conda/en/stable/user-guide/install/index.html)
first if `conda --version` is unavailable. Bash and system `python3` must also be
on PATH.

Run one command block at a time. If a block returns an error, stop there.
Parenthesised blocks stop on failure without closing your terminal.

## Unpack v1.0.0

Download `VRILE-Structure-v1.0.0.tar.gz` from the
[v1.0.0 Release](https://github.com/chenyw-insar/VRILE-Structure/releases/tag/v1.0.0),
not GitHub's automatic source archive. Adjust these paths:

```bash
WORK_DIR="$HOME/vrile"
ARCHIVE="$HOME/Downloads/VRILE-Structure-v1.0.0.tar.gz"
PACKAGE_DIR="$WORK_DIR/software/VRILE-Structure-v1.0.0"
```

A Windows download such as `C:\Users\Alice\Downloads\VRILE-Structure-v1.0.0.tar.gz`
is `/mnt/c/Users/Alice/Downloads/VRILE-Structure-v1.0.0.tar.gz` in WSL.

```bash
(
  set -euo pipefail
  printf '3f3d63b62f8924536821f3ce4ffe5ba0b97dce93bf7c0dc796b78a7565d112b6  %s\n' "$ARCHIVE" | sha256sum -c -
  if [ -e "$PACKAGE_DIR" ] || [ -L "$PACKAGE_DIR" ]; then
    printf 'Installation directory already exists: %s\n' "$PACKAGE_DIR" >&2
    exit 1
  fi
  mkdir -p "$WORK_DIR/software"
  tar -xzf "$ARCHIVE" -C "$WORK_DIR/software"
  cd "$PACKAGE_DIR"
  sha256sum --check --strict sha256.txt
)
```

Checks should report `OK`. Use a new installation location if the directory
already exists. A checksum failure must be resolved before continuing.

## Create environments

Choose two different, unused names. The names are configurable; the supplied
versions are fixed.

```bash
SCI_ENV=vrile
GMT_ENV=gmt
(
  set -euo pipefail
  cd "$PACKAGE_DIR"
  sha256sum --check --strict sha256.txt
  conda create -y -n "$SCI_ENV" --file config/environment-lock-linux-64.explicit.txt
  conda run -n "$SCI_ENV" python -m pip install --no-deps -r config/requirements-lock-pip.txt
  conda create -y -n "$GMT_ENV" --file config/gmt-lock-linux-64.explicit.txt
  bash scripts/runner/setup_plotting_runtime.sh --create --gmt-env "$GMT_ENV"
)
```

The pip step adds the recorded supplemental packages. Plotting setup creates a
separate PyMuPDF 1.28.2 venv without changing either Conda environment.

## Check installation

```bash
(
  set -euo pipefail
  cd "$PACKAGE_DIR"
  ./run_all.sh --help
  conda run -n "$SCI_ENV" python -c 'import sys,numpy,pandas,scipy; print(sys.version.split()[0],numpy.__version__,pandas.__version__,scipy.__version__)'
  conda run -n "$GMT_ENV" gmt --version
  conda run -n "$GMT_ENV" gs --version
  bash scripts/runner/setup_plotting_runtime.sh --gmt-env "$GMT_ENV"
)
```

Expected versions: Python 3.10.20, NumPy 2.2.6, pandas 2.3.3, SciPy 1.15.2;
GMT 6.6.0; Ghostscript 10.07.1. The runner performs the full environment-lock
check when you start a run.

Next: [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data).
