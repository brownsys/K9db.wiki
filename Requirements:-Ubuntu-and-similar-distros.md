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
below).

## Experiment requirements

The following are not required to build or run K9DB. But they may be required
to run some of our experiments from the paper including the baselines.
1. rustc and cargo (e.g. via [rustup](https://rustup.rs), we use
   `nightly-2023-12-06`), used by the experiment load harnesses.
2. MariaDB server with MyRocks (`mariadb-server-10.5` `mariadb-plugin-rocksdb`,
   matching what `Dockerfile.dev` installs).
3. MariaDB C++ connector (`libmariadb3` `libmariadb-dev`).
4. flex, bison, libevent-dev.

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

## Re-vendoring rust dependencies

You only need this if you change rust dependencies (any of the `Cargo.toml`
files of the proxy or the experiments).

_cargo-raze_ is deprecated and no longer maintained, and one of its
dependencies got yanked. You'll need to install my fork which has the
dependency issue fixed (https://github.com/KinanBab/cargo-raze). You will need
rust (see above) and `pkg-config`. Clone the repo, then go to the impl/
directory, and run `cargo install --locked --path .`.

Then, regenerate the vendored BUILD files and commit the changes:
```bash
cd <K9DB_DIR> && ./vendor-rust.sh
```
