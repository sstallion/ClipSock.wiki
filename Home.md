![](./.github/images/logo.png)

ClipSock is a network accessible clipboard for Windows 10 and 11. It provides
functionality similar to the Windows [cloud-based clipboard][2] for non-Windows
systems. Unlike the cloud-based clipboard, it does not require a Microsoft
account and clipboard contents are not shared with remote hosts.

ClipSock is written in modern C++ with no external dependencies. It uses the
same protocol as [GNU Netcat][3] / [Socat][4], making it ideal for receiving
clipboard data over remote SSH tunnels.

## Pages

- [Configuration](https://github.com/sstallion/ClipSock/wiki/Configuration)

[1]: https://github.com/sstallion/ClipSock
[2]: https://support.microsoft.com/en-us/windows/clipboard-in-windows-c436501e-985d-1c8d-97ea-fe46ddf338c6
[3]: https://netcat.sourceforge.net/
[4]: http://www.dest-unreach.org/socat/
