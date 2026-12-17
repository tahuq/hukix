# hukix design notes

These design notes explain why hukix keeps its depth count report sorted, small and free of runtime dependencies.

Goal: depth count for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- An XML declaration's encoding must match the actual bytes, so this case is handled explicitly.
