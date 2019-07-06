### 1. Unable to use tsocks to socksify ssh in Mavericks when connect to ad-hoc wifi network

When ssh from command line with tsocks, it complains that ssh server host name can't be resolved.  

Although `socks5` allows connecting to remote host without resolving to IP address, open ssh client in Mac use `getaddrinfo` to resolve host name to IP address before connecting. The stocked version tsocks did override `getaddrinfo` and `gethostbyname` functions. Such handling also depends on the configuration parameter `tordns_enable` in `tsocks.conf` configuration file. If `tordns_enable` is false, tsocks resolves it by local DNS. If `tordns_enable` is true, tsocks send DNS query command over `socks4A` protocol.

Since current proxy only supports `socks5`, tordns_enable should set as false. In Mavericks, DNS configuration in ad hoc network will be treated as scoped DNS (You can confirm it by running scutil --dns in terminal). 

#### 1.1 Workaround for stock version tsock

- ~Current workaround is to add a file with domain name to /etc/resolver directory.~

- ~eg, you want to ssh://foo.com~

- ~Add a file named "com" to /etc/resolver:~

- ~_**nameserver**  iPhone IP_~

- ~When you ping foo.com, it should resolve host name by DNS server on iPhone. Now you can run tsocks ssh foo.com~

#### 1.2 Update on Nov 08,2013

- The problem is fixed by patching tsocks. Please use [my customized tsocks here.](https://github.com/rickyzhang82/tsocks_dnsdirect)


### 2. Firefox dones't resolve host name

For firefox, you need to go to URL type `about:config`, set flag `network.proxy.socks_remote_dns` is `true`. 

----
### 3. Chrome isn't working via tsocks

I confirmed that tethering works in Mavericks command line, if you provide proxy settings:
`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://192.168.1.3:1080"`

It will uses your socks5 setting, instead of using system wide proxy setting.
