# linux-mbp

Reproducible Arch Linux kernel packaging for the MacBookPro11,5. The repository
tracks Arch's official `linux` package, applies a small reviewed patch series,
and builds a separately named package with GitHub Actions.

The current package identity remains `linux-mbp-suspend` so an update preserves
the existing rEFInd and mkinitcpio recovery setup. The repository's broader
`linux-mbp` name allows additional MacBook-specific fixes to be reviewed here
without implying that every patch is limited to suspend.

## Patch series

The 7.3.10 update retains one local patch,
`mtrr-expedite-cache-init-on-resume.patch`, for early MTRR restoration during
slow secondary CPU bring-up after S3. Original submission by Chris Paulson-Ellis:
<https://www.spinics.net/lists/kernel/msg6037880.html>.

The original switcheroo-OFF suspend guard is now part of upstream Linux, in
[eadb85cca111](https://github.com/torvalds/linux/commit/eadb85cca111152bd334b861fb53747ab851d13a),
and its duplicate local patch has been removed. The local UVD status-register patch is superseded by upstream
[800ea86e83e1](https://github.com/torvalds/linux/commit/800ea86e83e137395eba54103e5c459c2bc9965f),
backported as [123e1d47db26](https://github.com/gregkh/linux/commit/123e1d47db26da2387c8ec0e0083a21656ac8195).
Upstream checks for a nonzero firmware key-selection register to avoid repeating
validation. Linux 7.3 also includes both GFX6 ring backports, so their local
copies have been removed. The unsuccessful default-off S3 reset diagnostic has
been retired. Its previous source is available in commit `4be50ac`.

The 7.3.10 update includes the Apple SI VRAM-at-zero fix from Linux 7.3.4.
Both Intel and dedicated AMD boot passed hardware testing, including one
dedicated-AMD deep-S3 resume. See the [validation results](#7310-validation)
below.

## CI build

Every push, pull request, tag, and manual dispatch runs
`.github/workflows/build.yml`. The workflow:

- reclaims unused SDK space on GitHub's disposable Ubuntu runner;
- starts a clean official `archlinux:base-devel` container;
- imports the PGP keys shipped by Arch's package repository;
- verifies the signed kernel and Arch patchset plus every checksum;
- runs an unprivileged `makepkg` build inside the container;
- uploads the package and `SHA256SUMS` for seven days.

GitHub's standard runner starts with limited free disk. The workflow requires
25 GiB after its explicit cleanup and fails before compilation if that cannot be
provided. All destructive cleanup commands target only the ephemeral runner.

Download an artifact from the successful workflow run and verify it before
installation:

```bash
sha256sum -c SHA256SUMS
pacman -Qip ./linux-mbp-suspend-*.pkg.tar.zst
```

## Local build

Install the additional dependencies and build without root privileges:

```bash
sudo pacman -S --needed bc pahole rust rust-bindgen rust-src
./build-test-kernel
```

The helper uses a temporary GnuPG home, verifies upstream signatures and all
checksums, refuses to start below 25 GiB free, and defaults to six parallel
jobs. Set `MBP_KERNEL_JOBS=4`, for example, to change the local parallelism.

## Installation safety

This package can install alongside Arch's stock `linux` package because it does
not conflict with or replace it. A validated machine may instead use this
package as its only installed kernel, with Intel and AMD boot modes pointing
to the same custom kernel and matched initramfs.

Before installing, preserve the currently installed custom-kernel package,
kernel, initramfs and boot configuration as a verified rollback set. This is an
upgrade of the existing custom package. Verify the package metadata and
available `/boot` space:

```bash
pacman -Qip ./linux-mbp-suspend-*.pkg.tar.zst
pacman -Q linux-mbp-suspend
df -B1 /boot
```

The target MacBook normally mounts `/boot` read-write. Do not enable a
fallback image on its space-constrained ESP. Install only after confirming at
least 80,000,000 bytes are free. If `/boot` is read-only, remount it writable
for installation and restore its previous mount mode afterward.

```bash
sudo pacman -U ./linux-mbp-suspend-*.pkg.tar.zst
pacman -Q linux-mbp-suspend
ls -lh /boot/vmlinuz-linux-mbp-suspend \
  /boot/initramfs-linux-mbp-suspend.img
cat /etc/mkinitcpio.d/linux-mbp-suspend.preset
sync
```

Do not reboot if package installation or initramfs generation fails. Repair or
reinstall the custom package while the running kernel and userspace remain
available.

## Runtime acceptance test

After booting the custom kernel, confirm its identity and the intended boot
arguments before touching the discrete GPU:

```bash
uname -r
cat /proc/cmdline
```

Select Intel in firmware, keep Hyprland routed to Intel, leave AMD
`power/control` set to `on`, and switch the AMD GPU off through the already
validated vgaswitcheroo path. The required state is:

```text
0:IGD:+:Pwr:0000:00:02.0
1:DIS: :Off:0000:01:00.0
2:DIS-Audio: :DynOff:0000:01:00.1
```

For the first lid-only deep-S3 cycle, record both the physical lid-open to
visible-content time and raw kernel-ring timestamps. Expected evidence for the
new patch is:

- `mtrr: your CPUs had unexpected MTRR settings on resume` when firmware
  changed the boot CPU's MTRRs;
- secondary CPU bring-up falling from several seconds toward milliseconds;
- no amdgpu PCI reset failure, suspend callback `-22`, or s2idle fallback.

## Tracking Arch updates

The package is pinned to the version, Arch patchset, configuration, checksums,
and signing keys in Arch's official packaging repository:
<https://gitlab.archlinux.org/archlinux/packaging/packages/linux>.

For each update:

1. Review the new official `PKGBUILD` and configuration changes.
2. Copy the official version, source checksums, configuration, and any signing
   key updates into this repository.
3. Keep the custom package name and append the retained local patches after
   Arch's patchset in `source`.
4. Run `makepkg --verifysource` and verify all retained patches apply with zero
   fuzz.
5. Push a branch and let CI compile it before merging or installing anything.

An upstream kernel update is intentionally not installed automatically. A
patch conflict should stop CI and require review rather than silently changing
the target code.

`scripts/check-arch-update` compares `ARCH_PACKAGING_COMMIT` with the official
packaging repository. A scheduled read-only check runs weekly and opens one
GitHub issue when review is needed; it never rewrites packaging or publishes a
kernel automatically.

## AMD resume candidates and observed results

The earlier local UVD correction is superseded as described above. Revision
7.2.3.arch1-2 completed one successful dedicated-AMD s2idle cycle, but deep S3
failed the gfx ring test with -110. That comparison also changed the base kernel
from 7.1.11 to 7.2.3 and does not isolate the UVD patch as the sole cause.

Revision 7.2.3.arch1-3 added the default-off, exact-hardware diagnostic parameter
`amdgpu.mbp_skip_s3_reset`. A deep-S3 test confirmed the bypass marker, but the
GPU still failed the gfx ring test after low-level resume. The parameter has
been removed from the 7.3.10 patch series.

## Upstream GFX6 ring initialization candidate

Revision 7.2.3.arch1-4 keeps the same 7.2.3 base and existing patches, and adds:

1. [Initialize compute rings before CP start](https://github.com/torvalds/linux/commit/c9ddc90f91597ba06c9fcbbfd34f62d4b9b524d0).
   Initialize all three rings before enabling the shared command processor.
2. [Clean up rings during reset](https://github.com/torvalds/linux/commit/5e996008db32112bbf25aba39ea43cd162f4c139).
   Clear stale commands and initialize CPU and hardware ring pointers.

Both upstream patches affect the same initialization path that fails during
S3 resume. They were developed for reset support; they are not confirmed fixes
for MacBook S3. Both apply to the exact upstream 7.2.3 source with zero fuzz.
Compilation and complete source validation run on GitHub Actions.

The subsequent revision-4 deep-S3 test failed, with no persisted evidence
identifying the failure stage.

## 7.3.10 update

`update/7.3.10` starts at installed-source commit
`4be50ac0faf71a2b38c956e68589e7f2b51fa60f`. It tracks official Arch packaging
commit `2f2a49f2b5762d11eab59897d2dc487a53bf70d0` for `7.3.10.arch1-1`,
retaining the single `linux-mbp-suspend` package and its existing build scope.
Patch application rejects fuzz and reversed/already-applied patches. The
expected release is `7.3.10-arch1-1-mbp-suspend`.

The key AMD changes are available in the upstream kernel:

- [Reset SI ASIC on MacBookPros with VRAM at 0](https://github.com/torvalds/linux/commit/5b56ede880317bd912f914d5cd38ba1d357677fa),
  backported to 7.3.4 as `291d1ff1745400c09ec6d025877545ed94417edc`.
  Reset and post the GPU at probe to establish the VBIOS VRAM layout before
  any later resume. The author reported four successful deep-S3 cycles on
  the MacBookPro11,5 with a patched 7.2.5.
- [Enable GFX6 IP block soft reset recovery](https://github.com/torvalds/linux/commit/6f653bc88d56be4e49ca0423130de6c4b78afd8f)
  in 7.3, which incorporates the two previously carried ring fixes and
  compute CLEAR_STATE initialization.
- 7.3.8 preserves other drivers' switcheroo handlers, including Apple GMUX,
  when amdgpu unloads (`bb5c467e53191425991d2a54f77eb3b26e2fdf69`).
- 7.3.10 drains queued GPU submissions before suspend
  (`1ea61947d627eab5b939b4e9c77aba232b1b4ce5`) and posts the ASIC after a
  successful reset at initialization (`dc13e69f331b999cf91616f06fae9878d3fe70d6`).

Source signatures and checksums were verified. The MTRR patch applied with
zero fuzz and both affected x86 objects compiled. `make olddefconfig` matched
the new Arch configuration, including `CONFIG_DRM_AMDGPU_SI=y`,
`CONFIG_DRM_AMD_DC_SI=y` and `CONFIG_DRM_AMD_DC_DCE=y`.

## 7.3.10 validation

The [CI build](https://github.com/Justkant/linux-mbp/actions/runs/51389707814)
succeeded for commit `08cdb783d6d6a98f09dcf18af580d64aee648b96`. The downloaded
package was verified using the CI checksum and installed with a verified
7.2.15 rollback set.

- 2026-12-23: Intel boot passed on MacBookPro11,5. The internal panel was
  driven by i915, and the inactive AMD GPU was powered off through switcheroo.
- 2026-12-24: Dedicated AMD boot passed. The internal panel was driven by
  amdgpu. One deep-S3 cycle lasted 152 seconds and resumed successfully.
  Boot VRAM was mapped at `0x000000F400000000`; the PCIe GART address was
  identical at boot and resume, and UVD and VCE reinitialized successfully.
  No AMDGPU timeout or failure appeared in the bounded resume journal.
- The 7.3 kernel changed Apple's SMC hwmon interface. mbpfan 2.5.0 restored
  fan daemon compatibility, and both fans remained controlled after S3.

Repeated and longer sleep cycles, HDMI, Intel deep S3 on 7.3.10, and runtime
display GPU switching remain unverified.
