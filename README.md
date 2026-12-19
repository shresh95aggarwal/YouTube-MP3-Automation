# YouTube to MP3 Automation

A small personal workflow for converting online video or audio sources into MP3 files when the user has the right to make a copy and the source platform permits it.

## Problem

A repeatable audio extraction workflow can involve several manual steps, command options, output naming, and conversion settings. A focused tool can make permitted conversions easier to run and organize.

## Proposed solution

Create a simple, transparent wrapper around established command-line tools such as yt-dlp and FFmpeg. The workflow should make inputs, output location, metadata, and conversion settings clear, and should not bypass access controls or platform restrictions.

## Planned features

- Accept a source URL and show the requested output format before processing.
- Use yt-dlp to retrieve supported content and FFmpeg to convert to MP3.
- Choose an output folder and apply predictable filenames and metadata.
- Report progress, errors, and completion clearly.
- Support a small queue of conversions.
- Later: presets, playlist handling where permitted, and a lightweight interface.

## Use and rights

Use only for material you own, are authorized to download, or that is otherwise permitted by the applicable license and platform terms. The project will not implement DRM circumvention or access-control bypass.

## Technology direction

Initial direction: Python for orchestration, with yt-dlp and FFmpeg as external tools. A command-line interface is the simplest first milestone; a desktop or web UI can be considered after the workflow is proven. Packaging and dependency management remain open design decisions.

## Project brief

See [docs/PROJECT.md](docs/PROJECT.md) for the problem, scope, technology direction, complexity, effort, prerequisites, status, and future improvements.

## Current status

Planning and repository initialization. No application code is included yet.
