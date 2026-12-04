Part of [[AppImage]].

## The problem

For some **AppImages** (standalone application files), gAudit cannot read when the file was built. This page explains what that means when the report lists the age as *unknown*.

## What you can do

You do not necessarily have to do anything. The file name often includes a version number, and you can check the project's website to see when that version was released. If you still use the application and it turns out to be old, see [[Old AppImages|AppImage-Outdated]] for your options.

## Why the age may be unknown

The report row states the reason. The file may lack a build date inside it, or it may use a compression format gAudit does not read (only the two most common formats, `gzip` and `zstd`, are supported). Older "type 1" AppImages store their contents in a different format without a readable build date, and a damaged file cannot be read either.

In all of these cases, gAudit reports the age as *unknown* and never guesses. Guessing from the file's disk timestamp could make an old AppImage appear new—or make a recent one appear abandoned.
