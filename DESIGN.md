# mejap-magic-summary design notes

These design notes explain why mejap-magic-summary keeps its magic summary report sorted, small and free of runtime dependencies.

Goal: magic summary for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Application/octet-stream is the safe default for unknown binary data, so this case is handled explicitly.
