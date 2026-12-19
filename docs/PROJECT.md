# Project Brief: YouTube to MP3 Automation

## Problem

Converting permitted online audio or video sources into organized MP3 files can require repeating command-line steps, remembering conversion options, managing filenames, and interpreting errors.

## Solution

Build a small, transparent workflow around yt-dlp and FFmpeg that accepts a source, lets the user choose output settings and location, performs the conversion, and reports progress and errors. Use must remain within the user's rights, applicable licenses, and platform terms.

## Features

### Initial scope

- Accept a supported source URL and validate the requested operation.
- Retrieve supported media through yt-dlp and convert to MP3 through FFmpeg.
- Choose an output directory and create predictable filenames.
- Preserve available metadata where appropriate.
- Show progress, success, and actionable error messages.
- Process a small queue of individual jobs.

### Future improvements

- Named quality and output presets.
- A simple playlist workflow where permitted.
- Duplicate detection and organized output naming.
- Optional desktop interface and packaged distribution.
- Better job history and retry controls.

## Technology direction

Proposed direction, subject to an architecture decision:

- Python for orchestration and a small command-line interface as the first version.
- yt-dlp for supported media retrieval and FFmpeg for audio conversion.
- Treat both tools as external dependencies with clear version and availability checks.
- Keep the first version local and explicit about its output path.
- Consider a desktop UI only after the command-line workflow is stable.

No packaging method or dependency management approach has been finalized.

## Complexity

**Low to medium.** A single-file command-line flow is relatively small. Robust error handling, queueing, metadata, packaging, and a user interface increase the scope.

## Effort

**Initial estimate: 1–2 weeks of part-time work** for a polished command-line first version with single jobs, output organization, and clear errors. Queueing and packaging may add another 1–2 weeks depending on platform support. This is a planning estimate, not a committed schedule.

## Prerequisites

- Python development environment.
- yt-dlp and FFmpeg available on the target system.
- Internet access to supported sources.
- Test media that the user owns or is authorized to download and convert.
- Understanding of applicable copyright, licensing, and platform rules.

## Status

**Planning / repository initialized.** The intended approach using yt-dlp and FFmpeg is recorded in the planning conversation. No application code or finalized interface decision is present here.

## Use and rights

Use only with content the user owns, is authorized to copy, or may lawfully use under its license and platform terms. The project must not bypass DRM, access controls, or platform restrictions.

## Future improvements

1. Confirm target operating system and command-line user experience.
2. Prototype one permitted conversion with explicit input and output paths.
3. Add validation, progress reporting, and safe filename handling.
4. Add queueing only after single-job behavior is reliable.
5. Evaluate packaging and a graphical interface based on actual use.
