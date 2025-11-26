# HPC for AMOS

This page shows the minimum you need to successfully log in, check GPUs, set up Python, run jobs, move files, and use Git on the FAU HPC from Windows, macOS, or Linux.

---

## 1) Prerequisites

- **FAU VPN** connected (required off‑campus).
- **HPC account** (AMOS-provided username, e.g., `amos112v`).
- **SSH key** on your laptop (recommended: ed25519).
- **GitHub account** (for pushing code).

> If VPN is down or you get timeouts, connect to FAU VPN first, then try again.

---

## 2) Make an SSH key (one-time, on your laptop)

**Windows (PowerShell)** or **macOS/Linux (Terminal)**:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/id_ed25519_fau
# Press Enter for passphrase (or set one if you prefer)
```

Copy the public key to your clipboard:

- macOS/Linux:
  ```bash
  cat ~/.ssh/id_ed25519_fau.pub
  ```
- Windows:
  ```powershell
  type $env:USERPROFILE\.ssh\id_ed25519_fau.pub
  ```

Add this key to **HPC Portal**, It takes minimum 2 hours to get activated properly.

---

## 3) Set up `~/.ssh/config` (makes login one word)

On **your laptop** create/edit `~/.ssh/config` and put this (replace `amosXXXX` with your HPC username):

```text
# Jump host (Dialogue server) + handy alias "fau-hpc"
Host csnhr.nhr.fau.de csnhr fau-hpc
    HostName csnhr.nhr.fau.de
    User amosXXXX
    IdentityFile ~/.ssh/id_ed25519_fau
    IdentitiesOnly yes
    PasswordAuthentication no
    PreferredAuthentications publickey

# Cluster front-end (example: woody)
Host woody.nhr.fau.de woody
    HostName woody.nhr.fau.de
    User amosXXXX
    ProxyJump csnhr.nhr.fau.de
    IdentityFile ~/.ssh/id_ed25519_fau
    IdentitiesOnly yes
    PasswordAuthentication no
    PreferredAuthentications publickey
```

Now login is simply:

```bash
ssh woody     # will hop via csnhr automatically
```

> **If it still asks for a password**: check file permissions (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_* && chmod 644 ~/.ssh/*.pub`), and run with debug: `ssh -vvv woody`.

---

## 4) Know your paths

On HPC, after login:

```bash
echo "$HOME"    # your home
echo "$WORK"    # team/project work area (if defined)
```

We standardize a project path (works even if `$WORK` is unset):

```bash
export PROJ_WORK="${WORK:-$HOME}/amos_timeseries"
mkdir -p "$PROJ_WORK"
echo "export PROJ_WORK=\"$PROJ_WORK\"" >> ~/.bashrc
```

Re-source your shell or relogin, then:

```bash
echo "$PROJ_WORK"
```

---

## 5) Python environment (Conda/Mamba)

If `conda` is **available**:
```bash
conda create -y -n kelmarsh python=3.12 pandas pyarrow numpy fastparquet
conda activate kelmarsh
```

If `conda` is **not found**, use **micromamba** (fast & user-local):
```bash
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | tar -xvj bin/micromamba
./bin/micromamba shell init -s bash -p ~/micromamba
exec $SHELL
micromamba create -y -n kelmarsh python=3.12 pandas pyarrow numpy fastparquet
micromamba activate kelmarsh
```

Verify:
```bash
python -c "import sys, pandas as pd; print(sys.version); print('pandas', pd.__version__)"
```

---

## 6) Slurm basics (running work / checking GPUs)

List partitions and spot GPU queues:
```bash
sinfo -o '%P %10a %20F %N' | grep -i gpu
```

Interactive shell on a GPU node (replace `<gpu-partition>` with the actual name):
```bash
srun -p <gpu-partition> --gres=gpu:1 --pty bash -i
nvidia-smi
```

Submit a batch job:
```bash
cat > run_example.slurm << 'SLURM'
#!/bin/bash
#SBATCH -J demo
#SBATCH -p <gpu-partition>
#SBATCH --gres=gpu:1
#SBATCH -t 00:15:00
#SBATCH -o logs/%x-%j.out

source ~/.bashrc
micromamba activate kelmarsh  # or: conda activate kelmarsh
python -c "import time; print('Hello from node'); time.sleep(5)"
SLURM

mkdir -p logs
sbatch run_example.slurm
squeue -u "$USER"
```

Cancel a job:
```bash
scancel <jobid>
```

---

## 7) Moving files (to/from HPC)

**From laptop → HPC** (with ProxyJump):
```bash
# upload local file to your home on woody
scp -J csnhr.nhr.fau.de ./local.file woody:~/
```

**From HPC → laptop**:
```bash
scp -J csnhr.nhr.fau.de woody:~/result.csv ./
```

**Rsync** for folders (resumable):
```bash
rsync -avz -e "ssh -J csnhr.nhr.fau.de" ./local_dir/ woody:~/remote_dir/
```

---

## 8) Git on HPC (SSH remote recommended)

Configure identity (once):
```bash
git config --global user.name  "Your Name"
git config --global user.email "your_email@example.com"
```

Clone the team repo:
```bash
mkdir -p ~/work && cd ~/work
git clone git@github.com:amosproj/amos2025ws03-rtdip-timeseries-forecasting.git
cd amos2025ws03-rtdip-timeseries-forecasting
git checkout -b feature/scada-dataset-preprocessing
```

Add & commit:
```bash
git add path/to/your/files
git commit -m "Feat: Add preprocessing + docs"
git push -u origin feature/scada-dataset-preprocessing
```

> If you accidentally cloned with HTTPS, switch to SSH:
```bash
git remote set-url origin git@github.com:amosproj/amos2025ws03-rtdip-timeseries-forecasting.git
```

---

## 9) Troubleshooting quick list

- **Asks for password**: wrong key, wrong IdentityFile path, or permissions. Check `ssh -vvv woody`.
- **`conda: command not found`**: use micromamba section above.
- **No GPUs**: use `sinfo | grep -i gpu` to find the correct partition; ask AMOS/HPC support for access.
- **Permission denied on write**: ensure you are writing under `$HOME` or `$WORK` you own.
- **Long queues**: try a shorter time (`-t 00:10:00`) or different partition if allowed.
