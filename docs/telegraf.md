# Telegraf

From <https://github.com/influxdata/telegraf>:

> Telegraf is an agent for collecting, processing, aggregating, and writing metrics, logs, and other arbitrary data.

Telegraf runs on every node in the grid. It collects health metrics from the node and writes them to [PostgreSQL](postgresql.md) on the manager. The [Grid](grid.md) page reads these metrics for its node status, its **Metrics** tab and its alarms.

For how the metrics are stored and how long they are kept, see [PostgreSQL](postgresql.md#telegraf-metrics).

## Configuration

You can configure Telegraf by going to [Administration](administration.md) --> Configuration --> telegraf.

![Image](images/config-item-telegraf.png)

Telegraf collects only the metrics that Security Onion uses.

### Container Metrics

As of Security Onion 3.4.0, container metrics are collected on the host and then read by Telegraf, rather than being collected by Telegraf's built-in Docker input. This allows the Telegraf container to run without access to the Docker socket.

By default, only the container metrics that Security Onion uses are collected. The remaining metrics that the Docker input previously provided are still available, but are disabled by default.

If you have custom queries that need any of those additional metrics, you can enable them individually. Go to [Administration](administration.md) --> Configuration. At the top of the page, click the `Options` menu and then enable the `Show advanced settings` option. Then navigate to telegraf --> container_stats and enable the metrics you need. They are grouped by the measurement they belong to, such as `cpu`, `mem`, `net`, `blkio`, `status` and `health`.

## More Information

!!! NOTE
    
    For more information about Telegraf, please see <https://github.com/influxdata/telegraf>.
