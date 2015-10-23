# procedure:
1. grafana-dev/conf/custom.ini: alerting enabled false # stresses grafana cpu too much, also sometimes the system can't keep up and it's hard to include that data in the results.
1. ./setup_dev.sh
1. start up stack
4. run [graphite-watcher](https://github.com/raintank/raintank-metric/tree/tank/graphite-watcher) when stack is up, or at least when ES is up. it'll start sending useful metrics. it should not show errors! in the sys dashboard the number of metrics should soon become, and stay 30 * num_orgs * 4 = 12000
2. [env-load](https://github.com/raintank/env-load): `env-load load` # defaults to 100 orgs. each org has 4 endpoints with 3 checks enabled
3. once the sys dashboard shows that all 12k metrics are in the system. run [raintank-tsdb-benchmark](https://github.com/raintank/raintank-tsdb-benchmark)
6. take snapshot of the dashboard. TODO create dashboard. make sure graphite-watcher did not show any errors. also check graphite-api, cassandra logs for errors
7. also check that no alerting ticks or jobs were skipped, and your host hard drive didn't run full, that tends to cause slowdowns

# watch out for: high cpu due to wireless drivers

if i'm on wifi, even though everything should go through loopbacks, a lot of cpu time is spent in iwlwifi kernel process, and in grafana/nsq_* processes that do a lot of network io (for redis, statsd, etc). (can easily be confirmed with profiling). the solution is just disable wifi on the host