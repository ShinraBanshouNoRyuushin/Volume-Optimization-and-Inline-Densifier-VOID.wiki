# VOID Inline Densifier Wiki — Architecture & Quickstart

## Compression Pipeline & Quickstart

1. **Scan:** Walks target directories asynchronously, reporting logical vs. allocated on-disk bytes.
2. **Privilege Selection:** Slide between User, SYSTEM, and TrustedInstaller modes depending on target folder ACLs.
3. **Inline WOF Backing:** Applies transparent NTFS compression while keeping files 100% readable by Windows and all applications.

Download the latest portable Win64 build from [Releases](https://github.com/ShinraBanshouNoRyuushin/Volume-Optimization-and-Inline-Densifier-VOID/releases/latest).
