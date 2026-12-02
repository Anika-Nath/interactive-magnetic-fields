# Original code: interactive magnetic fields

These are historical research/development files, prepared for public review with AI-assisted light editing in December 2026. The original computational logic, variable and function names, and overall code structure are retained from the supplied versions. They are supplementary examples, not the maintained analysis. No end-to-end execution or scientific revalidation was performed. See the main repository notebook for the curated explanation.

This is the v9 notebook from the `Magnetic Field Viz` subfolder of the supplied course-development archive. It contains the original numerical field functions, segment summation, VPython mouse and keyboard event handling, and total-field and segment-level displays. It uses functions and VPython objects, not custom classes.

The notebook requires NumPy, VPython and a compatible interactive Jupyter environment. Run cells in order; the final code cell starts the original interactive workflow. The earlier numerical functions depend on VPython symbols imported in that last cell. No live interaction or numerical test was run in this review.

## Historical limitations

- Segment integration in `calculate_B_poly` begins at the current rather than preceding endpoint; the integration direction and limits need review.
- Fixed integration steps can overshoot a segment and zero-distance evaluation is not guarded.
- The individual-field display uses `points[:-2]`, omitting the final segment; the total calculation and display are separate.
- The manual test calls are commented out in the original.

Developed in a course-development context with existing instructional material. The original archive contains collaborative material; confirm the appropriate attribution and permission to share this notebook with the supervisor and collaborators before public upload.
