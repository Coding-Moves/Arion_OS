# Provenance and current limits

Arion OS is a learning and development repository built around a
Haiku-derived codebase. The source tree includes Haiku names, APIs, build tools,
and third-party components alongside Coding Moves branding and project
documentation.

## What this repository currently establishes

- It is an experimental project for studying operating-system architecture.
- It contains upstream-derived material as well as local changes.
- It is not presented as a finished desktop operating system or supported
  download.
- The root repository currently has no consolidated `LICENSE`, upstream commit
  reference, or complete third-party notice suitable for determining broad
  redistribution rights.

## Before building or redistributing

Do not assume that public source implies unrestricted reuse or that an image is
safe to redistribute. Before publishing a build, a maintainer must record:

1. the exact upstream Haiku source and revision used as a base;
2. the local commits and files that differ from that base;
3. the applicable Haiku and third-party licenses/notices; and
4. the reproducible host, toolchain, build command, checksum, and supported VM
   configuration for the resulting image.

Until that inventory exists, treat local images as experimental learning
artifacts. Do not use them for sensitive work, rely on them as a primary
computer, or redistribute them as an official Arion OS release.

## Safe contribution scope

Prefer small, documented changes such as branding, documentation, or an
isolated subsystem fix. Avoid drive formatting, boot media replacement, or
changes to data you cannot recover. Build and test only in a disposable VM or
other environment you control.

For architecture study, start with the root [README](../README.md), then use
the existing source layout and the referenced Haiku architecture material.
