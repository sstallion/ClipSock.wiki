## SSH Clients

### OpenSSH for Windows

To configure the [Windows OpenSSH][1] client, a `Host` entry should be added to
`%USERPROFILE%\.ssh\config` with a `RemoteForward` declaration to forward
packets from port 5494 on the remote host to ClipSock over the secure channel:
```
Host host.example.com
    RemoteForward 127.0.0.1:5494 127.0.0.1:5494
```

### PuTTY

[PuTTY][2] can be configured to forward clipboard data by selecting the
Connection / SSH / Tunnels category in the session settings dialog.

![](./.github/images/PuTTY.png)

> [!TIP]
> The Local ports accept connections from other hosts and Remote ports do the
> same (SSH-2 only) checkboxes should be checked for correct operation.

To add the forwarded port, enter `5494` for the Source port and `127.0.0.1:5494`
for the Destination. Click on the Remote radio button to indicate this is a
remote tunnel and click the Add button.

This should add a corresponding entry to the text area above:
```
R5494   127.0.0.1:5494
```

Click the Apply button or save the session.

### SecureCRT

[SecureCRT][3] can be configured to forward clipboard data by selecting the
Connection / Port Forwarding / Remote/X11 category in the properties dialog.

![](./.github/images/SecureCRT.png)

Enter a descriptive name for the forwarded connection (eg. `ClipSock`), followed
by `5494` for both the Remote and Local ports and click the OK button.

## Terminal Multiplexers

### Shell Access

SSH into the remote host using one of the above clients and create a shell alias
to read from standard input using either GNU Netcat or Socat:
```
$ alias clip="nc -N 127.0.0.1 5494"       # GNU Netcat
$ alias clip="socat - TCP:127.0.0.1:5494" # Socat
```

> [!TIP]
> The above example assumes a Bourne-style shell. See vendor documentation to
> create an alias if using a different shell.

To verify ClipSock is working over the secure channel, issue:
```
$ echo -n "Hello, World!" | clip
```

Press the **Windows logo key + V** to view your clipboard history, which should
now contain the phrase `Hello, World!`.

### tmux

Configuring [tmux][4] 3.2 and later is more straightforward than in previous
releases. The `copy-command` option can be used to set a command to pipe to for
all key bindings rather than having emacs- or vi-specific bindings as in
previous releases.

To pipe to ClipSock over a remote SSH tunnel using GNU Netcat, add the following
to `~/.tmux.conf`:
```
set -s copy-command 'nc -N 127.0.0.1 5494'
```

If Socat is preferred, add the following command instead:
```
set -s copy-command 'socat - TCP:127.0.0.1:5494'
```

Configuring older releases is a little more involved, however the command will
be the same. See the [tmux Wiki][5] for details.

[1]: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_overview
[2]: https://www.chiark.greenend.org.uk/~sgtatham/putty/
[3]: https://www.vandyke.com/products/securecrt/
[4]: https://github.com/tmux/tmux
[5]: https://github.com/tmux/tmux/wiki/Clipboard#how-to-configure---tmux-24-to-31
