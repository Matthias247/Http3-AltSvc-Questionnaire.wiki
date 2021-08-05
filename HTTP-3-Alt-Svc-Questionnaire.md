# HTTP/3 Alt-Svc Questionnaire


The goal of this questionnaire is to retrieve and document information around how Alt-Svc is implemented in HTTP/3 clients (e.g. browsers).
The exact implementation of Alt-Svc matters a lot for service providers where a HTTP/3 Alt-Svc implementation is not always available.

For example

* DNS queries for the service are delegated to multiple CDNs, where some CDNs offer HTTP/3 support and others do not or where the support HTTP/3 or QUIC version between CDNs differs
* the service might offer HTTP/3 at some physical locations, but not at other locations

Those setups might lead to invalid entries in the Alt-Svc cache, and we would like to get a better understand how those are handled.

The questionnaire is structured in a way where most likely behaviors are documented, and client/browser implementations can simply add a “Y” or “N” into the respective column to indicate whether they implement the described behavior. In case no behavior applies, a description of the actual behavior in a separate row is welcomed.

The answers to this questionnaire should focus on the default settings of a client. Developer settings that for example could allow to always use HTTP/3 against for a given domain are out of scope.

References to public code which could be helpful to explain the detailed behavior can be added if deemed useful.

### Alt-Svc requirement:

Whether a client actually requires Alt-Svc information to perform a HTTP/3 connection attempt

|	|Chrome	|Firefox	|Safari	|Edge	|
|---	|---	|---	|---	|---	|
|the browser requires "Alt-Svc: h3" to be cached in order to perform a HTTP/3 connection attempt	|	|	|	|	|
|the browser will try to perform HTTP/3 connection attempts without having Alt-Svc information	|	|	|	|	|
|other (describe)	|	|	|	|	|

### Behavior on receiving the initial Alt-Svc information:

Assuming a client creates an initial connection using HTTP/2, and it retrieves a HTTP/3 Alt-Svc header, the browser will

|	|Chrome	|Firefox	|Safari	|Edge	|
|---	|---	|---	|---	|---	|
|keep utilizing the HTTP/2 connection, and only create a new HTTP/3 connection if the HTTP/2 connection times out or errrors or the next browser session	|	|	|	|	|
|immediately create an additional HTTP/3 connection, and use that for requests as soon as the handshake completes	|	|	|	|	|
|other (describe)	|	|	|	|	|

### HTTP/3 connection establishment

Assuming a client has “Alt-Svc: h3” cached:

|	|Chrome	|Firefox	|Safari	|Edge	|
|---	|---	|---	|---	|---	|
|the next connection attempt will only use HTTP/3. Only on a failure a connection attempt using TCP (for HTTP/1.1 or HTTP/2) is performed.	|	|	|	|	|
|HTTP/3 is preferred and given a head-start. If the connection attempt does not succeed in N time, a concurrent TCP connection is started and the first successful connection will be used for requests. If true, please specify the amount of time.	|	|	|	|	|
|A HTTP/3 connection attempt is always raced with a TCP connection attempt. Whichever connection attempt finishes first is used for the follow-up request	|	|	|	|	|
|In case connections on multiple protocols are raced and the TCP connection wins the race, the HTTP/3 connect is cancelled	|	|	|	|	|
|In case connections on multiple protocols are raced and the TCP connection wins the race, the HTTP/3 connection attempt proceeds. Once the HTTP/3 connection becomes ready, it will be preferred for additional requests, and the TCP connection can shut down.	|	|	|	|	|
|other (describe)	|	|	|	|	|

### Alt-Svc cache behavior

|	|Chrome	|Firefox	|Safari	|Edge	|
|---	|---	|---	|---	|---	|
|The Alt-Svc cache entries are dropped in case the devices network source address changes - e.g. through a transition from wifi to mobile	|	|	|	|	|
|The max-age information that is retrieved from the service is used as it.	|	|	|	|	|
|The max-age information that is retrieved from the service is bounded or ignored (to which value?)	|	|	|	|	|
|Alt-Svc information is stored by authority only and ignores the IP addresses from which the Alt-Svc entry was received.	|	|	|	|	|
|Alt-Svc information is stored by authority and host IP. HTTP/3 Alt-Svc information will only be used if the DNS query on the next connection attempt yields the same IP addrress.	|	|	|	|	|
|"Alt-Svc: clear" will remove all Alt-Svc information for a given authority	|	|	|	|	|
|Alt-Svc validity duration is impacted by the value of the `Age` cache header 	|	|	|	|	|
|Alt-Svc cache content is persisted between client and device restarts	|	|	|	|	|
|The `persist` flag influences whether Alt-Svc information is cached across client and device restarts	|	|	|	|	|
|other (describe)	|	|	|	|	|

### Broken Alt-Svc

If a client has an Alt-Svc entry which indicates a service supports HTTP/3 and the connection attempt fails

|	|Chrome	|Firefox	|Safari	|Edge	|
|---	|---	|---	|---	|---	|
|the entry will be marked as broken and no further HTTP/3 connection attempts will be performed for some time (please add the time)	|	|	|	|	|
|the "broken" marker will be removed once a service receives "Alt-Svc: h3" again from the service while performing a HTTP/1 or /2 request	|	|	|	|	|
|the "broken" marker will be removed once a service receives "Alt-Svc: clear" from the service while performing a HTTP/1 or /2 request	|	|	|	|	|
|the "broken" marker will be removed once the Alt-Svc "max-age" time expires. max-age in the cache entry **will not be** prolongued while the service receives additional "Alt-Svc: h3" headers from the service using HTTP/1 or /2.	|	|	|	|	|
|the "broken" marker will be removed once the Alt-Svc "max-age" time expires. max-age in the cache entry **will be** prolongued while the service receives additional "Alt-Svc: h3" headers from the service using HTTP/1 or /2.	|	|	|	|	|
|the "broken" marker will be removed if the clients local IP address changes (e.g. due to a wifi -> mobile switch)	|	|	|	|	|
|in case the "broken" marker or Alt-Svc is stored independently for each source IP address, switching back to an older IP where Alt-Svc was marked as broken will again assume the "broken" state	|	|	|	|	|
|other (describe)	|	|	|	|	|


