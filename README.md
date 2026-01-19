MEW PathViewe
==============
MEW PathViewer is an open-source application developed for the visualization, animation, and interactive inspection of G-code–defined planar and tubular printing paths in melt electrowriting (MEW). The open access publication can be found at:

This project is licensed under the MIT License. Please cite if you use the software.

Principle
---------
MEW PathViewer visualizes printing paths by geometrically interpreting the axial and circumferential motion commands defined in existing G-code files. The axial displacement and rotational motion are first mapped onto a cylindrical coordinate system to describe the movement of fibers on the surface of a tubular mandrel. Based on this representation, the printing paths are reconstructed as three-dimensional trajectories on the cylindrical surface and can further be presented in a two-dimensional planar form by unwrapping the mandrel surface. Within this unified geometric framework, the application provides static and animated visualizations of the printing paths, enabling intuitive understanding of path geometry, printing sequence, and potential G-code issues prior to actual fabrication.
In tubular MEW, printing paths are generated from G-code but are physically deposited on the surface of a cylindrical mandrel. As a result, path continuity, periodicity, and potential design issues are difficult to assess from G-code files or planar path previews alone. MEW PathViewer addresses this limitation by converting G-code motion data into geometric representations of the actual printing paths on tubular mandrels.

For planar pattern printing, the G-code commands are directly rendered in a two-dimensional Cartesian coordinate system to visualize the printing paths without additional geometric mapping.

System Requirements
----------------------
MATLAB Runtime R2023b must be installed on the computer to run this application

Use
--------
1. Launch the MEW PathViewer application to access the main interface
2. Click the import button to load the G-code file to be inspected. The imported G-code will be displayed in the editor box, where manual editing can be performed if required.
3. In the Category section, select the path type using the slider: Tubular or Planar.For tubular stent visualization, choose Tubular and enter the corresponding Tube Diameter to define the mandrel geometry.
4. Adjust the Animation Speed to control the playback rate of the printing animation.
   Set the Line Width to define the rendered thickness of the printing path for visualization.
5. Click "Start" to generate the printing path visualization.
6. Once the visualization is completed, click Save to export the generated animation and images to a specified folder.

Important notes
----------------
The first line of the imported G-code file must specify the command mode by including either G91 (incremental mode) or G90 (absolute mode).

When saving the printing path animation, the export process may take a short time to complete. The animation must finish playing before a pop-up window appears to confirm that the files have been saved successfully.
The application provides:



