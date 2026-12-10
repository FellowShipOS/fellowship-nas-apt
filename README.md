# FellowshipNAS apt repository

Signed apt repository for FellowshipNAS updates, served by GitHub Pages at
<https://fellowshipos.github.io/fellowship-nas-apt/>.

The same signed feed is also served at the original
<https://slackerchris.github.io/fellowship-nas-apt/>, and every release is
pushed to both, so a machine that has not moved to the organization's address
yet still updates. NAS 0.5.0 moves installed machines over; the old address
stays up until it is retired.

An installed FellowshipNAS adds this source with the public key shipped in
its image (`/usr/share/keyrings/fellowship-nas.asc`), so Settings → Updates
can install FellowshipNAS fixes alongside Debian's:

```
deb [signed-by=/usr/share/keyrings/fellowship-nas.asc] https://fellowshipos.github.io/fellowship-nas-apt trixie main
```

The repository is published by `publish-apt.sh` in the FellowshipNAS source
repository, which signs `Release` with the FellowshipNAS Updates key held
offline on the owner's machine. Only the signed repository is pushed here;
the private key never leaves that machine.
