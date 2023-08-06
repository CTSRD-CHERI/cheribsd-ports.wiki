## Merge steps

On a Morello box:

1. Create a branch `merge-<YYMMDD>-<short git hash>` based on `main`.

   * `<short git hash>` is a short Git hash of a revision of the main branch in
     [freebsd/freebsd-ports](/freebsd/freebsd-ports) that you want to merge.

   * `<YYMMDD>` is a date of the above revision.

1. Merge freebsd-ports into the merge branch.

1. Resolve conflicts while documenting them in this page to keep track of them.

1. Check if CheriBSD/CHERI-related patches can be applied after the merge:

   ```
   for _port in $(find -E . -regex '.*/files/.*cheri.*' | sed 's@/files/.*@@' | sort | uniq); do
     sudo make -C "${_port}" -s clean patch BATCH=1 NOCLEANDEPENDS=1
   done
   ```

1. Make sure all ports with patches for CheriABI that haven't been upstreamed
   can be built.

1. Make sure important ports can be built.

On a Poudriere infrastructure host:

1. Build all ports from the merge branch at the Poudriere infrastructure.

1. Compare the list of newly built packages with a list of previously built
   packages.

1. Make sure the new package repository isn't missing any important packages.

1. Upload the new package repository to pkg.CheriBSD.org into a separate
   directory.

1. Make sure that important packages can be installed using package managers on
   a Morello box and they successfully run.

1. Merge the merge branch into `main`.

1. Update pkg.CheriBSD.org to point to the new package repository.

## Important ports

### CheriABI and hybrid ABI

- `databases/sqlite3`

- `devel/git`

- `devel/gmake`

- `devel/pkgconf`

- `editors/nano`

- `lang/perl5.32`

- `lang/tcl86`

- `net/rsync`

- `ports-mgmt/pkg`

- `security/sudo`

- `shells/bash`

- `sysutils/tmux`

### Hybrid ABI

- `devel/gdb-cheri`

- `devel/llvm-base`

- `devel/meson`

- `devel/ninja`

- `editors/vim`

- `lang/python3`

- `security/gnupg`

- `www/chromium`

## Merge history

### merge-220923-7d2af59

Patches needed to be rebased:

None.

Ports needed to be fixed:

None.

### merge-220909-b1c21e7

Patches needed to be rebased:

None.

Ports needed to be fixed:

None.

### merge-220826-7861d77

Patches needed to be rebased:

None.

Ports needed to be fixed:

* `net/rsync`

  * Needs to be a separate port from rsync adapted to CheriABI.

  * A new port `net/rsync31` should be created instead.

### merge-220811-f515b0e

Patches needed to be rebased:

* `databases/sqlite3` - 3.39.0,1

* `ports-mgmt/pkg` - 1.18.4

* `print/harfbuzz` - 5.1.0

* `sysutils/tmux` - 3.3a

Ports needed to be fixed:

* `math/mpdecimal`

  * Needs to use `CC` for `LD` also in case of Clang.
