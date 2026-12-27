# Real-Time Active Directory Monitoring with Datadog

![Platform](https://img.shields.io/badge/Platform-Windows%20Server-blue)
![Monitoring](https://img.shields.io/badge/Monitoring-Datadog-purple)
![Technology](https://img.shields.io/badge/Technology-Active%20Directory-orange)
![Observability](https://img.shields.io/badge/Focus-Observability-green)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success)

## 1. Project Overview

Active Directory (AD) is a critical component of enterprise IT infrastructure. Organizations use it to manage user identities, authentication, computer accounts, security policies, and access to network resources.

For IT administrators, monitoring Active Directory is essential to ensure that domain controllers remain healthy, available, and responsive.

But how can administrators identify performance problems before they affect users?

How can they monitor authentication activities, detect account lockouts, and receive notifications when important services experience problems?

This is where **Datadog** becomes useful.

Datadog is a cloud-based monitoring and observability platform that provides centralized visibility into infrastructure performance, application health, logs, and security-related activities.

In this project, we will integrate Microsoft Active Directory with Datadog using the Datadog Agent installed on Windows Server domain controllers.

The solution will collect infrastructure metrics, Active Directory performance metrics, and Windows Security Event Logs.

These collected data points will help administrators understand the health and security activities of their Active Directory environment.

### What will we achieve?

By completing this project, you will learn how to:

- Monitor Windows Server infrastructure in real time.
- Collect Active Directory performance metrics.
- Monitor CPU, memory, disk, and network utilization.
- Monitor Active Directory replication and LDAP performance.
- Monitor important Windows services.
- Collect Windows Security Event Logs.
- Analyze successful and failed authentication activities.
- Monitor Active Directory account lockouts.
- Create customized Datadog dashboards.
- Configure alerts for infrastructure and security events.

---

## 2. Understanding the Architecture

Before installing Datadog, let's understand how the monitoring solution works.

### Monitoring Architecture

```text
          Windows Server
        (Active Directory)
                 |
                 |
          Datadog Agent
                 |
       +---------+---------+
       |                   |
       |                   |
 Infrastructure       Windows Event
    Metrics                Logs
       |                   |
       +---------+---------+
                 |
                 |
          Datadog Platform
                 |
       +---------+---------+
       |                   |
       |                   |
    Metrics              Logs
       |                   |
       +---------+---------+
                 |
                 |
        Datadog Dashboards
                 |
                 |
          Alert Monitors
                 |
                 |
        IT Administrator
```

### How does it work?

| Component | Responsibility |
|---|---|
| Active Directory | Manages users, computers, authentication, and domain services. |
| Datadog Agent | Collects infrastructure metrics, integration metrics, and configured logs. |
| Active Directory Integration | Collects Active Directory performance metrics. |
| Windows Event Log Integration | Collects selected Windows Event Logs. |
| Datadog Platform | Processes and stores the collected monitoring information. |
| Datadog Dashboards | Displays infrastructure performance and security information. |
| Datadog Monitors | Generates alerts when configured conditions are met. |

**Simple explanation:**

Think of the Datadog Agent as a monitoring assistant installed on your Windows Server.

It continuously collects information about server performance and selected Windows events.

This information is sent to the Datadog platform, where administrators can view dashboards, investigate problems, and receive alerts.

---

## 3. Lab Environment and Prerequisites

### Required Infrastructure

| Component | Description |
|---|---|
| Windows Server | Hosts Active Directory Domain Services |
| Active Directory | Configured domain environment |
| Datadog Account | Used to access the monitoring platform |
| Datadog Agent | Installed on the Active Directory servers |
| Datadog Active Directory Integration | Collects AD performance metrics |
| Windows Event Log Integration | Collects Windows security and system events |

### Example Lab Configuration

The following IP addresses are examples. Replace them with your actual lab configuration.

| Server | IP Address | Purpose |
|---|---|---|
| AD Server 01 | 192.168.1.10 | Primary Domain Controller |
| AD Server 02 | 192.168.1.11 | Additional Domain Controller |

### Network Requirements

Datadog Agent communicates with the Datadog cloud platform.

For standard Agent communication, allow outbound HTTPS traffic over TCP port 443 to the appropriate Datadog endpoints for your organization's Datadog site.

**Important:** Datadog is a cloud-based platform. You do not need to install a separate Prometheus or Splunk server for this project.

---

## 4. Installation and Configuration

### Step 1: Create a Datadog Account

First, we need a Datadog account to access the monitoring platform.

**Installation procedure:**

1. Visit the official Datadog website.
2. Create a Datadog account.
3. Select the appropriate Datadog site for your organization.
4. Complete the initial account configuration.
5. Navigate to Organization Settings.
6. Open API Keys.
7. Create or obtain an API key for Agent installation.

Official website:

https://www.datadoghq.com/

**Important security recommendation:**

An API key is a sensitive credential. Never publish it in your GitHub repository, screenshots, or publicly accessible configuration files.

---

### Step 2: Install Datadog Agent on Windows Server

The Datadog Agent is the software responsible for collecting monitoring information from Windows Server.

It runs as a Windows service and communicates with the Datadog platform.

**Installation procedure:**

1. Log in to your Datadog account.
2. Navigate to Integrations or Fleet Automation.
3. Select Agent Installation.
4. Choose Windows as the operating system.
5. Follow the installation instructions.
6. Download the Windows Agent installer.

Official download:

https://docs.datadoghq.com/agent/supported_platforms/windows/

You can also use the MSI installer for automated deployment.

Open PowerShell as Administrator.

Example:

```powershell
msiexec.exe /i "datadog-agent-<version>.msi" /qn `
  APIKEY="<YOUR_API_KEY>" `
  SITE="datadoghq.com" `
  DDAGENTUSER_PASSWORD="<SECURE_AGENT_PASSWORD>"
```

Replace:

- `<version>` with the downloaded installer version.
- `<YOUR_API_KEY>` with your Datadog API key.
- `datadoghq.com` with your organization's Datadog site, if different.
- `<SECURE_AGENT_PASSWORD>` with a secure password for the Agent service account where required.

**Important:** Datadog's Windows Agent installer uses a dedicated Agent service account. Domain-controller deployments have additional account and permission requirements. Follow the official installation guidance for domain environments.

Avoid placing actual credentials in scripts committed to GitHub or in shared PowerShell history.

**Verify Agent installation:**

```powershell
Get-Service "DatadogAgent"
```

Check the service status:

```powershell
Get-Service "DatadogAgent" | Format-Table Name, Status
```

If the service is stopped:

```powershell
Start-Service "DatadogAgent"
```

**Expected Result:**

The Datadog Agent is installed and running on the Windows Server.

---

### Step 3: Verify Datadog Agent Connectivity

After installation, we need to verify that the Agent is communicating with the Datadog platform.

Open PowerShell as Administrator.

Run:

```powershell
& "C:\Program Files\Datadog\Datadog Agent\bin\agent.exe" status
```

This command displays information about the Agent, including:

- Agent version.
- Host information.
- Connectivity status.
- Enabled integrations.
- Collected metrics.
- Log collection status.

You can also open Datadog and navigate to Infrastructure → Hosts.

**Expected Result:**

Your Active Directory server should appear in the Datadog infrastructure host list.

---

### Step 4: Configure Active Directory Performance Monitoring

Datadog provides a dedicated Active Directory integration.

The integration collects performance metrics from Windows performance objects, including:

- NTDS.
- Netlogon.
- Security System-Wide Statistics.
- DFS Replication, when applicable.
- DHCP Server, when applicable.

The integration is included with the Datadog Agent. No separate installation is required.

**Configuration location:**

```text
C:\ProgramData\Datadog\conf.d\active_directory.d\conf.yaml
```

The default configuration generally supports local Active Directory performance monitoring.

For an explicit configuration, use:

```yaml
init_config:

instances:
  - {}
```

Save the configuration.

Restart the Datadog Agent:

```powershell
Restart-Service "DatadogAgent"
```

Verify the integration:

```powershell
& "C:\Program Files\Datadog\Datadog Agent\bin\agent.exe" status
```

Look for:

```text
active_directory
```

under the Checks section.

**Expected Result:**

Datadog starts collecting supported Active Directory performance metrics.

---

### Step 5: Configure Windows Service Monitoring

Active Directory depends on several important Windows services.

If one of these services stops unexpectedly, domain authentication and other directory operations may be affected.

We can use Datadog's Windows Services integration to monitor important services.

**Configuration location:**

```text
C:\ProgramData\Datadog\conf.d\windows_service.d\conf.yaml
```

Example configuration:

```yaml
init_config:

instances:
  - services:
      - ntds
      - netlogon
      - kdc
      - adws
      - dfsr
```

These services represent:

| Service | Purpose |
|---|---|
| NTDS | Active Directory Domain Services |
| Netlogon | Supports domain authentication and secure channel operations |
| KDC | Kerberos authentication |
| ADWS | Active Directory Web Services |
| DFSR | Distributed File System Replication |

Save the configuration.

Restart the Agent:

```powershell
Restart-Service "DatadogAgent"
```

**Expected Result:**

Datadog can monitor the state of the configured Windows services, subject to the Agent account having the required service permissions.

---

### Step 6: Configure Windows Event Log Collection

Now let's configure Datadog to collect Windows Event Logs.

Windows Event Logs contain information about:

- Successful authentication.
- Failed authentication.
- Account lockouts.
- User account creation.
- System errors.
- Application errors.

Datadog provides a Windows Event Log integration for collecting these events.

**First, enable log collection.**

Open:

```text
C:\ProgramData\Datadog\datadog.yaml
```

Locate the following setting:

```yaml
logs_enabled: true
```

Save the file.

**Next, configure Windows Event Log collection.**

Open:

```text
C:\ProgramData\Datadog\conf.d\win32_event_log.d\conf.yaml
```

Add the following configuration:

```yaml
logs:

  - type: windows_event
    channel_path: Security
    source: windows.events
    service: Windows

  - type: windows_event
    channel_path: System
    source: windows.events
    service: Windows

  - type: windows_event
    channel_path: Application
    source: windows.events
    service: Windows
```

**Understanding the configuration:**

| Configuration | Purpose |
|---|---|
| type | Defines the collection method |
| windows_event | Collects Windows Event Logs |
| channel_path | Specifies the Windows Event Log channel |
| source | Identifies the log source |
| service | Identifies the service associated with the logs |

The three configured channels are:

- Security: Authentication and security-related activities.
- System: Windows operating system events.
- Application: Application-related events.

**Important security requirement:**

The Datadog Agent service account must have permission to read the Windows Security Event Log. Follow Datadog's domain-environment installation requirements and Event Log Readers permission guidance.

Restart the Agent:

```powershell
Restart-Service "DatadogAgent"
```

**Expected Result:**

Datadog starts collecting the selected Windows Event Logs.

---

## 5. Understanding Important Active Directory Security Events

Before creating dashboards, let's understand some important Windows Security Event IDs.

| Event ID | Description | Security Importance |
|---|---|---|
| 4624 | Successful account logon | Identifies successful authentication |
| 4625 | Failed account logon | Helps identify incorrect passwords and possible password-guessing attempts |
| 4634 | Account logoff | Tracks account logoff activities |
| 4648 | Logon attempted using explicit credentials | Helps investigate alternate credential usage |
| 4720 | User account created | Tracks new account creation |
| 4722 | User account enabled | Tracks account activation |
| 4723 | Attempt to change account password | Tracks password change attempts |
| 4724 | Attempt to reset account password | Tracks password reset attempts |
| 4725 | User account disabled | Tracks account deactivation |
| 4726 | User account deleted | Tracks account deletion |
| 4740 | User account locked out | Helps investigate account lockouts |
| 4767 | User account unlocked | Tracks account unlock activities |
| 4771 | Kerberos pre-authentication failed | Helps investigate Kerberos authentication failures |
| 4776 | Domain controller attempted to validate credentials | Helps investigate NTLM authentication |

**Note:** These events depend on Windows Advanced Audit Policy configuration and the type of activity being monitored.

Some events are generated on domain controllers, while others may originate from member workstations and servers.

---

## 6. Practical Exercises

Now that Datadog is collecting information, let's build dashboards and monitoring alerts.

### Exercise 1: Verify Datadog Agent Configuration

**Objective:** Confirm that the Datadog Agent is successfully collecting and reporting information.

**Steps:**

1. Log in to Datadog.
2. Navigate to Infrastructure → Hosts.
3. Locate your Active Directory server.
4. Open the host details.
5. Review the available infrastructure metrics.
6. Verify that the Agent is reporting successfully.

On the Windows Server, execute:

```powershell
& "C:\Program Files\Datadog\Datadog Agent\bin\agent.exe" status
```

**Expected Result:**

The Active Directory server appears in Datadog, and the Agent reports its status successfully.

---

### Exercise 2: Create an Active Directory Infrastructure Dashboard

**Objective:** Build a dashboard to monitor the health and performance of Windows Server and Active Directory.

Navigate to:

Dashboards → New Dashboard.

Create a dashboard named:

```text
Active Directory Infrastructure Monitoring
```

Add widgets for the following metrics:

| Metric | Monitoring Purpose |
|---|---|
| CPU Usage | Monitor processor utilization |
| Memory Usage | Identify memory pressure |
| Disk Utilization | Monitor available storage |
| Network Traffic | Monitor network performance |
| LDAP Operations | Monitor directory query activity |
| AD Replication | Monitor directory replication performance |
| Netlogon Performance | Identify authentication bottlenecks |
| Windows Services | Monitor critical service availability |

**Example Datadog metric names:**

```text
active_directory.netlogon.semaphore_waiters
active_directory.netlogon.semaphore_holders
```

These metrics help identify authentication processing bottlenecks.

For general Windows infrastructure metrics, use the Datadog Metrics Explorer to discover the metric names available from your installed Agent and enabled integrations.

Configure each widget using the appropriate visualization:

- Timeseries.
- Query Value.
- Top List.
- Table.
- Gauge.

**Expected Result:**

A centralized dashboard displaying Windows Server health and Active Directory performance information.

---

### Exercise 3: Monitor Successful Active Directory Logons

**Objective:** Monitor successful authentication activities.

Windows Security Event ID 4624 represents a successful account logon.

Navigate to:

Logs → Explorer.

Search for:

```text
source:windows.events @EventID:4624
```

Set the time range to:

```text
Past 1 hour
```

If the `EventID` attribute is not available, inspect an individual log entry and identify how the event ID is parsed in your environment.

You can then use the corresponding attribute in your search.

**Dashboard implementation:**

1. Navigate to Dashboards.
2. Open your Active Directory dashboard.
3. Add a new widget.
4. Select a log-based visualization.
5. Configure the search query.
6. Select a suitable time-series or table visualization.
7. Save the dashboard.

**Expected Result:**

A dashboard widget displaying successful authentication events.

---

### Exercise 4: Identify Failed Authentication Attempts

**Objective:** Identify failed logon activities that may require investigation.

Windows Security Event ID 4625 represents a failed account logon.

Run the following search in Logs Explorer:

```text
source:windows.events @EventID:4625
```

To investigate events associated with a particular user, inspect the event attributes and apply a filter to the account field available in your environment.

For example, if the parsed account field is `@TargetUserName`:

```text
source:windows.events @EventID:4625 @TargetUserName:administrator
```

**Security insight:**

Repeated failed authentication attempts may indicate:

- Incorrect saved passwords.
- Misconfigured applications.
- Expired service-account credentials.
- Password-guessing activity.
- Unauthorized authentication attempts.

Always investigate the surrounding events before deciding whether the activity is malicious.

**Expected Result:**

You can identify failed authentication events and investigate the associated user and host information.

---

### Exercise 5: Monitor Active Directory Account Lockouts

**Objective:** Identify accounts that are repeatedly getting locked out.

Windows Security Event ID 4740 represents an account lockout.

Run:

```text
source:windows.events @EventID:4740
```

Create a dashboard widget to visualize account lockout events.

You can also investigate the available event attributes to identify:

- Account name.
- Domain controller.
- Event timestamp.
- Caller computer name, when available.

**Expected Result:**

A dashboard panel displaying account lockout activities.

**Security insight:**

Repeated account lockouts may be caused by outdated saved passwords, scheduled tasks, background services, or suspicious authentication attempts.

---

### Exercise 6: Monitor Active Directory Performance Issues

**Objective:** Identify potential performance problems affecting domain controllers.

Create widgets for:

1. CPU utilization.
2. Memory utilization.
3. Disk utilization.
4. LDAP operations.
5. Active Directory replication.
6. Netlogon authentication performance.
7. Critical Windows services.

For Active Directory-specific metrics, explore the `active_directory.*` metric namespace in Datadog Metrics Explorer.

For example:

```text
active_directory.netlogon.semaphore_waiters
```

A high number of semaphore waiters may indicate authentication processing contention and should be investigated alongside other metrics.

**Expected Result:**

An infrastructure dashboard providing visibility into Active Directory performance.

---

### Exercise 7: Configure Alerts for Active Directory Performance Issues

**Objective:** Notify administrators when important performance thresholds are exceeded.

For this exercise, let's configure an alert for high CPU utilization.

**Steps:**

1. Navigate to Monitors.
2. Select New Monitor.
3. Choose Metric Monitor.
4. Select the appropriate Windows CPU utilization metric.
5. Configure the alert threshold.
6. Set the evaluation period to five minutes.
7. Configure notification recipients.
8. Save the monitor.

Example alert condition:

```text
CPU utilization > 80%
for 5 minutes
```

You can also create monitors for:

| Monitor | Example Condition |
|---|---|
| High CPU Usage | CPU utilization above 80% |
| High Memory Usage | Memory utilization above 85% |
| Low Disk Space | Free disk space below 15% |
| AD Service Failure | Critical service is not running |
| Replication Issues | Replication-related metrics indicate abnormal behavior |

These are example thresholds. Adjust them according to your organization's normal operating baseline.

**Expected Result:**

Datadog generates alerts when configured infrastructure monitoring conditions are met.

---

### Exercise 8: Configure Alerts for Failed Authentication Attempts

**Objective:** Notify administrators when an account experiences repeated failed logon attempts.

Navigate to:

Monitors → New Monitor → Logs.

Configure a log query:

```text
source:windows.events @EventID:4625
```

Set the evaluation window to five minutes.

Configure the alert to trigger when the number of matching log events reaches your chosen threshold.

Example:

```text
10 or more failed logon events
within 5 minutes
```

Configure a notification message:

```text
WARNING: Multiple failed authentication attempts detected.

Host: {{host.name}}

Please investigate the associated Windows Security Events.

Review the source IP, affected account, and authentication history.
```

**Expected Result:**

Administrators receive notifications when the configured failed-authentication threshold is reached.

**Important:** Configure the monitor to group or aggregate events appropriately. A global threshold can behave differently from a per-user or per-host threshold.

---

## 7. Troubleshooting Guide

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| Agent not running | Windows service stopped | Restart DatadogAgent |
| Host not visible in Datadog | API key or network configuration problem | Verify API key, site, and outbound HTTPS connectivity |
| Active Directory metrics missing | Integration configuration issue | Check active_directory.d/conf.yaml |
| Security logs missing | Log collection disabled | Enable logs_enabled in datadog.yaml |
| Security events inaccessible | Agent service account lacks permissions | Review Event Log Readers permissions |
| Windows services not monitored | Integration not configured | Check windows_service.d/conf.yaml |
| Dashboard is empty | Incorrect metric or log query | Verify available metrics and log attributes |
| Alerts not triggering | Incorrect monitor query or threshold | Validate the query and evaluation window |
| Agent reports integration errors | Incorrect YAML configuration | Check indentation and configuration syntax |

### Useful troubleshooting commands

**Check Datadog Agent service:**

```powershell
Get-Service "DatadogAgent"
```

**Restart Datadog Agent:**

```powershell
Restart-Service "DatadogAgent"
```

**Check Agent status:**

```powershell
& "C:\Program Files\Datadog\Datadog Agent\bin\agent.exe" status
```

**List Windows Event Log channels:**

```powershell
Get-WinEvent -ListLog *
```

**View the most active Windows Event Log channels:**

```powershell
Get-WinEvent -ListLog * |
    Sort-Object RecordCount -Descending
```

**Check Datadog Agent logs:**

```powershell
Get-Content "C:\ProgramData\Datadog\logs\agent.log" -Tail 50
```

---

## 8. Security Best Practices

When implementing Datadog in an enterprise environment, security must always be considered.

Recommended practices:

1. Never publish Datadog API keys in GitHub repositories.
2. Restrict access to Datadog dashboards and monitoring resources.
3. Use role-based access control (RBAC).
4. Apply least-privilege principles to the Datadog Agent service account.
5. Protect Windows Security Event Logs from unauthorized access.
6. Use secure outbound communication over HTTPS.
7. Configure appropriate log retention and indexing policies.
8. Monitor the health of the Datadog Agent itself.
9. Regularly review authentication failures and account lockouts.
10. Keep Windows Server and Datadog Agent versions updated.
11. Avoid collecting unnecessary sensitive information.
12. Review monitoring costs, especially when enabling custom performance counters and high-volume log collection.

**Enterprise recommendation:**

Use centralized Agent configuration management for larger environments. This makes it easier to maintain consistent monitoring settings across multiple domain controllers.

---

## 9. Learning Outcomes

After completing this project, you should understand:

- What Datadog is and how it works.
- How to install Datadog Agent on Windows Server.
- How to monitor Active Directory performance.
- How to monitor important Windows services.
- How to collect Windows Security Event Logs.
- How to identify successful and failed logon events.
- How to investigate account lockouts.
- How to create infrastructure dashboards.
- How to configure metric and log monitors.
- How enterprise observability platforms support IT operations.

---

## 10. Official Documentation and References

Always refer to official vendor documentation when implementing Datadog in a production environment.

| Technology | Official Documentation |
|---|---|
| Datadog | https://docs.datadoghq.com/ |
| Windows Agent Installation | https://docs.datadoghq.com/agent/supported_platforms/windows/ |
| Active Directory Integration | https://docs.datadoghq.com/integrations/active-directory/ |
| Windows Event Log Integration | https://docs.datadoghq.com/integrations/event-viewer/ |
| Windows Services Integration | https://docs.datadoghq.com/integrations/windows-service/ |
| Windows Performance Counters | https://docs.datadoghq.com/integrations/windows-performance-counters/ |
| Datadog Log Management | https://docs.datadoghq.com/logs/ |
| Datadog Log Search Syntax | https://docs.datadoghq.com/logs/explorer/search_syntax/ |
| Datadog Dashboards | https://docs.datadoghq.com/dashboards/ |
| Datadog Monitors | https://docs.datadoghq.com/monitors/ |

---

## 11. Conclusion

Monitoring Active Directory is essential for maintaining the reliability, availability, and security of enterprise IT infrastructure.

By integrating Microsoft Active Directory with Datadog, administrators can gain centralized visibility into infrastructure performance, directory service operations, Windows services, and authentication-related events.

This project demonstrates how Datadog can be used to collect, visualize, and analyze Active Directory metrics and Windows Event Logs.

It also introduces important enterprise observability concepts, including infrastructure monitoring, log management, dashboards, and alerting.

**Monitor proactively. Identify problems early. Improve infrastructure reliability.**

---

**Project Category:** IT Infrastructure Monitoring / Observability  
**Technologies:** Windows Server, Active Directory, Datadog Agent, Datadog Integrations, Windows Event Logs  
**Difficulty:** Beginner to Intermediate  
**Implementation Type:** Hands-on Lab

**Author:** Xitiz Basnet
