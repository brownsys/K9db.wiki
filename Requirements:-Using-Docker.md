You will need to install Docker on your machine. The repository provides the
following Docker images:
1. A **release** image (`Dockerfile.release`): a small self-contained image
   with a pre-built K9db server. Use this to try out or run K9db. The image
   is multi-arch: it builds natively on both x86_64 and arm64 (e.g. Apple
   Silicon Macs) hosts.
2. A **dev** image (`Dockerfile.dev`): a development environment for building
   K9db from source, running tests, and running the experiments. This image
   is x86_64-only.
3. An **arm64 dev** image (`Dockerfile.dev.arm64`): a lightweight development
   environment for arm64 machines (e.g. Apple Silicon Macs) for building K9db
   from source, running tests, and re-vendoring the rust dependencies. It
   does not include the experiments pipeline (mariadb baselines, memcached,
   and plotting).

# Release image: running K9db

The release image builds K9db from source in an intermediate stage and only
ships the compiled server and its runtime dependencies.
```bash
cd <K9DB_DIR>  # navigate to repo root directory
docker build -f Dockerfile.release -t k9db .
docker run -d --name k9db -p 10001:10001 -v k9db-data:/var/lib/k9db k9db
```

K9db then accepts MySQL-compatible connections on port 10001:
```bash
mysql --host=127.0.0.1 --port=10001
```

The database is stored in the `k9db-data` docker volume, so it persists across
containers (e.g. when upgrading the image). Arguments passed after the image
name replace the default flags (`--hostname=0.0.0.0:10001
--db_path=/var/lib/k9db/`).

Note: building the image compiles K9db and its dependencies, which may take
a while (30+ minutes) and requires several GBs of memory. If the build fails
with out-of-memory errors and you are on Docker Desktop, increase the memory
limit in its settings (Settings > Resources).

# Dev image: building K9db and running tests and experiments

The dev image contains all build and experiment dependencies (bazel, gcc,
rust, mariadb, etc.). It does not contain the repo itself: the repo is
bind-mounted into the container, so changes you make to the repo on your host
are visible inside the container and vice-versa.
```bash
cd <K9DB_DIR>  # navigate to repo root directory
docker build -f Dockerfile.dev -t k9db/dev .
docker run --mount type=bind,source=$(pwd),target=/home/k9db --name k9db-dev -d -p 3306:3306 -p 10001:10001 -t k9db/dev
```

No configuration is needed on startup: the bazel BUILD files for rust
dependencies are vendored in the repo (see `vendor-rust.sh` for re-vendoring
them after changing rust dependencies), and mariadb (used by the experiment
baselines) is configured when the image is built.

You can open a terminal inside the container:
```bash
docker exec -it k9db-dev /bin/bash
$ # now you are inside the container
$ cd /home/k9db
$ ls  # you should see the contents of this repo
$ bazel build :k9db  # build K9db (see Building, Testing, and Running)
$ exit  # exit the container when you are done.
```

You can stop the container and restart it as you wish using:
```bash
docker stop k9db-dev
docker start k9db-dev
```

# Arm64 dev image: developing on Apple Silicon Macs

On arm64 machines, use `Dockerfile.dev.arm64` instead of `Dockerfile.dev`.
The repo is bind-mounted the same way, but the image starts a plain shell
(there is no mariadb server inside, so no port 3306):
```bash
cd <K9DB_DIR>  # navigate to repo root directory
docker build --platform linux/arm64 -f Dockerfile.dev.arm64 -t k9db/dev-arm64 .
docker run --platform linux/arm64 --mount type=bind,source=$(pwd),target=/home/k9db --name k9db-dev -d -it -p 10001:10001 k9db/dev-arm64
docker exec -it k9db-dev /bin/bash
$ # now you are inside the container
$ cd /home/k9db
$ bazel build :k9db  # build K9db (see Building, Testing, and Running)
```

The explicit `--platform linux/arm64` guards against configurations that
default to x86_64 emulation (e.g. a `DOCKER_DEFAULT_PLATFORM=linux/amd64`
environment variable): K9db does not build under emulation, so the container
must run natively.
