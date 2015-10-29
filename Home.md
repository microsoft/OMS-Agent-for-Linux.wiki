# Package Requirements
 **Required package** 	| **Description** 	| **Minimum version**
--------------------- | --------------------- | -------------------
 Glibc |	GNU C Library	| 2.5-12 
Openssl	| OpenSSL Libraries | 0.9.8b or 1.0
Curl | cURL web client | 7.15.5
PAM | Pluggable authentication Modules	 | 

**Note**: Either rsyslog or syslog-ng are required to collect syslog messages. The default syslog daemon on version 5 of Red Hat Enterprise Linux, CentOS, and Oracle Linux version (sysklog) is not supported for syslog event collection. To collect syslog data from this version of these distributions, the rsyslog daemon should be installed and configured to replace sysklog, 

# Install the Linux Agent
The Linux agent for Operations Management Suite comprises multiple packages. The release file contains the following packages, available by running the shell bundle with `--extract`:

**Package** | **Version** | **Description**
----------- | ----------- | --------------
omsagent | 1.0.0 | The Operations Management Suite Agent for Linux
omsconfig | 1.1.0 | Configuration agent for the OMS Agent
omi | 1.0.8.3 | Open Management Infrastructure (OMI) -- a lightweight CIM Server
scx | 1.6.1 | OMI CIM Providers for operating system performance metrics
apache-cimprov | 1.0.0 | Apache HTTP Server performance monitoring provider for OMI. Only installed if Apache HTTP Server is detected.
mysql-cimprov | 1.0.0 | MySQL Server performance monitoring provider for OMI. Only installed if MySQL/MariaDB server is detected.

## Upgrade from a Previous Release
If you have installed a prior Preview version of the Linux agent for Operations Management Suite, it must be removed (and configuration files purged) prior to installing this version. Upgrade from prior versions is not supported in this release.

### Removing Prior Versions
**CentOS Linux, Oracle Linux, RHEL, SLES**
```
sudo rpm -e omsagent scx omi
sudo rm -f /etc/opt/microsoft/omsagent/conf/omsagent.conf
```

**Debian, Ubuntu**
```
dpkg -P omsagent scx omi
sudo rm -f /etc/opt/microsoft/omsagent/conf/omsagent.conf
```

## Additional Installation Artifacts
After installing the Linux agent for OMS packages, the following additional system-wide configuration changes are applied. These artifacts are removed when the omsagent package is uninstalled.
* A non-privileged user named: `omsagent` is created. This is the account the omsagent daemon runs as
* A sudoers “include” file is created at /etc/sudoers.d/omsagent This authorizes omsagent to restart the syslog and omsagent daemons. If sudo “include” directives are not supported in the installed version of sudo, these entries will be written to /etc/sudoers.
* •	The syslog configuration is modified to forward a subset of events to the agent. For more information, see the **Configuring Data Collection** section below

## Steps to install the OMS Agent for Linux
The Linux agent is provided in a self-extracting and installable shell script bundle. This bundle contains Debian and RPM packages for each of the agent components and can be installed directly or extracted to retrieve the individual packages. One bundle is provided for x64 architectures and one for x86 architectures. 

**Installing the agent**

1. Transfer the appropriate bundle (x86 or x64) to your Linux computer, using scp/sftp.
2. Install the bundle by using the `--install` or `--upgrade` argument. Note: use the `--upgrade` argument if any existing packages are installed, as would be the case if the Linux agent for System Center Operations Manager is already installed. To onboard to Operations Management Suite during installation, provide the `-w <WorkspaceID>` and `-s <Shared Key>` parameters.

**To install and onboard directly:**
```
sudo sh ./omsagent-1.0.0-27.universal.x86.sh --install –w <workspaceid> -s <shared key>
```

**To install the agent packages and onboard at a later time:**
```
sudo sh ./omsagent-1.0.0-27.universal.x86.sh --install 
```

**To extract the agent packages from the bundle without installing:**
```
sudo sh ./omsagent-1.0.0-27.universal.x86.sh –-extract
```

