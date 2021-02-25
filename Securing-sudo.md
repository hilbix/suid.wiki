> **Warning!** Following recipe is at your own risk!

# Securing `sudo`

I have a system which has no more patches, but [`sudo` has some privilege escapation bug involving `sudoedit`](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-3156).  Holy shit!

The problem is, that you cannot easily fix this by deleting `sudoedit` as this is just a softlink to `sudo`.  WTF?!?  
(Removing the softlink does not work as you can create one yourself as ordinary user, and .. it recreates the bug.)

Hence there is only one option:  Remove the SUID flags on `sudo`!  Then `sudo` no more works and you cannot exploit the bug in `sudoedit`.

But then you need some wrapper to call `sudo` with SUID again.  Well, `suid` is exactly this wrapper you need!

1. install `suid` if you do not have already done so
2. `sudo cp /usr/bin/sudo /usr/bin/sudo.orig`
3. `sudo tee /etc/suid.conf.d/sudo.conf <<< 'sudo:::*:C-::suid:/usr/bin/sudo.orig'`
4. As ordinary user run `suid sudo -s` (or whatever command you are allowed to run)
5. If this works, then you can remove the original `sudo`:  
   `suid sudo rm -f /usr/bin/sudo`

This fixes CVE-2021-3156 for systems, which cannot patch `sudo`.

## Drawbacks

- `suid` alters the environment!  The original environment variables get `SUID_` prefixed, also ShellShock prevention is builtin.
  - If this is a problem you need a wrapper script which de-populates the environment
  - Sorry, but there is no option to pass the environment insecurely yet!
- You will not see `sudo` anymore in `pstree` or similar tools.  For some (unknown) reason Linux shows a number (the filedescriptor used to call `fexecve()`) instead of the real exe name.  See #14
  - If this is a problem, you can use a shell wrapper which then execs `sudo`.