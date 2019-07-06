### 1. Unable to use tsocks to socksify ssh in Mavericks, when using ad hoc network to connect to iPhone

ssh complaint that ssh server host name can't be resolved. In one word, the problem should blame on Mavericks DNS configuration. 

Although socks5 allows connecting to remote host without resolving to IP address, ssh client in Mac use `getaddrinfo` to resolve host name to IP address before connecting. tsocks did override `getaddrinfo` and `gethostbyname` functions. But such handling depends on configuration parameter `tordns_enable` in `tsocks.conf`. If `tordns_enable` is false, tsocks resolve it by local DNS configuration. If `tordns_enable` is true, tsocks send DNS resolve command over socks4A protocol.

Since current proxy only supports socks5, tordns_enable should set as false. In Mavericks, DNS configuration under ad hoc network will be treated as scoped DNS (You can confirm it by running scutil --dns in terminal). 

----
Current workaround is to add a file with domain name to /etc/resolver directory.

eg, you want to ssh://foo.com

Add a file named "com" to /etc/resolver:

_**nameserver**  iPhone IP_

When you ping foo.com, it should resolve host name by DNS server on iPhone. Now you can run tsocks ssh foo.com

----
Update on Nov 08,2013
The problem is fixed by patching tsocks. Please use [my customized tsocks here.](https://github.com/rickyzhang82/tsocks_dnsdirect)


### 2. Firefox dones't resolve host name

For firefox, you need to go to URL type "about:config", set flag network.proxy.socks_remote_dns is true. It should resolve your DNS problem in firefox. Socks5 protocol allow connects with host name.

----
### 3. Chrome isn't working via tsocks

Chrome may not use POSIX socket C API. Thus, tsocks Chrome in command line did not work. 

However, I confirm that tethering works in Mavericks command line, if you provide proxy settings:
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://192.168.1.3:1080" 

It will uses your socks5 setting, instead of using system wide proxy setting.

----
### 4. http proxy for iPad
In iPad Wifi setting, enter the URL of HTTP proxy pac file hosted on iPhone to http://[your_iphone_ip]:8080/socks.pac