# Release Notes

### Known Issues

None

### Release History

4.0.0 [2027xxxx]
----------------

##### Upgrade Notes

If you are upgrading to Security Onion 4.0 and have a custom Onion AI skill named `Alarms` or `ManageAlarms`, it will be deleted during the upgrade; consider renaming it prior to upgrading.

##### Changes

- TBD

Earlier (3.x) Upgrade Notes
---------------------------

If you are upgrading to Security Onion 3.5 and have grid alarms on Restart Required, GMD, LKS or FPS (`os_needs_restart`, `gmd_enabled`, `lks_enabled`, `fps_enabled`) whose threshold is `1` or `0`, then review those alarms before upgrading. They now evaluate correctly, so they may trigger or clear, and send notifications, right after the upgrade.

If you are upgrading to Security Onion 3.5 and have a Monitor Packet Drops alarm, then remove that alarm and add it again with a threshold in packets per second. Its unit changed from Mbps to packets per second, and existing thresholds are not converted.

If you are upgrading to Security Onion 3.5 and have custom Onion AI agents or skills then the following may apply to your grid:

- For custom agents that update custom reports, grant it the new `ManageReports` skill in the Agent Studio. The `update_custom_report` tool moved there from the `Reports` skill.
- The `Tuning` skill is now `ManageDetections`.
- Any custom skills named `ManageDetections`, `ManageReports`, `Schedules`, or `ManageSchedules` will be deleted during the upgrade; consider renaming prior to upgrading.

If Onion AI shows that it needs attention after the upgrade, see [Agent Studio](agent-studio.md#when-onion-ai-needs-attention).