**All bundle operations:**
```
Options:
  --extract              Extract contents and exit.
  --force                Force upgrade (override version checks).
  --install              Install the package from the system.
  --purge                Uninstall the package and remove all related data.
  --remove               Uninstall the package from the system.
  --restart-deps         Reconfigure and restart dependent service
  --upgrade              Upgrade the package in the system.
  --debug                use shell debug mode.

  -w id, --id id         Use workspace ID <id> for automatic onboarding.
  -s key, --shared key   Use <key> as the shared key for automatic onboarding.

  -? | --help            shows this usage text.
```

**MD5 Checksums**
```
```

## Onboarding with Operations Management Suite
If a workspace ID and key were not provided during the bundle installation, the agent must be subsequently registered with Operations Management Suite.

### Onboarding using the command line
Run the omsadmin.sh command supplying the workspace id and key for your workspace. This command must be run as root (w/ sudo elevation) or run as the created omsagent user:
```
cd /opt/microsoft/omsagent/bin
sudo ./omsadmin.sh -w <WorkspaceID> -s <Shared Key>
```

### Onboarding using a file
1.	Create the file /etc/omsagent-onboard.conf The file must be writable for the user omsagent. 
sudo su omsagent vi /etc/omsagent-onboard.conf
2.	Insert the following lines in the file with your Workspace ID and Shared Key:
`WORKSPACE_ID=<WorkspaceID>`
`SHARED_KEY=<Shared Key>`
3.	Restart the omsagent:
sudo service omsagent restart
4.	The file will be deleted on successful onboarding

## Viewing Linux Data
### Viewing Syslog events
From within the Operations Management Suite portal, access the **Log Search** tile. Predefined syslog search queries can be found in the **Log Management** grouping.
![](https://github.com/MSFTOSSMgmt/OMS-Agent-for-Linux/blob/master/docs/pictures/SyslogLogManagement.png?raw=true)

### Viewing Performance Data
From within the Operations Management Suite portal, access the Log Search tile. Enter in the search bar. "* (Type=Perf)" to view all performance counters.
![](https://github.com/MSFTOSSMgmt/OMS-Agent-for-Linux/blob/master/docs/pictures/PerfSearchView.png?raw=true)

### Viewing Nagios Alerts
From within the Operations Management Suite portal, access the Log Search tile. Enter in the search bar, "* (Type=Alert) SourceSystem=Nagios" to view all Nagios Alerts.
![](https://github.com/MSFTOSSMgmt/OMS-Agent-for-Linux/blob/master/docs/pictures/NagiosSearchView.png?raw=true)

## Configuring Data Collection
Data to collect (e.g. syslog events and performance metrics) can be defined centrally in the Operations Management Suite portal, or on the agents directly.  Selections that you define in the portal for data collection will be applied to the agents within 5 minutes. 

### Configuring Syslog collection from the OMS portal
* Log into the Operations Management Suite **Portal**
* From the **Overview** dashboard, select **Settings**
* From the Settings page, click on the **Data** link 
* Select **Syslogs** from the left-hand settings list
* Add or remove *facilities* to collect. For each facility, you can select relevant *severities* to collect

![](https://github.com/MSFTOSSMgmt/OMS-Agent-for-Linux/blob/master/docs/pictures/SyslogConfig.png?raw=true)

### Configuring Linux Performance Counter collection from the OMS portal
* Log into the Operations Management Suite **Portal**
* From the **Overview** dashboard, select **Settings**
* From the Settings page, click on the **Data**  link 
* Select **Linux performance counters** from the left-hand settings list
* Add or remove performance counters to collect. A complete list of available performance counters is available in the Appendix of this document. 
 * You can define a collection interval for each *Object* (i.e. category of performance counters).
 * Optionally, you can filter all performance counters for an *Object to a subset of instances. This is done by providing a Regular Expression value for the **InstanceName** input. For example: 
   * * - will match all instances
    * **(/|/var)** – will match Logical Disk instances named: `/` or `/var`
    * **_Total** – will match Processor instances named _Total
