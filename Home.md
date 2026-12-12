![VOID Inline Densifier Wiki](https://raw.githubusercontent.com/ShinraBanshouNoRyuushin/Volume-Optimization-and-Inline-Densifier-VOID/Master/docs/assets/hero-banner.webp)

# VOID Inline Densifier Wiki

Technical documentation for **VOID** (`v1.1.0`) — native C++23 NTFS CompactOS / Direct Windows Overlay Filter (WOF) inline compression utility with live reclaim telemetry and a User / SYSTEM / TrustedInstaller privilege tri-slider.

## Key Highlights

- **Direct WOF IOCTL API:** Calls `FSCTL_SET_EXTERNAL_BACKING` directly without spawning slow `compact.exe` child processes.
- **4 Algorithms:** `XPRESS4K`, `XPRESS8K`, `XPRESS16K`, and maximum-ratio `LZX`.
- **Safe Defaults:** Automatic skip list for boot-critical files and already-compressed media formats.

## Navigation

- [[Architecture and Quickstart|Architecture-and-Quickstart]]
- [Repository Home](https://github.com/ShinraBanshouNoRyuushin/Volume-Optimization-and-Inline-Densifier-VOID)
- [Discussions Hub](https://github.com/ShinraBanshouNoRyuushin/Volume-Optimization-and-Inline-Densifier-VOID/discussions)
- [Issues Tracker](https://github.com/ShinraBanshouNoRyuushin/Volume-Optimization-and-Inline-Densifier-VOID/issues)
- [Master Engineering Board](https://github.com/users/ShinraBanshouNoRyuushin/projects/1)
