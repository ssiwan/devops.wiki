Download
: https://www.sophos.com/en-us/products/free-tools/sophos-antivirus-for-linux.aspx
tar 
- tar -xzvf sav-linux-free-9.tgz
- ./sophos-av/install.sh 
- Y (accept license)
- /opt/sophos-av
- Y (on-access scanning)
- Sophos to autoupdate (s)
- free (f)
- Proxy (N)


./sophos-av/install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVLvRQL133F0 --update-source-password=k5va9rpkv5i --extra-options="--preferFree" --automatic --enableOnBoot=True


template reference:
<?xml version="1.0" encoding="UTF-8" ?><!DOCTYPE SophosAntiVirus SYSTEM "savd.dtd"><SophosAntiVirus xmlns="savd.xsd"><Sophos><OnAccess><EnableOnStart>true</EnableOnStart><Quarantine>false</Quarantine><TakeActionOnClose>false</TakeActionOnClose><RestrictProcessExclusions>false</RestrictProcessExclusions><OnEnable><StartupTimeoutMs>60000</StartupTimeoutMs><Scan /><NoScan /></OnEnable><OnDisable><StopTimeoutMs>30000</StopTimeoutMs><ScanTimeoutMs>10000</ScanTimeoutMs><Scan /><NoScan /></OnDisable><Scanner><HookModule>talpa_vfshook</HookModule><Processes>2</Processes><ThreadsPerProcess>5</ThreadsPerProcess><AdaptiveThreading>true</AdaptiveThreading><MaximumThreads>5</MaximumThreads><MissingHeartbeatDurationSec>60</MissingHeartbeatDurationSec><AutomaticAction /><DenyOnDetectionError>false</DenyOnDetectionError><DenyOnOperatingSystemError>true</DenyOnOperatingSystemError><DenyOnCorruptFile>false</DenyOnCorruptFile><AllowIfEncrypted>false</AllowIfEncrypted><AllowIfPartVolume>false</AllowIfPartVolume><AllowIfNotSupported>false</AllowIfNotSupported><AllowCorruptInCleanArchive>true</AllowCorruptInCleanArchive><TalpaDevicePath>/dev/sophos-vc</TalpaDevicePath><TalpaVettingTimeoutMs>100</TalpaVettingTimeoutMs><TalpaVettingGroup>0</TalpaVettingGroup><FileCacheSizeBytes>4096</FileCacheSizeBytes><UseExtendedRegex>true</UseExtendedRegex><GracePeriods><StopTimeoutMs>20000</StopTimeoutMs><KillTimeoutMs>2000</KillTimeoutMs></GracePeriods><RespawnThrottling><Limit>5</Limit><Max>10</Max><PeriodDurationMs>20000</PeriodDurationMs></RespawnThrottling><ExclusionEncodings>UTF-8</ExclusionEncodings><ExclusionEncodings>EUC-JP</ExclusionEncodings><ExclusionEncodings>ISO-8859-1</ExclusionEncodings><FileExclusions><Glob /><Expression /></FileExclusions><MountExclusions><DeviceExpression /><DeviceGlob /><MountpointExpression /></MountExclusions><ThreatDetection><U32><EnableAutoStop>0</EnableAutoStop><ExecFileDisinfection>1</ExecFileDisinfection><Xml>0</Xml><SXLLiveProtection>0</SXLLiveProtection></U32><U16 /><STR /><VirusDataDir>./lib/sav</VirusDataDir><IdeDir>./lib/sav</IdeDir><UseSharedMemory>false</UseSharedMemory><SXL><ServerList>00010203</ServerList><TopLevelDomain>nix.sophosxl.net</TopLevelDomain></SXL></ThreatDetection></Scanner><Talpa><intercept-filters><Cache><fstypes>ext3</fstypes><fstypes>ext4</fstypes><fstypes>ext2</fstypes><fstypes>tmpfs</fstypes><fstypes>devtmpfs</fstypes><fstypes>iso9660</fstypes><fstypes>udf</fstypes><fstypes>xfs</fstypes><fstypes>reiserfs</fstypes><fstypes>jfs</fstypes><fstypes>vfat</fstypes><fstypes>msdos</fstypes><fstypes>ntfs</fstypes><fstypes>hfs</fstypes><fstypes>minix</fstypes><fstypes>ramfs</fstypes><fstypes>romfs</fstypes><fstypes>ufs</fstypes><fstypes>umsdos</fstypes><fstypes>xenix</fstypes><fstypes>cramfs</fstypes><status>enable</status></Cache><DebugSyslog><status>disable</status></DebugSyslog><FilesystemExclusionProcessor><paths /><fstypes /></FilesystemExclusionProcessor><FilesystemInclusionProcessor><status>false</status><include-path>/</include-path></FilesystemInclusionProcessor><VettingController><timeout-ms>10000</timeout-ms><fs-timeout-ms>60000</fs-timeout-ms><xsmartsched-fix>true</xsmartsched-fix><interruptible>false</interruptible></VettingController></intercept-filters></Talpa><Fanotify><ExcludeFilesystems /></Fanotify><PreferFanotify>false</PreferFanotify><DisableFanotify>true</DisableFanotify></OnAccess><Notification><debug>False</debug><QueueLimit>50</QueueLimit><Notifiers><Log><Status>True</Status><Location>./log</Location><Prefix>savd</Prefix><MaxSizeMiB>100</MaxSizeMiB><ErrorCategory>log.error</ErrorCategory><ThreatCategory>log.threat</ThreatCategory></Log><Syslog><Status>True</Status><Facility>DAEMON</Facility></Syslog><UI><Status>enabled</Status><ttynotification>True</ttynotification><popupNotification>True</popupNotification><Message><ContactMessage /></Message></UI><Email><Status>enabled</Status><Server>localhost:25</Server><SendThreatEmail>true</SendThreatEmail><SendScanErrorEmail>true</SendScanErrorEmail><SendErrorEmail>true</SendErrorEmail><SendLogEmailLevel>FATAL</SendLogEmailLevel><SendDemandSummaryAlways>false</SendDemandSummaryAlways><SendDemandSummaryIfThreat>true</SendDemandSummaryIfThreat><Message><ThreatMessage /><ScanErrorMessage /><LogMessage /></Message><EmailLanguage>English</EmailLanguage><AlwaysSend><MsgID>USING_BACKUP_CONFIGURATION</MsgID><MsgID>ALL_UPDATE_SOURCES_FAILED</MsgID><MsgID>RESPAWN-LIMIT</MsgID><MsgID>VIRUS-DATA-OLD</MsgID><MsgID>TALPA-FAILURE</MsgID><MsgID>TALPA-COMPILED</MsgID></AlwaysSend><Recipient><To>root@localhost</To></Recipient><Log>true</Log></Email></Notifiers></Notification><OnDemand><LogStartStop>true</LogStartStop><LogDetails>true</LogDetails></OnDemand><Core /><WebUI><HttpPort>8081</HttpPort><Username>admin</Username><Password /></WebUI><CID><SophosUpdateLocation locked="true">sdds:SOPHOS</SophosUpdateLocation><NotifyOnUpdate>false</NotifyOnUpdate><NotifyOnCheck>false</NotifyOnCheck></CID><Update><EnableAutoUpdating>true</EnableAutoUpdating><Primary><Policy>recommended</Policy></Primary></Update><LogPrimaryUpdateError>true</LogPrimaryUpdateError><DetectionFeedback><MaxQueueSize>8192</MaxQueueSize><LookupDomain>fileupload.sophosxl.net</LookupDomain><UploadURL>fileupload.sophosxl.net</UploadURL><UploadFiles>false</UploadFiles></DetectionFeedback></Sophos><Corporate /><Machine><OnAccess><DisableFanotify>0</DisableFanotify></OnAccess></Machine><User><OnAccess><EnableOnStart>1</EnableOnStart><Scanner><ThreatDetection><U32><SXLLiveProtection>1</SXLLiveProtection></U32></ThreatDetection></Scanner></OnAccess><Update><Primary><Username>{{ hostvars[groups['common'][0]]['sophos_source_username'] }}</Username><Cache>/opt/sophos-av/update/cache/Primary</Cache><AllDistros>0</AllDistros><Vendors /><Source>sophos:</Source><Password>{{ hostvars[groups['common'][0]]['sophos_source_password'] }}</Password></Primary><PeriodMinutes>60</PeriodMinutes></Update><DetectionFeedback><UploadFiles>0</UploadFiles></DetectionFeedback></User></SophosAntiVirus>

