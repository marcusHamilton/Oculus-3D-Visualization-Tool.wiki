# Where we are now:

##### As of Apr 6, 2018 (Deliverable 5)

- Website Functionality (before entering VR)
  - The user gains access to the dashboard screen by logging in with a Google account at the top right of the screen before clicking the dashboard button in the center of the screen.
  - If the user account has been granted access to any existing worlds on the firebase server, they will appear here.
  - The user can also create their own world by clicking 'New' at the right of the screen and providing a .CSV file upload, or URL to a .CSV file hosted remotely.

...To be continued...

- VR Functionality
  - Loading a world from the dashboard starts a Three.js scene and prompts the user to 'Enter VR'.
  - Clicking 'Enter VR' switches the view in the Oculus HMD (Head Mounted Display) from the Oculus home screen, to our virtual world.
  - The user is presented with a 3d point field representation of the dataset associated with that world, with point position X, Y, and Z components proportional to the magnitude of the the 3 columns initially selected upon creation in the dashboard for each row.
  - The user can move freely within their configured 'Guardian' boundaries, but controls to fly or teleport around the world space are not yet implemented.
  - Primary point selection tools are implemented:
    - Individual points can be selected by pointing at them with the Right-hand Oculus controller and pressing 'A'.
    - The point about to be selected is indicated when its sprite enlarges 50%
    - Controls:
      - Touch 'A' : display a purple raycaster line for more precise selection
      - Press 'A' : Select/Deselect points
      - Press 'A' + 'X' : Select/deselect ALL points
      - Press 'thumbstick' : invert selection

##### Plans for Deliverable 5 (Apr 5, 2018)

- VR Functionality
  - Ability to switch which columns of the dataset are assigned to the X, Y, Z axes from within VR.
  - Movement controls; Flying, and teleport.
  - Hide/unhide selected points
  - Lasso group selection tool
  - Statistical analysis tools for selected points usable in VR.
  - Improve axis indicator lines
  - Controls to rotate the entire space
  - Point labeling (Color and text label)
  - Point Marking (Size and Shape)
