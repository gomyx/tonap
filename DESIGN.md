# tonap design notes

These design notes explain why tonap keeps its antimeridian report report sorted, small and free of runtime dependencies.

Covers antimeridian report for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
