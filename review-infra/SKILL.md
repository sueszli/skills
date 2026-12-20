---
name: review-infra
description: Makes builds, tests, pre-commit hooks and jobs on a shared Slurm cluster fast and predictable. Use when you set up or change a toolchain, a pre-commit pipeline, an allocation script, or where files and jobs live.
---

# Review infrastructure

Your objective is to minimize the time a human waits on infrastructure, and the attention they spend wondering why it is slow.

A slow, silent or hanging run costs the human as much attention as bad code, because they cannot tell whether the agent or the cluster is stuck.

Every infrastructure decision is about two resources: (1) where data lives and (2) where work runs. The two chapters below cover one each.

Look up the cluster's paths, partitions and limits with the discovery commands below instead of assuming them.

Keep what you learn in your own memory rather than in the repository, and look again when it proves wrong.

## (1) Storage

### (1.1) Discovery

`findmnt -T <path>` shows the mount point and filesystem type of a path. Types such as nfs, lustre, gpfs or beegfs are network storage.

Types such as xfs or ext4 are node-local disk. Read `$SCRATCH`, `$WORK` and `$TMPDIR` before you search for scratch yourself.

Group storage is usually a directory named after your Unix group near the top of a network mount, such as `<mount>/<group>/<user>`.

Find it with `find <mount> -maxdepth 2 -name "$(id -gn)"` on each network mount, under a timeout, because large mounts list slowly.

`df -h <path>` shows free space, and site tools such as `quota -s` or `lfs quota` show your quota. Confirm a path is writable with `test -w`.

Backup and purge policies are rarely visible from commands. Read `/etc/motd` and the site documentation, and ask the human when neither says.

### (1.2) Tiers

A typical cluster has up to four storage tiers. Each kind of file has one home tier, and node-local disk holds only copies that can be rebuilt.

- Home is small, usually snapshotted network storage that every node sees. It holds code, dotfiles and build outputs of the worktree.
- Shared scratch is large network storage that is purged periodically and not backed up. It holds caches, datasets, weights and logs.
- Project storage is network storage that is backed up. It holds results and checkpoints worth keeping.
- Node-local disk, such as `/tmp`, is fast but per node, and some clusters give each job a private `/tmp` that is wiped when the job ends.

### (1.3) Placement

Measure where a slow run spends its time before you optimize it. Reading files from network storage is often the bottleneck.

Put read-heavy, immutable files on node-local disk, such as toolchains and virtual environments. Reuse them when they survive between jobs.

Loading the Lean toolchain from network storage took one to two minutes per process, while loading it from node-local disk took a second.

Pack such a toolchain into a compressed archive of its runtime files on shared scratch, keyed by toolchain version and archive format version.

Scratch is purged, so rebuild the archive when it is missing, and write it to a temporary file that you rename into place.

For Lean, locate the toolchain with `elan which lean` and pack `bin/lean`, `bin/lake`, shared libraries and every `.olean*` and `.ir*` file.

Pack the full Lean toolchain instead when Lake must compile native executables, because those need the compiler, headers and static libraries.

Unpack the archive on each node into a temporary directory, add a completion marker, and rename it into place with `mv -T`.

Skip the unpack when the marker already exists. If another job wins the rename, use your own copy.

Never delete a toolchain or cache that another job may still be using.

Keep `UV_CACHE_DIR` on shared scratch, so that packages download only once. `UV_PYTHON_INSTALL_DIR` can live there too.

Measure interpreter startup when `UV_PYTHON_INSTALL_DIR` is on scratch, because the environment runs that interpreter from network storage.

Point `UV_PROJECT_ENVIRONMENT` to a node-local directory keyed by the worktree path, so that parallel worktrees never share an environment.

Set `UV_LINK_MODE=copy`, because hard links cannot cross from scratch to node-local disk. Run `uv sync --locked` once, then `uv run --frozen`.

Most tools cache into home by default. Wrap every job command in one environment script that redirects their caches to scratch or `/tmp`.

### (1.4) Isolation

Node-local disk and scratch are shared with other users, so anyone could plant a binary in a directory you later run from.

Create cache directories with mode 700, and refuse to use one that you do not own or that is a symlink.

Give each job a private `TMPDIR` and remove it when the job exits.

Keep log directories private too, because job output and shell traces can expose file contents, arguments and secrets.

## (2) Compute

### (2.1) Discovery

