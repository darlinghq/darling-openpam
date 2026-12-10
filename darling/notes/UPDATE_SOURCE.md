# Notes

The tree is Apple's OpenPAM as published at
https://github.com/apple-oss-distributions/OpenPAM, unmodified, plus the four paths
Darling adds: `CMakeLists.txt`, `README.md`, `.gitmodules` and `darling/`. Everything
else — `openpam/`, `compat/`, `pam.d/`, `OpenPAM.plist`, `openpam.xcodeproj/` — is
Apple's, byte for byte.

## What "OpenPAM version" means here

Apple's tags are the macOS `libpam` version numbers, not OpenPAM releases. The imported
source is OpenPAM "Hydrangea": `openpam/include/security/openpam_version.h` reads
`OPENPAM_VERSION 20071221` / `OPENPAM_RELEASE "Hydrangea"`, and `OpenPAM.plist` records
the import (`openpam-20071221.tar.gz`, 2008-03-17, SHA1 `43d41fa4…`). Every later Apple
tag is that tree plus Apple's own changes.

The OpenPAM project itself (https://git.des.dev/openpam, mirror
https://github.com/therealkenc/openpam) is **not** a drop-in replacement: since 2007 it
has moved every source into `lib/libpam/`, added `openpam_check_owner_perms`,
`openpam_features`, `openpam_asprintf`, new error codes and a different build system.
Updating to it would be a re-import, and Darling needs Apple's ABI on top of OpenPAM in
any case (`compat/pam_shim.c`, the `PAM_APPLE_*` error codes, the `CS_*` code-signing
policy). So updates are Apple release-to-release diffs.

The current tree is **OpenPAM-35** (`4109ed3e`, 2025-10-04).

## What Darling adds

* `CMakeLists.txt` builds `libpam.2` (`/usr/lib/libpam.2.dylib`), `libpam.1`
  (`compat/pam_shim.c`, the pre-Lion ABI shim), `pam_deny.so.2` and `pam_permit.so.2`,
  installs them and `pam.d/` under `libexec/darling/usr/lib` and
  `libexec/darling/private/etc`, and recurses into `darling/submodules/pam_modules`.
  Its source list mirrors the `PBXSourcesBuildPhase` entries of
  `openpam.xcodeproj/project.pbxproj` for the four targets (45 files, currently the same
  set) — when a new Apple release adds a source, it has to be added here too, otherwise
  the exported symbol set drifts from macOS. `openpam/lib/openpam_apple_chains.c`
  (new in OpenPAM-29.60.2) is the most recent example.
* `darling/submodules/pam_modules` is the PAM modules submodule
  (`darlinghq/darling-pam_modules`).
* `__APPLE_MDM_SUPPORT__` (defined by Apple's project file from OpenPAM-33 on) is
  deliberately **not** defined in the CMake build: the paths it adds
  (`/private/var/db/ManagedConfigurationFiles/com.apple.pam/…`) do not exist in a
  Darling root, so leaving it undefined keeps the policy search path exactly as it was.
* `openpam/include/security/*.h` is the guest header set — Darling's SDK exposes it as
  `<security/pam_appl.h>`, `<security/pam_constants.h>`, … — so changes to those headers
  change the API that guest programs compile against, and `pam_constants.h` is user
  visible, not internal.

## OpenPAM-35 (2025-10-04)

`openpam/lib/openpam_configure.c`: `/usr/share/pam.d/` appended to
`openpam_policy_path[]`. Portable; a Darling root keeps its policies in
`/private/etc/pam.d` unless a distribution package installs under `/usr/share`.

## OpenPAM-34 (2024-09-24)

`openpam/include/security/pam_constants.h`: `PAM_APPLE_KEK_ERROR` (1026) and
`PAM_APPLE_WRONG_CARD` (1027); `PAM_APPLE_NUM_ERRORS` follows from the new
`PAM_APPLE_MAX_ERROR`. Guest-visible (see above).

## OpenPAM-33 (2023-09-21)

MDM policy paths, behind `#ifdef __APPLE_MDM_SUPPORT__`
(`/private/var/db/ManagedConfigurationFiles/com.apple.pam/etc/pam.d/` and
`…/pam.conf`, searched before `/etc/pam.d`); `OpenPAM.plist` records "Added MDM
support."; the Xcode project defines the macro for the `pam.2` target. Inert here.

## OpenPAM-29.60.2 (2022-10-27) — the release that changes behaviour

* `openpam/lib/openpam_dynamic.c`: module loading now reports *why* it failed through
  `errno` — `ENOTRECOVERABLE` when the process is `CS_INSTALLER` (an installer may not
  clear library validation, `rdar://99454346`), `ECANCELED` when LV was already off,
  `ENOTSUP` when `csops(CS_OPS_CLEAR_LV)` fails, `EINVAL` when re-enabling LV fails, `0`
  on success. The unversioned-module retry and the search-path loop stop on
  `ENOTRECOVERABLE` instead of masking it, and the `CS_OPS_CLEAR_LV` failure is logged
  at `ERROR` rather than `LIBDEBUG`.
* `openpam/lib/openpam_configure.c`, `openpam/lib/openpam_impl.h`:
  `openpam_read_chain()` split into `openpam_read_chain_from_filehandle()` (consumes an
  open `FILE *`) and `openpam_read_chain_from_path()`; the "empty facility ⇒
  `required pam_deny.so`" tail extracted as `openpam_configure_default()`.
* `openpam/lib/openpam_apple_chains.c` (new): the 22 stock macOS chains
  (`authorization*`, `checkpw`, `cups`, `login*`, `other`, `passwd`, `screensaver*`,
  `smbd`, `sshd`, `su`, `sudo`) as string literals, parsed through `fmemopen()`, plus
  `openpam_configure_apple()`.
* `openpam/lib/pam_start.c`: when `openpam_configure()` fails with `PAM_SYSTEM_ERR` and
  `errno == ENOTRECOVERABLE` while `csops(CS_OPS_STATUS)` reports `CS_INSTALLER`,
  `pam_start()` retries with the built-in chains above (`rdar://99495325`).

All of this acts on the code-signing flags Darling already emulates: darlingserver's
`CodeSigning::clearableFlags()` includes `CS_INSTALLER`, `libraryValidationFlags()` is
`CS_REQUIRE_LV | CS_FORCED_LV`, and `csops.c` implements `CS_OPS_STATUS`,
`CS_OPS_SET_STATUS`, `CS_OPS_CLEARINSTALLER` and `CS_OPS_CLEAR_LV` on top of them.
`fmemopen()` comes from darling-Libc.

## Updating the sources

```bash
git clone https://github.com/apple-oss-distributions/OpenPAM /tmp/apple-openpam

# the tag the tree is at today is in README.md and at the top of this file
git -C /tmp/apple-openpam diff OpenPAM-<old> OpenPAM-<new> | git apply

# then, in this repository:
#   * add any new openpam/lib/*.c to CMakeLists.txt — compare with the
#     PBXSourcesBuildPhase entries of openpam.xcodeproj/project.pbxproj
#   * update README.md and this file with the new tag
git -C /tmp/apple-openpam diff OpenPAM-<old> OpenPAM-<new> --stat
```

`git diff -r` of this tree against `/tmp/apple-openpam` checked out at the new tag must
report only `CMakeLists.txt`, `README.md`, `.gitmodules` and `darling/`.
