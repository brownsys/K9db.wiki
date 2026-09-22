If using the docker container, open a terminal inside it and navigate to
`/home/k9db`. Otherwise, naviagte to `<k9DB_DIR>` on your system.

You can build K9db using bazel.
```bash
# This may take anywhere from 5-50 minutes, depending on your system.
bazel build :k9db # --config=opt for optimized mode
```

To run all tests, run `bazel test ...`. If you are using the dev docker
container, run this inside the container (the repo is bind-mounted at
`/home/k9db`), which is also how our CI runs the tests:
```bash
docker exec -it k9db-dev /bin/bash
$ cd /home/k9db
$ bazel build ...
$ bazel test ...
$ bazel test ... --encryption=off  # the tests also run without encryption
```

K9db's main entry point is its mysql proxy, which acts as a MySQL server.
You can run this using:
```bash
bazel run :k9db # --config=opt for optimized mode
```

You can pass multiple command line flags to K9db to configure it.
```bash
bazel run :k9db -- --db_path=[/tmp] \
                   --db_name=[k9db] \
                   --hostname=[127.0.0.1:10001] \
                   --logtostderr=([0]|1)
```

You can stop K9db at any time by using `ctrl+c`. K9db will always try to
shutdown cleanly and wait for any open clients to disconnect before shutting
down. You can start K9db again using the above command at any point, and it
will reload the database state as it was prior to shutdown. To destroy the
database, you will need to remove it from the filesystem after shutting K9db
down.
```bash
ctrl+c               # shutdown K9db.
rm -rf /tmp/k9db_*   # clear all databases in default location
bazel run :k9db      # fresh start with an empty database.
```

By default, bazel build and runs in debug mode which is suitable for
getting started with K9db. For optimal performance while reproducing our
experiments, you will need to run using optimized mode.

```bash
bazel run :k9db --config=opt
```

# Re-vendoring rust dependencies

You only need this if you change rust dependencies (any of the `Cargo.toml`
files of the proxy or the experiments). The bazel BUILD files for the rust
(cargo) dependencies are generated with cargo-raze and vendored (checked in)
under `**/cargo/`, so building K9db does not require cargo-raze.

If you are using the dev docker container, cargo-raze is already installed and
you can skip straight to running the script below inside the container.

On a bare metal setup, you need to install cargo-raze first. _cargo-raze_ is
deprecated and no longer maintained, and one of its dependencies got yanked.
You'll need to install my fork which has the dependency issue fixed
(https://github.com/KinanBab/cargo-raze). You will need rust (see
[Requirements: Ubuntu and similar distros](https://github.com/brownsys/K9db/wiki/Requirements%3A-Ubuntu-and-similar-distros))
and `pkg-config`. Clone the repo, then go to the impl/ directory, and run
`cargo install --locked --path .`.

Then, regenerate the vendored BUILD files and commit the changes:
```bash
cd <K9DB_DIR> && ./vendor-rust.sh
```

Note: when the repo is bind-mounted into the docker container, the regenerated
files will be owned by root on your host; you may need to `chown` them before
committing.
