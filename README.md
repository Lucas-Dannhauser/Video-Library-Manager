# Video-Library-Manager
A web application for managing, validating and publishing a large training-video library. Source code is not publicly available so this repository describes the project.

## Overview
 
Video Library replaced a client's manually managed folder system (100+ GB of video and audio) with a single tool for organising content, checking it is complete and playable, and preparing it for publishing.
 
## Features
 
- Browse and search playlists, videos, sessions and questions
- Import media with automatic format checks (ffprobe) and SHA-256 integrity hashing
- Track each video's status: incomplete, complete, reviewed or published
- Validate the whole library and report issues
- Stream video in the browser with seeking (HTTP range requests)
- Delete safely, with a preview of every file that will be removed
 
## Architecture
 
```
Browser (HTML / CSS / JavaScript)
        │  REST API
        ▼
Python backend (standard library only)
        │
        ▼
Library on disk: JSON manifests + media files, tracked in Git
```
 
- **No database.** Each video's JSON manifest is its record, so the files on disk are the single source of truth.
- **Safe writes.** Every write is atomic, and edits made against out-of-date data are rejected rather than overwriting someone else's work.
- **Zero dependencies.** It runs on the Python standard library and ffprobe, with no build step, so it works on an offline local network.
 
## Tech stack
 
Python 3.10+ · JavaScript · HTML/CSS · ffprobe · Git
 
