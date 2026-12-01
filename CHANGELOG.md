# Changelog

All notable changes to novofs-tools are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.5 — 2026-12-02

The dependency range of crc-nv is `^0.2.0`, and that of novofs is `^0.3.4`, the release that asks for it: one version of crc-nv is built into a program, so the two ranges move together.  The superblock probe of the image tool calls `crc.crc32c_start`, `crc.crc32c_step` and `crc.crc32c_finish`, which crc-nv 0.2.0 keeps, and a record's sum is the same value as before.  No signature and no answer changes.

`tests/tools_crc_tests.nv` has one case: the sum of `123456789` is 0xE3069283, the first record of a volume written by novofs 0.1.0 sums to the 0xA62333E3 it stored, and the empty slice sums to zero.

## 0.1.4 — 2026-11-27

The README program for the power-cut test calls `nvfs.format` and `hostfs.file_write` without a binding.  No signature of the package changed.

The manifest declares `host_only = true`: the package is the host's tools for novofs volumes and reads and writes files of the host, so a project at the embedded tier does not hold it.  No signature of the package changed.

## 0.1.3 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

No signature of the package changed; the suite passes without an edit.

The package has no device program; its suite is the check.

## 0.1.2 — 2026-11-03

This release requires novo 0.23.0 or later.

## 0.1.1 — 2026-10-25

The package needs Novo 0.21.1 or later and depends on novofs 0.3.1 (the release that fixes two data-loss bugs after a failed device read).  Calls that pass a variable to a `var` parameter now write the `var` marker (E2050): the block adapter's `read_block` and `write_block` calls, and `dir_list`'s listing cursor, which is typed `Listing`.  The package now carries tests for the RAM flash, the block adapter, the image-file device and the whole-file helpers, and measures 100% line coverage.  No signature or behaviour changed.

## 0.1.0 — 2026-10-08

The host's side of novofs, which novofs 0.2.1 carried in its own
package.  It depends on novofs 0.3.0.

- The image tool, installed as `novofs-tools`: `mk` (with
  `--target=<board>`), `ls`, `cat`, `fsck`, `df`, `extract` and
  `selfcheck`, as novofs 0.2.1's `novofs` command had them.  `fsck` and
  `extract` walk any `FileSystem`.
- `ramflash`: `RamFlash` and its erase counts, failing blocks and power
  cuts.  The cells are a list, so the device is `Flash[mutate]` where
  novofs 0.2.1's was `Flash[mutate, ffi]`.
- `fileflash`: `FileFlash`, a volume image in a file.
- `blockflash`: `BlockFlash` over embedded-hal-nv's `BlockDevice`, now
  `Flash[hw, mutate]`, and `RamBlock`, a block device in memory.
- `hostfs`: `dir_list`, `file_read`, `file_read_at`, `file_write`,
  `file_append`, `src`, `prog_bytes` and `read_bytes`, generic over any
  `FileSystem` rather than a novofs volume.  A `DirEntry` carries the
  entry's name, whether it is a directory and its size; an inline
  file's bytes are read with `file_read`.
