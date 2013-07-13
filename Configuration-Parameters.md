This page tries to explain the various configuration parameters of FlowVisor.
1. **api_webserver_port:** The port number at which FlowVisor listens to the xml api requests.
2. **api_jetty_webserver_port:** The port number at which FlowVisor listens to the JSON api requests.
3. **db_version:** Database Version.
4. **host:** Hostname on which FlowVisor is running.
5. **log_ident:** This is the identifier which should appear in every trace file- the name (say 'flowvisor') which should come after the date, but due to some log4j issue is not working presently. (But in any case we are planning to shift from log4j to slf4j for logging).
6. **checkpointing:** Regenerates the config.xml file. It was relevant earlier when there was no FlowVisor DB.
7. **listen_port:** The port on which FlowVisor listens from the switch.
8. **logging:** It tells about the log level enabled in FlowVisor.
9. **run_topology_server:** Indicates whether the internal topology controller of FlowVisor is running or not.
10. **log_facility:** It is the priority/level of the log for syslog. Usually set to 'LOG_LOCAL_7', meaning a detailed error message with the priority set to DEBUG.
11. **version:** FlowVisor version number.
12. **config_name:** This parameter was present to switch between configuration files. Has no effect as of now.
13. **default_flood_perm:** The flood permissions for the LLDP packets to go to a particular slice, which is 'fvadmin' slice by default where no flooding(basically nothing) happens.
14.**track_flows:** It maps who pushed which flowmod.
15.**stats_desc_hack:** 