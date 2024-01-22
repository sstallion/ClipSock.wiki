## PuTTY

[PuTTY][1] can be configured to forward clipboard data by selecting the
Connection / SSH / Tunnels category in the session settings dialog.

![](./.github/images/PuTTY.png)

> **Note**: The Local ports accept connections from other hosts and Remote ports
> do the same (SSH-2 only) checkboxes should be checked for correct operation.

To add the forwarded port, enter `5494` for the Source port and `127.0.0.1:5494`
for the Destination. Click on the Remote radio button to indicate this is a
remote tunnel and click the Add button.

This should add a corresponding entry to the text area above:
```
R5494   127.0.0.1:5494
```

Finally, click the Apply button or save the session.

## SecureCRT

[SecureCRT][2] can be configured to forward clipboard data by selecting the
Connection / Port Forwarding / Remote/X11 category in the properties dialog.

![](./.github/images/SecureCRT.png)

Enter a descriptive name for the forwarded connection (eg. `ClipSock`), followed
by `5494` for both the Remote and Local ports and click the OK button.

## tmux

Configuring [tmux][3] 3.2 and later is more straightforward than in previous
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
set -s copy-command 'socat - TCP:localhost:5494'
```

Configuring older releases is a little more involved, however the command will
be the same. See the [tmux Wiki][4] for details.

[1]: https://www.chiark.greenend.org.uk/~sgtatham/putty/
[2]: https://www.vandyke.com/products/securecrt/
[3]: https://github.com/tmux/tmux
[4]: https://github.com/tmux/tmux/wiki/Clipboard#how-to-configure---tmux-24-to-31
