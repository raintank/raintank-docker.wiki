# procedure:
1. update grafana config to have alerting jobqueue_size like 1000 and executors 20, so alerting will keep up. ./setup_dev.sh
1. start up stack, wait for grafana to compile
2. [env-load](https://github.com/raintank/env-load): `env-load -orgs 100 load` # or more/less. each org has 4 endpoints with 3 checks enabled (use updated env-load so it doesn't do alert notifications see https://github.com/raintank/raintank-docker/issues/41)
3. [./measure.sh](https://github.com/raintank/raintank-docker/blob/06ddd553909bf90900c4754aa7970098224b3e54/measure.sh) so we get start getting perf stats straight away
4. run [graphite-watcher](https://github.com/raintank/raintank-metric/tree/tank/graphite-watcher):
 * verify that number of metrics matches 30 * num_orgs * 4 = 12000 # or slightly more, not sure why
 * it should not show any errors.  and it'll start sending lag metrics
5. vegeta benchmarks min+max diversity, for last 5min, for last 1 hour, last day, hour in the past. TODO get vegeta data in graphs
6. take snapshot of the dashboard. TODO create dashboard. make sure graphite-watcher did not show any errors. also check graphite-api, cassandra logs for errors
7. also check that no alerting ticks or jobs were skipped, and your host hard drive didn't run full, that tends to cause slowdowns

# watch out for: high cpu due to wireless drivers

if i'm on wifi, even though everything should go through loopbacks, a lot of cpu time is spent in iwlwifi kernel process, and in grafana/nsq_* processes that do a lot of network io (for redis, statsd, etc). (can easily be confirmed with profiling). the solution is just disable wifi on the host