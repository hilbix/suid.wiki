# [`socklinger`](https://github.com/hilbix/socklinger) examples

## Secure binding to privileged ports from nonprivileged user

`/etc/suid.conf.d/localhost.conf`:
```
127.0.0.1-23::::T-:/:suid:/usr/local/bin/socklinger:-n-10:127.0.0.1\:443                                                    
```

- `socklinger` is `suid` aware, so it switches back to the nonprivileged user
- `socklinger` does no POSIX option parsing, so no `--` is needed to prevent additional options
- The flag `T` allows to interrupt (the privileged) `socklinger` from the (nonprivileged) terminal
  - Without this flag `socklinger` cannot be stopped nor killed by the nonprivileged user
  - However `T` allows the executed script to possibly attack the terminal via `stdout`, keep that in mind
- `-n-10` limits the possible parallel connections to 10
  - `-n10` would prefork the listeners (improves performance under CygWin, however uses a bit more ressources)

Prepare `linuxid` for the test (is in the `suid` repo):

```
make linuxid
```

In first terminal run

```
suid 127.0.0.1-23 ./linuxid
```

In second terminal run

```
telnet 127.0.0.1
```

You will see something like

```
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
Uid:	1000	1000	1000	1000
Gid:	1000	1000	1000	1000
eugid =       1000       1000
rugid =       1000       1000
seteuid(1000) worked
Connection closed by foreign host.
```

This means the script really executes within the "normal" nonprivileged context
without the ability to gain a higher privilege again.

Read: `socklinger` successfully dropped privileges after binding to the port,
so such a setup should be as secure as it can get (but I do not promise anything!).
