# Folder Sync Tool

A configurable Python utility for synchronizing one folder into another with a compact Tkinter progress window. It copies new and changed files while removing destination items that no longer exist in the source.

## Configuration

Set the source and destination paths in `config.ini`, then run:

```powershell
python sync.py
```

The `ver2` directory contains an alternate workflow that copies the configured source tree and launches a configured executable after synchronization.

> **Important:** synchronization can delete files from the destination. Back up important data and test with temporary folders before using it on production paths. The source directory should be treated as the authoritative copy.
