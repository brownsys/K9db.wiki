The following is a step-by-step process for replicating our experimental results from our OSDI paper.

# Setup

We ran our experiments on google cloud, and we recommend using it when replicating our results. We provide scripts for setting up and running the different experiments tailored to google cloud.

We used `n1-standard-16` instances to run our experiments. We configure our instances to have an attached local NVME SSD, which we use to store the database for both K9db and all the baselines. Our lobsters experiments, e.g. figures 8 and 9, require to instances to run: one for the database server and one for the load generator. The remaining experiments only require a single machine that is used both for the database and load generation. When creating the server and load generator instances, make sure they are located in the same zone for optimal network setup.

It is possible to run our experiments on a different setup, either using a different type of google cloud instance, or using a local machine or a different cloud provider. However, you must take these factors into consideration when setting up and interpreting the results of the experiments:
1. K9db and MariaDB are both highly sensitive to disk speed. If your setup does not use an NVME SSD, the absolute numbers in the experiments results will be slower than our results. Baselines and components that do in-memory caching will not be affected by this, so the gap between, say the MariaDB and MariaDB+Memcached baselines will be larger. The effects of a slower disk on K9db will be a mixed bag, as K9db uses in memory caching to accelerate expensive queries, but not simple ones nor writes.

2. Similarly, the exact proportions shown in figure 12 also depend on the setup. In particular, a slower disk may amplify the speedup introduced by the different measured K9db optimizations, e.g. the in-memory cache will be more effective relatively when it is caching a slower disk.

3. Our lobsters experiment uses an open-loop multi threaded harness. An important configuration parameter is the request load, which controls how many parallel requests are issued by this harness per second (as a multiplier of Lobsters' actual load). When running on slower machines, slower disks, or slower network, our configuration may be too aggressive and exceed the available resources (for both K9db and the baseline). In which case, you should experiment a bit to find the optimal request load. Specifically, you must select the smallest load that maximize the machine's resource utilization *for the MariaDB baseline* and then use the same parameter for K9db. One way to check for this is to look at the output log of the harness, and compare the target and generated operations per second, and select the largest request load such that these two rates remain close. For example, when running the harness using our provided parameters and setup against the MariaDB baseline, the logs show the following:
```
# target ops/s: 766.67
# generated ops/s: 766.71
# dropped requests: 0
```


Overall, the general trends shown in our results should remain when run on different setups with reasonable configurations, but the exact numbers and proportions may differ. Please exercise your judgment while interpreting these differences on different setups.

# Preparing the Machines

If using google cloud, you can use our provided google cloud setup script to install the various required dependencies, build K9db, and configure the baselines.
1. SSH into the google cloud instance(s).
2. Clone the repo into some directory `<K9DB_DIR>`.
3. Execute the setup script: `cd <K9DB_DIR> && ./experiments/scripts/setup.sh`.

Note: whenever you stop/start or restart your google cloud instance, you should re-run the SSD configuration script to ensure SSD is mounted properly: `cd <K9DB_DIR> && ./experiments/scripts/setup/ssd.sh`. You should also re-build K9db to ensure bazel has all the needed binaries cached and ready, so that experiments scripts are not delayed: `cd <K9DB_DIR> && ./experiments/scripts/setup/build.sh`.

If you are using a different setup. You can follow the instructions for installing the requirements and building K9db from the wiki. In addition, you will need to ensure that the various baselines are configured properly. Check out our google cloud script to find these configurations and then adapt them to your setup. In particular, keep an eye for the following configurations (in `experiments/scripts/setup/mariadb.sh`):
1. MariaDB is installed correctly with the the MyRocks plugin.
2. MariaDB has a user `k9db` with password `password` and permissions to create and modify databases.
3. MariaDB is configured to store the database on the SSD (if using any).
4. MariaDB is configured to listen on a proper external network interface, with its port properly exposed (when running the lobsters harness on a different machine).

# Running Experiments

We provide end-to-end scripts and instructions for running each experiment below. The scripts are tailored for the google cloud instances we used. You may need to modify them if running on a different setup. This is discussed in greater detail in each experiment. You should only run *one experiment at a time* on any given machine/instance.

Our scripts should work for alternative setups on Ubuntu, provided you adjust setup-dependent parameters appropriately. You may also need to change some of the IPs and paths in the scripts (specifically, the K9db database path).

You can find detailed instructions on how to use these scripts to run the different experiments below:
* [Lobsters End-to-End experiments](./Lobsters) (figures 8 and 9).
* [Lobsters voting scenario with Memcached](./Votes) (figure 10).
* [ownCloud comparison](./ownCloud) (figure 11).
* [K9db's design drill down](./(./K9db-Drill-Down) (figure 12).