`sinfo -o '%P %l %c %m %G %a'` lists each partition with its time limit, cores, memory, GPU types and state.

`scontrol show partition <name>` shows its maximum time, preemption mode and QoS.

`sacctmgr show assoc user=$USER format=account,partition,qos` shows which accounts and QoS you may use.

`sacctmgr show qos format=name,maxwall,maxtrespu,maxjobspu` shows per-user limits such as the number of running jobs.

`sbatch --test-only` estimates when a job would start, and `squeue --start` does the same for queued jobs.

The login node's real limits are in its cgroup, such as `memory.max` and `cpu.max` under `/sys/fs/cgroup/user.slice/user-$(id -u).slice`.

### (2.2) Where work runs

The login node has no walltime but very little CPU and memory. Run only the shell and the top-level interactive agent inside tmux there.

A login hostname often round-robins over unequal nodes. If the shell is slow, connect to a specific other login node.

Send everything else to a compute node through `srun` or `sbatch`, including builds, tests, installs, large downloads and dispatched subagents such as `agy`, `claude` or `codex`.

Interactive `salloc` shells end at their walltime, so use them only for short debugging and never for a long-lived agent.

Short debug partitions often start fastest, and preemptible partitions suit only work that can restart. Read `sinfo` instead of assuming either.

### (2.3) Allocation

Request the smallest job that does the work, because small jobs start sooner and waste less.

Request more than one core only for parallel work, size cores from `seff` on a finished job, and set `OMP_NUM_THREADS` to the cores you have.

Size memory requests from the peak resident size that `sacct` reports for a finished job, plus some headroom.

Exit code 137 or 143 means a signal killed the process, through memory exhaustion, the walltime or a cancellation. Read the job state in `sacct` first.

### (2.4) Time limits and failures

Cap every pre-commit and test run at five minutes, or ten when that is unavoidable. Print "took too long" only when that cap fires.

The first run after a toolchain change or a scratch purge rebuilds archives and caches, which may not fit the cap.

Warm such a node up once in a separate, longer job, and print that warm-up command together with the "took too long" message.

When you wait on the cluster, tell the human that the cluster is the cause and how long it has waited.

Cap every allocation queue wait at three minutes with `srun --immediate=180`, so a busy or saturated cluster fails fast instead of hanging or spilling onto the login node.

Use `srun --immediate=180` for foreground work and dispatched subagents, reserving `sbatch` for detached services unless you cancel jobs still `PENDING` after three minutes.

Make `srun` report its own failures as exit 75 with `SLURM_EXIT_IMMEDIATE=75` and `SLURM_EXIT_ERROR=75`, and exit 75 on setup failures too.

Wrap the command as `sh -c '"$@" || exit 2'`, so that a failure of the command itself can never be mistaken for a scheduler failure.

Never fall back to running on a Slurm login node when `srun` or setup fails or times out with exit 75. Fail loudly and report that the allocation timed out or failed.

Run locally only when the command is already inside a job, when `srun` is missing, or when the user explicitly sets `LOCAL=1`.

Let one Ctrl-C stop the run on every path, for example with `srun --quit-on-interrupt`.

### (2.5) Pre-commit pipeline

`make precommit` runs linters first and tests second, and `make test` runs only the tests.

Each Makefile target is a one-line call to a small script, so that `make -n` stays a real dry run.

Run the whole pipeline inside one small job, so that sync, lint, build and tests share a single time limit.

Build Lean libraries once with `lake build` before `lake test`, and let `lean --run` entry points import the built modules instead of elaborating them.

Split large test files so the runner can run them in parallel, and set its worker count to the cores of the job.

Install the hook as pre-push rather than pre-commit, so commits stay instant while every push runs `make precommit`.

Write the hook into the git common directory, so all worktrees share it, and unset `GIT_DIR` in it, so tests that call git use their own repository.

Never overwrite an existing hook or a configured `core.hooksPath`.

Report the measured runtime in the pull request, including the slower first run after a toolchain change.

### (2.6) Long-running services

Bind servers on compute nodes to `127.0.0.1` and reach them through an SSH tunnel while you hold the job.

A tunnel opened on the login node serves only processes on the login node, not commands inside other jobs.

A server that must outlive the walltime submits with a fixed job name, `--dependency=singleton` and `--signal=B:TERM@120`.

That batch script runs the server in the background and waits on it, so that its TERM trap fires in time to resubmit the job.
