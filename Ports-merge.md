## Merge steps

1. Create a branch `merge-<YYMMDD>-<short git hash>` based on `main`;
   * `<short git hash>` is a short Git hash of a revision of the main branch in [freebsd/freebsd-ports](/freebsd/freebsd-ports) that you want to merge;
   * `<YYMMDD>` is a date of the above revision.
2. Merge freebsd-ports into the merge branch;
3. Resolve conflicts and accept newer port versions;
4. Downgrade ports, if the merge upgraded them:
   * `net/rsync`.
5. Do post-merge tests;
6. Build all ports from the merge branch at the Poudriere infrastructure;
7. Compare the list of newly built packages with a list of previously built packages;
8. Make sure the new package repository isn't missing any important packages;
9. Upload the new package repository to pkg.CheriBSD.org into a separate directory;
10. Make sure that important packages can be installed using package managers on a Morello box and they successfully run;
11. Merge the merge branch into `main`;
12. Update pkg.CheriBSD.org to point to the new package repository.

## Post-merge tests

1. Check if CheriBSD/CHERI-related patches can be applied after the merge:
   ```
   for _port in $(find -E . -regex '.*/files/.*cheri.*' | sed 's@/files/.*@@' | sort | uniq); do
     sudo make -C "${_port}" -s clean patch BATCH=1 NOCLEANDEPENDS=1
   done
   ```
2. Make sure all ports with patches for CheriABI that haven't been upstreamed can be built;
3. Make sure important ports can be built and run.

## Important ports

### CheriABI and hybrid ABI

- `databases/sqlite3`;
- `devel/git`;
- `devel/gmake`;
- `devel/pkgconf`;
- `editors/nano`;
- `lang/perl5.32`;
- `lang/tcl86`;
- `net/rsync`;
- `ports-mgmt/pkg`;
- `security/sudo`;
- `shells/bash`;
- `sysutils/tmux`.

### Hybrid ABI

- `devel/gdb-cheri`;
- `devel/llvm-base`;
- `devel/meson`;
- `devel/ninja`;
- `editors/vim`;
- `lang/python3`;
- `security/gnupg`;
- `www/chromium` (expected to fail in run time).

## Merge history

### merge-220826-7861d77

Patches needed to be rebased:

None.

Ports needed to be fixed:

* `net/rsync` needs to be a separate port from rsync adapted to CheriABI. A new port `net/rsync31` should be created instead.

### merge-220811-f515b0e

Patches needed to be rebased:
* `databases/sqlite3` - 3.39.0,1;
* `ports-mgmt/pkg` - 1.18.4;
* `print/harfbuzz` - 5.1.0;
* `sysutils/tmux` - 3.3a.

Ports needed to be fixed:
* `math/mpdecimal` needs to use `CC` for `LD` also in case of Clang.