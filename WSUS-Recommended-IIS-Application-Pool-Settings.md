# WSUS IIS Configuration Settings

## IIS WSUS Application Pool Configuration
[Introduction to ApplicationHost.config](https://docs.microsoft.com/en-us/iis/get-started/planning-your-iis-architecture/introduction-to-applicationhostconfig)

**Location**

`%windir%\system32\inetsrv\config\applicationHost.config`

### Private Memory Limit (KB)

**Description**

`Maximum amount of private memory (in KB) a worker process can consume before causing the application pool to recycle. A value of 0 means there is no limit.`

**Explanation**

When a Windows client computer connects to the WSUS server, they initiate a IIS session using the WsusPool application pool. This often can exceed the default maximum memory limits, which causes the application pool to restart, making the client to repeatedly try and fail to report its update status to WSUS.

**Location**
```
<system.applicationHost>
  <add name="WsusPool">
    <applicationPools><periodicRestart privateMemory="0" />
```

**Recommended Value**: 0

### RecyclingMemory

`Maximum amount of virtual memory (in KB) a worker process can consume before causing the application pool to recycle. 
A value of 0 means there is no limit.`

When a Windows client computer connects to the WSUS server, it initiates an IIS session using the WsusPool application pool. This can often exceed the default maximum memory limits, which causes the application pool to restart, making the client repeatedly try and fail to report its update status to WSUS.

**Location**
```
<system.applicationHost>
  <add name="WsusPool">
    <applicationPools><periodicRestart memory="0" />
```

### Queue Length

**Description**
`Maximum number of requests that HTTP.sys will queue for the application pool. When the queue is full, new requests receive a 503 "Service Unavailable" response.`


**Explanation**


**Location**
```

```

**Recommended Value**: 25000

### Rapid-Fail Protection: "Service Unavailable" Response

**Description**
`If set to HttpLevel and the application pool is stopped, HTTP.sys will return an HTTP 503 error. If set to TcpLevel, HTTP.sys will reset the connection.`

**Explanation**


**Location**
```

```

**Recommended Value**: TcpLevel

### Limit Interval (minutes)

**Description**
`Specifies the reset period (in minutes) for CPU monitoring and throttling limits on the application pool.
When the number of minutes elapsed since the last process accounting reset equals the number specified by 
this property, IIS will reset the CPU timers for both the logging and limit intervals. Setting the value 
of this property to 0 disables CPU monitoring.`

**Explanation**

**Location**
```

```

**Recommended Value**: 15


## WSUS Administration Client Web Services Config
**Location**
```
C:\Program Files\Update Services\WebServices\ClientWebServices\Web.config
```

### Execution Time-out (seconds)

https://docs.microsoft.com/en-us/dotnet/api/system.web.configuration.httpruntimesection.executiontimeout?view=netframework-4.8

```
<configuration>
  <system.web>
    <httpRuntime executionTimeout="7200" />
```

### Maximum Request Length (seconds)

https://docs.microsoft.com/en-us/dotnet/api/system.web.configuration.httpruntimesection.executiontimeout?view=netframework-4.8

```
<configuration>
  <system.web>
    <httpRuntime executionTimeout="7200" />
```

maxRequestLength="204800

    ClientMaxRequestLength   = 204800
    ClientExecutionTimeout   = 7200
	
	
	
# References

[https://docs.microsoft.com/en-us/sharepoint/technical-reference/application-pools-recycle-when-memory-limits-are-exceeded](Application pools recycle when memory limits are exceeded (SharePoint Server))