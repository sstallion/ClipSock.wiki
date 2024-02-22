![](./.github/images/logo.png)

ClipSock is a network accessible clipboard for Windows 10 and 11. It provides
functionality similar to the Windows [cloud-based clipboard][1] for non-Windows
systems. Unlike the cloud-based clipboard, it does not require a Microsoft
account and clipboard contents are not shared with remote hosts.

ClipSock is written in modern C++ with no external dependencies. It uses the
same protocol as [GNU Netcat][2] / [Socat][3], making it ideal for receiving
clipboard data over remote SSH tunnels.

[1]: https://support.microsoft.com/en-us/windows/clipboard-in-windows-c436501e-985d-1c8d-97ea-fe46ddf338c6
[2]: https://netcat.sourceforge.net/
[3]: http://www.dest-unreach.org/socat/
