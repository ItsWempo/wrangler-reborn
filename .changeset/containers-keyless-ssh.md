---
"wrangler": minor
"@cloudflare/containers-shared": minor
---

Open a shell in a Container with `wrangler containers ssh` without SSH keys or OpenSSH

`wrangler containers ssh <ID>` now connects over the Containers shell connection by default. It no longer needs `authorized_keys` in the Container configuration or a local OpenSSH install. Pass a command after `--` to run it. Wrangler allocates a terminal when stdin and stdout are terminals. Pass `--no-tty` to turn it off:

`wrangler containers ssh <ID> -- ls /`

Wrangler runs the command directly, not through a remote shell. To use shell syntax, run `sh -c`:

`wrangler containers ssh <ID> -- sh -c 'ls / | head'`

Pass `--legacy-openssh` to use the previous connection with OpenSSH and the Container's authorized keys. `--legacy-openssh` is deprecated and will be removed in a future release. The hidden OpenSSH options also select this connection.

OpenSSH `ProxyCommand` setups keep working for port forwarding, SFTP and IDE tools such as VS Code Remote-SSH. With `--stdio`, or when stdin and stdout are both redirected and no command is given, Wrangler proxies SSH traffic to the Container as before. Without OpenSSH options, a command after `--` now runs in the Container, even when both streams are redirected. A `ProxyCommand` that passes arguments after `--` must add `--stdio`.
