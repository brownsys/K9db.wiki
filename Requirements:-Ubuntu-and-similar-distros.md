If you do not wish to use the docker containers. You can install our
requirements yourself using your favorite package manager. We build K9db on
ubuntu 24.04 (our docker images are based on it), but similar systems should
also work.

Core requirements:
1. GCC-11 (e.g. `apt-get install gcc-11 g++-11`).
2. Clang (e.g. `apt-get install clang`). On arm64 machines, libsodium's
   hardware-accelerated encryption only builds with clang; on x86_64 it is
   not used.
3. openjdk-11 (e.g. `apt-get install openjdk-11-jdk`).
4. bazel-4.0.0 [https://docs.bazel.build/versions/4.0.0/install.html](https://docs.bazel.build/versions/4.0.0/install.html)
   (on arm64, no installer script is published: download the standalone
   `bazel-4.0.0-linux-arm64` binary from the bazel releases page instead).
5. git, python3, python3-dev, and the following development libraries:
   libssl-dev, zlib1g-dev, libbz2-dev, liblzma-dev, libffi-dev, libclang-dev,
   libevent-dev, libsnappy-dev.
6. A MySQL command line client to connect and interact with k9db after running
   it. We recommend using `mariadb-client`.

After installing these requirements, ensure that they are the default binaries
on your system.

Note: you do *not* need rust or cargo to build K9db itself: bazel
automatically downloads the rust toolchain it needs, and the bazel BUILD files
for the rust (cargo) dependencies are generated with cargo-raze and vendored
(checked in) under `**/cargo/`. You do need rust to run some of the experiment
harnesses, and to re-vendor the rust dependencies if you change them (see
[Building, Testing, and Running](https://github.com/brownsys/K9db/wiki/Building,-Testing,-and-Running)).

## Experiment requirements

The following are not required to build or run K9DB. But they may be required
to run some of our experiments from the paper including the baselines.
1. rustc and cargo (e.g. via [rustup](https://rustup.rs), we use
   `nightly-2023-12-06`), used by the experiment load harnesses.
2. MariaDB server with MyRocks (`mariadb-server-10.5` `mariadb-plugin-rocksdb`,
   matching what `Dockerfile.dev` installs).
3. memcached (`memcached`), used as a baseline by the votes and ownCloud
   experiments, and netcat (`netcat-openbsd`), which the experiment scripts use
   to read memcached's statistics.
4. flex, bison, libevent-dev.
5. For plotting the results: `python3-pip` and `python3-venv` (our plotting
   scripts run inside a python virtual environment that you create yourself,
   see [Experiments](https://github.com/brownsys/K9db/wiki/Experiments)), and a
   LaTeX installation for rendering the figures: `texlive-latex-base`,
   `texlive-latex-extra`, `texlive-fonts-recommended`, `texlive-fonts-extra`,
   `dvipng`, `cm-super`.

After installing MariaDB server, you will need to configure it once to load
the MyRocks extension (this matches what `experiments/scripts/setup/mariadb.sh`
does). You can do so using:
```bash
mariadb -u root
> # Now connected to mariadb server.
> CREATE USER 'k9db'@'%' IDENTIFIED BY 'password';
> GRANT ALL PRIVILEGES ON *.* TO 'k9db'@'%' IDENTIFIED BY 'password';
> FLUSH PRIVILEGES;
> INSTALL SONAME 'ha_rocksdb';
```
