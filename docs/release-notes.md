# Release Notes

### Known Issues

If you are upgrading to Security Onion 4.0 and have a custom Onion AI skill named `Alarms` or `ManageAlarms`, it will be deleted during the upgrade; consider renaming it prior to upgrading.

If you are upgrading to Security Onion 4.0 and your grid still has InfluxDB data, then `soup` asks before it removes InfluxDB. Security Onion 4.0 stores grid metrics only in [PostgreSQL](postgresql.md), and the InfluxDB data, dashboards and checks are deleted during the upgrade, not copied. When running `soup -y` unattended, also pass `-i`. If you decline, `soup` cancels the upgrade, and `so-elasticsearch-indices-growth` and `so-elasticsearch-retention-estimate` stop working until the grid is upgraded. Grids that sent [Telegraf](telegraf.md#container-metrics) metrics to both stores stop collecting the extra metrics that only InfluxDB used, because Security Onion 4.0 collects only the metrics Security Onion uses. See [soup](soup.md#removing-influxdb).

If you are upgrading to Security Onion 4.0 and relied on InfluxDB's checks for nodes that stop reporting, high Redis memory, or Logstash EPS, then be aware that these three checks are removed and have no replacement.

If you are upgrading to Security Onion 4.0 and your grid relied on InfluxDB's built-in alarm checks, then those checks are gone; add alarms on the [Grid](grid.md) page. To add the recommended alarms, see [Adding Recommended Alarms](grid.md#adding-recommended-alarms).

If you are upgrading to Security Onion 4.0 and have `influxdb_size` alarms, then delete them. They are never evaluated again and keep their last state.

If you are upgrading to Security Onion 4.0 and haven't changed the metrics retention, then its default (`postgres.telegraf.retention_days`) rises from 14 to 30 days. On nodes with little disk space, consider setting it lower.

If you are upgrading to Security Onion 3.5 and have grid alarms on Restart Required, GMD, LKS or FPS (`os_needs_restart`, `gmd_enabled`, `lks_enabled`, `fps_enabled`) whose threshold is `1` or `0`, then review those alarms before upgrading. They now evaluate correctly, so they may trigger or clear, and send notifications, right after the upgrade.

If you are upgrading to Security Onion 3.5 and have a Monitor Packet Drops alarm, then remove that alarm and add it again with a threshold in packets per second. Its unit changed from Mbps to packets per second, and existing thresholds are not converted.

If you are upgrading to Security Onion 3.5 and have custom Onion AI agents or skills then the following may apply to your grid:

- For custom agents that update custom reports, grant it the new `ManageReports` skill in the Agent Studio. The `update_custom_report` tool moved there from the `Reports` skill.
- The `Tuning` skill is now `ManageDetections`.
- Any custom skills named `ManageDetections`, `ManageReports`, `Schedules`, or `ManageSchedules` will be deleted during the upgrade; consider renaming prior to upgrading.

If Onion AI shows that it needs attention after the upgrade, see [Agent Studio](agent-studio.md#when-onion-ai-needs-attention).

### Release History

3.5.0 [20261208] Changes
----------------------

- FEATURE: Add SO-CRATES as an optional installation for Security Onion Desktop <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16375">#16375</a>
- FEATURE: Provide method to add recommended metric alarms
- FEATURE: Manual Start/Stop/Retry Automations
- FEATURE: Add additional metrics graphs on the Grid metrics tab
- FEATURE: Onion AI Notifications Tools
- FEATURE: Onion AI Schedule Tools
- FEATURE: Post-quantum key exchange for nginx
- FEATURE: Quick save queries to the query lists
- FIX: 508 AA Item 4.1.3 Status Messages
- FIX: Add save and cancel buttons inside Configuration list entries
- FIX: Alarm thresholds of 1/0 never match boolean metrics
- FIX: Auto-applied pushes fail after a salt-master restart or on a newly added node
- FIX: Auto-applied SOC setting changes fail when state runs overlap
- FIX: Auto-applied SOC setting changes fail when state runs overlap <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16272">#16272</a>
- FIX: Detection alerts stored without parsed event_data due to field type conflicts
- FIX: Elasticsearch global_overrides settings dropped when so-elasticsearch-ilm-policy-load renders during highstate
- FIX: Fine-grained Permission Checks on assistant UI views
- FIX: Grid table monitor-drops cell
- FIX: Inconsistent Field Mappings in SOC Logs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16380">#16380</a>
- FIX: License Checks on Incoming Requests
- FIX: Move Elastic Agent upgrade artifacts to dedicated Nginx root
- FIX: Localize additional UI strings
- FIX: Refactor assistant sessions logic for improved reusability
- FIX: Onion AI runs tool and skill permission updates
- FIX: pg_partman maintenance cron never connects, so Postgres metrics are never cleaned up
- FIX: Postgres metrics double counting and graph errors
- FIX: Postgres metrics module license feature checks
- FIX: Improve UpdateNodeMetrics validation
- FIX: Remove otel only integrations
- FIX: Remove trailing details from ERROR_ responses
- FIX: Remove unused localrules firewall portgroup and nginx listener (default manager access only)
- FIX: Skip leftover ISO docker images when SOVERSION does not match
- FIX: SOC Configuration Allows Invalid Logstash Heap Values and Prevents Correction
- FIX: so-elastic-agent-monitor processes 0 agents because it reads .list but the Fleet API returns .items
- FIX: so-elasticsearch-ilm-policy-load script configuration validation
- FIX: so-elasticsearch-ilm-policy-load script should wait for Elasticsearch
- FIX: Split out skills having configuration write permissions into separate write skills
- FIX: Support Localized Keys for Server-Generated Buttons and Other UI Elements
- FIX: Update Go Dependencies <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16388">#16388</a>
- FIX: Update SOC Dependencies
- FIX: WCAG 2.2 AA SC 2.5.8 - "Target Size"
- UPGRADE: Base images to Alpine 3.24.4
- UPGRADE: Base images to Go 1.27.4
- UPGRADE: Base images to UBI9.9
- UPGRADE: CyberChef to 11.6.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16421">#16421</a>
- UPGRADE: Elastic 9.4.10
- UPGRADE: InfluxDB to 2.10.1
- UPGRADE: Kafka to 4.4.0
- UPGRADE: NetworkMiner to 3.2 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16304">#16304</a>
- UPGRADE: Nginx to 1.31.10
- UPGRADE: OpenCanary to 0.9.10
- UPGRADE: Postgres to 17.12
- UPGRADE: Redis to 7.4.12
- UPGRADE: Registry to 3.1.2
- UPGRADE: Telegraf to 1.40.3
- UPGRADE: Zeek to 8.0.12

3.4.0 [20261102] Changes
------------------------

- FEATURE: Additional notification destination channels
- FEATURE: Agentic Automation Phase 1
- FEATURE: Agent Monitor Admin Page
- FEATURE: Agent Studio Automations Tab
- FEATURE: Alerts AI Investigation Tab
- FEATURE: Grid metric alarms
- FEATURE: Reduce so-elastic-agent docker image size
- FEATURE: Reduce so-elastic-fleet-package-registry docker image size <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16268">#16268</a>
- FEATURE: Support Sigma Correlation rules <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16218">#16218</a>
- FIX: 508 AA Item 1.3.5 Identify Input Purpose
- FIX: 508 AA Item 2.4.7 Focus Visible
- FIX: Backport Salt 3006.29 eMudhra/emSign CA fix into the 3006.19 onedir <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16349">#16349</a>
- FIX: Closed backing indices cause SOC alert acknowledgement to fail <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16283">#16283</a>
- FIX: Configurable Timeouts for Partial Detection Syncs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16359">#16359</a>
- FIX: Custom Docker bind mounts ignored for so-kafka and so-soc <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16355">#16355</a>
- FIX: Detections UI rejecting valid YARA rules
- FIX: eMudhra/emSign Certificate Trust Removal <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16360">#16360</a>
- FIX: File-based settings are now ineligible for duplication <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16220">#16220</a>
- FIX: Fleet scripts fail when endpoints-initial is missing, moved to another space, or has multiple enrollment tokens <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16254">#16254</a>
- FIX: Joining minion can execute code as root on the manager via install.txt
- FIX: /login shows white 401 error page instead of login form <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16226">#16226</a>
- FIX: Merge default and pillar values for soc.config.server.client.alerts.queries <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16327">#16327</a>
- FIX: Merge default and pillar values for soc.config.server.client.assistant.availableModels <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16321">#16321</a>
- FIX: Move assistant event fields to defaults pillar
- FIX: Naming of automatically created index templates for Elastic integrations
- FIX: Only allow one detection sync to run at a time per engine <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16290">#16290</a>
- FIX: Reclassify IDH nodes for licensing and grid health status
- FIX: root-executed scripts in /usr/sbin are owned by the unprivileged service account
- FIX: Service accounts use unnecessary /bin/bash login shells <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16256">#16256</a>
- FIX: SOC download self signed certificate
- FIX: SOC quick link to DLM data_retention setting <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16271">#16271</a>
- FIX: so-sensor-clean spins indefinitely and runs concurrent instances <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16241">#16241</a>
- FIX: so-telegraf mounts the Docker socket and joins the docker group on every node
- FIX: Suricata fileinfo events silently dropped <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16248">#16248</a>
- FIX: Zeek container stops are not graceful, leaving unarchived logs in /nsm/zeek/spool/tmp/post-terminate-* <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16224">#16224</a>
- Update Go Toolchain to 1.27.3 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16353">#16353</a>
- UPGRADE: Analyzer dependencies, including certifi <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16346">#16346</a>
- UPGRADE: Axios to 1.20.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16292">#16292</a>
- UPGRADE: containerd 2.3.6 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16285">#16285</a>
- UPGRADE: CyberChef to 11.5.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16244">#16244</a>
- UPGRADE: Docker 29.8.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16284">#16284</a>
- UPGRADE: dompurify to 3.4.17 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16295">#16295</a>
- UPGRADE: ElastAlert2 to 2.32.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16352">#16352</a>
- UPGRADE: Elastic 9.4.8 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16305">#16305</a>
- UPGRADE: js-yaml to 5.4.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16293">#16293</a>
- UPGRADE: moment to 2.31.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16294">#16294</a>
- UPGRADE: nginx to 1.31.8 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16223">#16223</a>
- UPGRADE: SOC Go dependencies <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16219">#16219</a>
- UPGRADE: SOC OpenAI Go dependency to latest
- UPGRADE: Suricata to 8.0.8 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16245">#16245</a>
- UPGRADE: Telegraf to 1.40.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16222">#16222</a>
- UPGRADE: Zeek to 8.0.11 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16348">#16348</a>


3.3.0 Hotfix [20260911] Changes
-------------------------------

- FIX: Disable memory by default <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16232">#16232</a>

3.3.0 [20260908] Changes
------------------------

- FEATURE: 508 AA - Contrast
- FEATURE: Add subgrid roles for MoM grids
- FEATURE: Advanced Agent Studio
- FEATURE: Agentic memory
- FEATURE: Allow for tuning logstash log.level and log.format <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16183">#16183</a>
- FEATURE: Allow for tuning multiple Logstash pipelines in SOC <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15090">#15090</a>
- FEATURE: ES Troubleshoot from Grid Screen <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15432">#15432</a>
- FEATURE: Improve keyboard trap handling for 508 compliance
- FEATURE: Initial notification framework
- FEATURE: Onion AI Reports Tools
- FEATURE: Reduce reboot frequency by removing non-UEK kernels <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16208">#16208</a>
- FEATURE: Support drag/drop for config list ordering, such as custom queries
- FIX: Avoid highlighting multiple menu entries <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16129">#16129</a>
- FIX: Correct API /.well-known/* paths to properly resolve <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16198">#16198</a>
- FIX: Hypervisor not running first highstate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/14947">#14947</a>
- FIX: Improve HTTP authorization and security
- FIX: Improve PCAP parsing and viewing
- FIX: Improve upload size enforcement logic <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16197">#16197</a>
- FIX: In Cases -> Events tab the Hunt icons link to ?q=[object+Object] instead of valid hunt query <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16177">#16177</a>
- FIX: In Hunt interface the Basic Metrics section minimized state does not persist across page refreshes <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16154">#16154</a>
- FIX: Local state files not triggering auto state apply <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16136">#16136</a>
- FIX: Logrotate for hypervisor
- FIX: Onion AI Reports Font Key Parsing Error
- FIX: Remove usage of scripted fields
- FIX: Re-running so-setup on airgap installs fails
- FIX: so-boot-highstate.service is never enabled on non-manager nodes <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16166">#16166</a>
- FIX: SOC Alerts interface in 3.x field and values not selectable, only values are selectable <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16155">#16155</a>
- FIX: Soup error due to template DBs collation mismatch <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16138">#16138</a>
- FIX: Soup force remote nodes to highstate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16137">#16137</a>
- FIX: Switch telegraf command vars to array <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16020">#16020</a>
- FIX: Zeek LogExpireInterval value available in SOC but requires zeekctl cron to be run manually <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16156">#16156</a>
- UPGRADE: CyberChef to 11.3.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16128">#16128</a>
- UPGRADE: Elasticsearch 9.4.5
- UPGRADE: PrismJS to 1.30 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16134">#16134</a>
- UPGRADE: Salt-bootstrap
- UPGRADE: SOC Go dependencies <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16186">#16186</a>
- UPGRADE: Strelka Go components to latest commit <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16141">#16141</a>
- UPGRADE: Telegraf to 1.39.3 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16196">#16196</a>
- UPGRADE: Zeek to 8.0.10 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16171">#16171</a>

3.2.0 [20260729] Changes
----------------------

- FEATURE: Initial implementation of agentic framework
- FEATURE: Autodetect salt apply state from SOC config audit history
- FEATURE: Config audit history w/ restore
- FEATURE: Datastream Lifecycle Management
- FEATURE: Guided Analysis Progressive Loading <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16091">#16091</a>
- FEATURE: Limit certain config settings to specific node types <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15972">#15972</a>
- FEATURE: Map Antivirus Sigma rules to Elastic Defend <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/14468">#14468</a>
- FEATURE: Sigma Playbooks - Initial Set <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16090">#16090</a>
- FEATURE: Support ES|QL in Sigma detections
- FEATURE: Support Suricata Transactional rule dir <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15948">#15948</a>
- FEATURE: Updated default Hunt query <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16026">#16026</a>
- FIX: Allow manager to run two full highstates during soup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15986">#15986</a>
- FIX: Allow periods in NIC names <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16060">#16060</a>
- FIX: Disable Zeek icsnpp-modbus script <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16110">#16110</a>
- FIX: Do not allow login redirects to API URLs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16065">#16065</a>
- FIX: Elastic Defend incompatible with linux 7+ kernels
- FIX: Elastic Fleet server state persistence <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16051">#16051</a>
- FIX: Elasticfleet: server urls auto updating when opted out <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15960">#15960</a>
- FIX: Elasticsearch GC log rotate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16034">#16034</a>
- FIX: Elasticsearch: index template partial duplicate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15959">#15959</a>
- FIX: Ensure so-yaml.py updated during soup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16066">#16066</a>
- FIX: Import/Eval error in elasticsearch configuration script <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16025">#16025</a>
- FIX: Improve elastic agent install outcome to check that the installation is healthy
- FIX: Improve Elasticsearch scripts runtime <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15987">#15987</a>
- FIX: Improve Group Metrics Layout on Alert Page
- FIX: Improve Hunt Query Box UI on Smaller Screens
- FIX: Improve logging when Alerts fail to Ack <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15999">#15999</a>
- FIX: Missing esheap pillar value breaks highstate on Elasticsearch nodes <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16108">#16108</a>
- FIX: Nav Bar Hover Misalignment
- FIX: Refreshing browser while in hunt drops index filters <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15331">#15331</a>
- FIX: Rename Connect API to Security Onion API <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15921">#15921</a>
- Fix: Rework soup postupgrade_changes <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15946">#15946</a>
- FIX: Run Elastic Agent regenerate installers script
- FIX: Salt: server restart and highstate issues
- FIX: so-start | so-stop | so-restart utilities <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16014">#16014</a>
- FIX: Soup should run so-config-backup script <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15901">#15901</a>
- FIX: Soup verify an upgrade is available prior to running elasticsearch upgrade compatibility check
- FIX: Suricata rule reload should not report failure if a reload is already in progress <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16016">#16016</a>
- UPGRADE: alpine base images to 3.24.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15992">#15992</a>
- UPGRADE: Axios to 1.18.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15950">#15950</a>
- UPGRADE: CyberChef to 11.2.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15997">#15997</a>
- UPGRADE: Dompurify to 3.4.12 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15977">#15977</a>
- UPGRADE: Elasticsearch 9.3.7 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16063">#16063</a>
- UPGRADE: golang to 1.26.4 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15988">#15988</a>
- UPGRADE: InfluxDB to 2.9.1 (UI to 2.9.0) <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15993">#15993</a>
- UPGRADE: js-yaml to 4.3.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15976">#15976</a>
- UPGRADE: Kafka to 4.3.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16001">#16001</a>
- UPGRADE: Kratos and Hydra google/x/net Go deps <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16048">#16048</a>
- UPGRADE: Migration of more images to UBI 9.7 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16010">#16010</a>
- UPGRADE: nginx to 1.31.2 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15996">#15996</a>
- UPGRADE: node to 26.3.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15990">#15990</a>
- UPGRADE: OpenCanary to 0.9.8 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16003">#16003</a>
- UPGRADE: Oracle UEK8 Kernel
- UPGRADE: Postgres to 17.10 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15998">#15998</a>
- UPGRADE: pySigma & sigma-cli <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15616">#15616</a>
- UPGRADE: Redis to 7.4.9 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15994">#15994</a>
- UPGRADE: registry to 3.1.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15991">#15991</a>
- UPGRADE: SOC Go dependencies <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16032">#16032</a>
- UPGRADE: Suricata to 8.0.6 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16042">#16042</a>
- UPGRADE: Telegraf to 1.39.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15995">#15995</a>
- UPGRADE: Zeek to 8.0.9 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/16040">#16040</a>

3.1.0 Hotfix [20260528] Changes
-------------------------------

- FIX: Grids with multiple heavy nodes fail Elasticsearch upgrade verification for 3.1.0
- FIX: Grids using custom logstash pipeline(s) may have stale pillar entries <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15932">#15932</a>

3.1.0 [20260521] Changes
------------------------

- FEATURE: Add Postgres support for future features
- FEATURE: Add bonded NIC support for management interfaces <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15548">#15548</a>
- FEATURE: Add ingest latency metric
- FEATURE: Allow the setup of bond1 for management for ISO installs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15865">#15865</a>
- FEATURE: Elastic Fleet continuously validate output policy
- FEATURE: RAID monitoring for hypervisor VMs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15809">#15809</a>
- FEATURE: Restore Suricata Overrides from backup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15881">#15881</a>
- FEATURE: Sigma mappings - M365 & Fortigate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15882">#15882</a>
- FEATURE: Simplified Onion AI setup for regions outside US <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15773">#15773</a>
- FEATURE: Support Azure OpenAI endpoints <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15841">#15841</a>
- FIX: 'Investigate' using inaccessible local model shows "insufficient credits"
- FIX: Add options selection to annotations <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15744">#15744</a>
- FIX: Appliance images in SOC grid misaligned <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15713">#15713</a>
- FIX: Consider setting Elastic Agent output level to warning only <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15431">#15431</a>
- FIX: Deterministically sort threshold.conf <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15815">#15815</a>
- FIX: Improve elastic agent install outcome to check that the installation is healthy
- FIX: Improve lucene and elastic query param validation <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15860">#15860</a>
- FIX: Improve reverse DNS lookups success rate <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15760">#15760</a>
- FIX: Improve usability for visually impaired users
- FIX: JA4+ license hyperlink <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15717">#15717</a>
- FIX: Make SOC and Kratos enabled annoations readonly <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15827">#15827</a>
- FIX: Modifying detection templates in config causes SOC to crash loop <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15798">#15798</a>
- FIX: Need better user feedback when attaching assistant chat to a case <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15689">#15689</a>
- FIX: Node descriptions containing both spaces and numbers prevent pillar creation <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15540">#15540</a>
- FIX: Prevent excessive OnionAI query length
- FIX: Reactor sominion_setup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15834">#15834</a>
- FIX: Refactor Detections backup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/14992">#14992</a>
- FIX: Reinstall <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15811">#15811</a>
- FIX: SOUP verify all Elasticsearch nodes are compatible with the next Elasticsearch version <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15908">#15908</a>
- FIX: Suricata pcap-log max-files rounds to 0 when calculated value is between 0 and 1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15740">#15740</a>
- FIX: UI should show the name of the current Dashboard <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15703">#15703</a>
- FIX: Use hunt action link for case observable hunt pivots <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15752">#15752</a>
- FIX: Use safeload for loading filecheck config <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15859">#15859</a>
- FIX: Zeek ingest pipeline for JA4d.log <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15886">#15886</a>
- UPGRADE: Axios to 1.15.0 in SOC <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15774">#15774</a>
- UPGRADE: CyberChef to 11.0.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15890">#15890</a>
- UPGRADE: Elasticsearch to 9.3.3
- UPGRADE: Kratos and Hydra 26.2.0+pgx <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15796">#15796</a>
- UPGRADE: SOC Go dependencies <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15795">#15795</a>
- UPGRADE: SOC frontend dependency libs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15848">#15848</a>
- UPGRADE: Suricata to 8.0.5 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15903">#15903</a>
- UPGRADE: Zeek to 8.0.8 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15794">#15794</a>
- UPGRADE: nginx to 1.30.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15891">#15891</a>

3.0.0 [20260331] Changes
----------------------

- FEATURE: Configurable Elasticsearch vm.max_map_count setting
- FEATURE: Dynamically load Zeek plugins on zeek startup <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15546">#15546</a>
- FEATURE: Enable JA4+ License Acceptance <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15560">#15560</a>
- FEATURE: Parsing for Zeek websockets logs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15657">#15657</a>
- FEATURE: Refresh login page with updated look
- FEATURE: Refresh SOC UI with updated look
- FEATURE: Support additional alt names in web cert
- FEATURE: Support docker ulimit customization <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15581">#15581</a>
- FEATURE: Suricata PCAP replacing Stenographer
- FIX: API 401 errors will no longer redirect <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15611">#15611</a>
- FIX: Cleanup file.absent and cron.absent
- FIX: Detections - Intermittent "error closing scroll" <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/14216">#14216</a>
- FIX: Duplicated user roles when refreshing frontend at Administration > Users <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15688">#15688</a>
- FIX: Enabled / Disabled Buttons for SOC Grid Configuration Options <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15649">#15649</a>
- FIX: Fix rule validators in SOC <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15533">#15533</a>
- FIX: Global override configs should not apply to certain indices <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15601">#15601</a>
- FIX: Network Transport for suricata alerts should be lowercase <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15668">#15668</a>
- FIX: Sensors are not checking in while processing long jobs <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15650">#15650</a>
- FIX: so-suricata-testrule script <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15396">#15396</a>
- FIX: STIG V1R3
- FIX: Suricata address-groups vars allow negation <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15664">#15664</a>
- FIX: Unable to create detections via Security Onion API <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15673">#15673</a>
- UPGRADE: All frontend 3rd party deps
- UPGRADE: ATTACK Navigator to 5.3.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15680">#15680</a>
- UPGRADE: CyberChef to 10.22.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15681">#15681</a>
- UPGRADE: ElastAlert2 to 2.28.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15685">#15685</a>
- UPGRADE: Golang 3rd party deps <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15647">#15647</a>
- UPGRADE: Golang to 1.26.1 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15580">#15580</a>
- UPGRADE: Hydra to 25.4.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15678">#15678</a>
- UPGRADE: Kafka to 3.9.2 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15684">#15684</a>
- UPGRADE: Kratos to 25.4.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15677">#15677</a>
- UPGRADE: Nginx to 1.29.6 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15686">#15686</a>
- UPGRADE: OpenCanary to 0.9.7 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15679">#15679</a>
- UPGRADE: Redis to 7.2.13 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15682">#15682</a>
- UPGRADE: Suricata to 8.0.4 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15625">#15625</a>
- UPGRADE: Telegraf to 1.38.0 <a href="https://github.com/Security-Onion-Solutions/securityonion/issues/15683">#15683</a>
- UPGRADE: Update Docker base images
