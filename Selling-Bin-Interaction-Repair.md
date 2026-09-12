# Selling Bin interaction repair

The 3.0.5 development repair makes generic interaction selectors holder-aware and shares one immutable server decision across cancellation, feedback, and diagnostics. It has no Selling Bin dependency or special case.

The reviewed candidate was wd's Selling Bin `1.6-NEOFORGE-1.21.1` with SHA-256 `025c96f5cf1ab531e75d11ef9ed655fe64878dd4228d73b26c419b688e3abf7d`. Its bundled dependencies require NeoForge 21.1.233, while the pinned project uses 21.1.219, so the candidate was isolated to the newer loader for startup evidence. This compatibility boundary is recorded in the tracked verification document. No release was published.
