# Troubleshooting

## FIM Events Not Appearing

### Symptom

Changes to files in monitored directories did not produce events in the dashboard.

### Cause

By default, `syscheckd` runs a scheduled scan every 12 hours (43200 seconds). Changes are not reported until the next scan.

### Resolution

Edit `/var/ossec/etc/ossec.conf` on the agent and add `realtime="yes" check_all="yes"` to the monitored directories:

```xml
<directories realtime="yes" check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
```

Restart the agent:

```bash
sudo systemctl restart wazuh-agent
```

If events are still missing, check the agent log:

```bash
sudo tail -n 50 /var/ossec/logs/ossec.log
```

### Evidence

![Directories configuration before the change](../images/08-fim-config-before.png)

![Default scan frequency of 43200 seconds](../images/09-fim-scan-frequency.png)

## Vulnerability Detection Tab Is Empty

### Symptom

The Vulnerability Detection tab shows no results for kali-target.

### Cause

The default Wazuh CVE feed targets standard distributions and platforms such as Ubuntu, Debian, RHEL, and Windows. Kali Linux is a rolling release with different package version numbering, so its packages are not matched against the feed.

An empty tab does not mean that the endpoint has no vulnerabilities.

### Next Step

Add an Ubuntu Server VM as a second agent to test CVE detection end to end.

### Evidence

![Empty vulnerability tab](../images/07-vulnerability-empty.png)
