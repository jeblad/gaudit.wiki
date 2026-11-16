An installed package that no software source offers gets no updates. gAudit sorts such packages into groups, because the reason matters for what you can do.

## Newer than the software source

<!-- A source offers it, but only in a lower version. Example: OpenRGB downloaded from its own page, newer than Ubuntu's. -->

## Probably left over from an older release

<!-- The distribution made it, but no longer offers it. -->

## From other places

<!-- Downloaded packages, or a source that is set up but cannot be read. -->

## Updates kept from the release before

<!-- Example: libx11-6 2:1.8.13-1ubuntu0.1, an update for Ubuntu 26.04 that stays after upgrading to 26.10, whose own version is older. Not a problem; it may carry a security or bug fix the new release lacks. -->

## What helps you judge a package

<!-- Probably replaced by a Flatpak or snap, what depends on it, installed on purpose, when. gAudit never advises removing a package. -->
