# OctoPrint for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[OctoPrint](https://github.com/OctoPrint/OctoPrint) — the
web interface for your 3D printer: upload and manage print
files, monitor and control prints in your browser — for
TerraMaster NAS devices running TOS 7.0+.

Single container, no external database. Packaged from the
official OctoPrint container image,
`octoprint/octoprint:2.0.2`. Settings, users, print files
and plugins are stored in the TOS data folder.

## License

OctoPrint is licensed under the **AGPL-3.0** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

No account is pre-created and no default password is
packaged: a setup wizard creates the administrator account
on first start, so complete it immediately after
installing. The interface is plain HTTP, so use it only on
a trusted LAN and do not expose it beyond the LAN. USB
printers and webcams are not passed through to the
container; the printer must be reachable over the network.
Keep the data folder private and back it up: it contains
your settings, user accounts and print files.
