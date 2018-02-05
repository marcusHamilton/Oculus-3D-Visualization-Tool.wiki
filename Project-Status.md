# Where we are now:

##### As of Feb 5, 2018 (Deliverable 1)

- Highest priority features prototyped and implemented with basic functionality.
  - CSV files can be loaded from local storage or URL (Up to browser local-storage limit. This limitation will be aleviated after the integration of the google/firebase cloud hosting for deliverable 2).
  - Data plot axes can be assigned to any column of the supplied CSV before starting the visualization (Will also be able to do this after the scene is initialized in future versions).
  - 3D visualization is viewable with, or without VR. The plot dimensions are scaleable via global variables for now.
  - The plot is backed by a grid aligned to the XYZ axes from the origin. Grid lines are currently naively drawn for every increment of 1 integer in the dataset. Obviously this causes a readability/performance issue for datasets with large values (>100). Future versions will automatically scale grid line increments.
  - Basic VR controls are implemented.
  - Basic VR UI elements are prototyped and demonstrated near the origin in the main scene.

- Plans for deliverable 2 (Feb 18, 2018)
  - Merge Firebase integration (already implemented in the firebase-hosting branch).
  - Selectable datapoints and color/symbol assignment.
  - Improvements to data visualization for readability and performance.
  - VR collaboration?
  - More to come...