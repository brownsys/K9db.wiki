You will need to install Docker on your machine. The repository provides two
Docker images:
1. A **release** image (`Dockerfile.release`): a small self-contained image
   with a pre-built K9db server. Use this to try out or run K9db.
2. A **dev** image (`Dockerfile.dev`): a development environment for building
   K9db from source, running tests, and running the experiments.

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
