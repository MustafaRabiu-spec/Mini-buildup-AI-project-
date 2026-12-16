# Responsive Workshop Schedule — Change Note

## Responsive testing results

### 360px viewport
- Expected: Content stacks vertically and fits the narrow screen.
- Observed: Content stacked vertically as expected.
- Banner image: Fits within the screen without clipping.
- Navigation and headings: All visible.
- Timetable: Scrolls horizontally inside its wrapper, keeping all four columns accessible.
- Page-level horizontal overflow: None.
- Result: Passed.

### 768px viewport
- Expected: The hero displays in two columns with responsive content.
- Observed: The hero displayed in two columns as expected.
- Banner image: Fits without clipping.
- Navigation and headings: All visible.
- Timetable: Remains accessible inside its wrapper.
- Page-level horizontal overflow: None.
- Result: Passed.

### 1280px viewport
- Expected: Centred content with a side-by-side hero layout.
- Observed: The content was centred and the hero displayed side by side.
- Banner image: Fits without clipping.
- Navigation and headings: All visible.
- Timetable: All four columns visible without clipping.
- Page-level horizontal overflow: None.
- Result: Passed.

## Remaining limitation
On narrow screens, the timetable requires horizontal scrolling inside its wrapper to keep all four essential columns accessible.