The credentials are fetched from https://amicreds.sophosupd.com/freelinux/creds.dat


Notes:
■ To run an on-demand scan of the computer, type:
savscan /
#Added extra files

./sophos-av/./install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVL85O4BRAY1 --update-source-password=9ufj7pd6zd1 --AllDistros=0 --Source=sophos: --automatic --enableOnBoot=True

* grep -rnw  -e "FAVL85O4BRAY1"  9ufj7pd6zd1
* /opt/sophos-av/etc/savd.cfg
* /opt/sophos-av/bin/savdstatus
* /opt/sophos-av/uninstall.sh
* /etc/init.d/sav-protect restart
* /opt/sophos-av/bin/savconfig query EnableOnStart

 1. Erasing    : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 
  1. Verifying  : gcc-4.8.3-3.20.amzn1.noarch                                                                                                                                                             1/1 

1.  Removed:
  * gcc.noarch 0:4.8.3-3.20.amzn1   
  * gcc48-4.8.3-9.111.amzn1
  * gcc48   


- name: package sophos
   unarchive:
      src: https://s3-us-west-1.amazonaws.com/files.cwds.io/tools/sophos-av/sav-linux-free-9.tgz
      dest: /tmp/
      remote_src: True



- name: Install components
  yum: pkg={{item}} state=present
  with_items:
     - gcc-4.8.3-3.20.amzn1.noarch
     - gcc48


- name: run command sophos
  ignore_errors: yes
  shell: >
     /tmp/sophos-av/install.sh --acceptlicense --instdir=/opt/sophos-av --enableOnAccess=true --sophos --update-type=s --update-source-username=FAVL85O4BRAY1 --update-source-password=9ufj7pd6zd1 --AllDistros=0 --Source=sophos: --automatic --enableOnBoot=True


- name: Generate sophos etc template
  template:
    src=savd.cfg
    dest=/opt/sophos-av/etc/savd.cfg
    owner=root
    group=root
    mode=0644


- name: restart sophos
  shell: >
     /etc/initcd.d/sav-protect restart


- name: Enable on start
  shell: >
     /opt/sophos-av/bin/savconfig query EnableOnStart

- name: restart sophos
  shell: >
     /etc/init.d/sav-protect restart


ansible-playbook -i inventories/cocina-trn01/hosts.yml deploy-sophos.yml --vault-password-file ~/.ssh/vault.txt -vvv

The log file is stored here: - /opt/sophos-av/log/savd.log
