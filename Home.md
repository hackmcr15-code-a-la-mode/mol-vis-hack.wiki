Welcome to the mol-vis-hack wiki! See the sidebar links to view more information.



Using the browser based 3D viewer provided by Autodesk we are able to provide a beautiful, modular, and user annotated 3D models of proteins. The atom location data can be found on the rapidly expanding Protein data base (PDB). Today most online protein 3D viewers are rather crude and do not allow the user to annotate different parts of the protein. We want to change that.

We are therefore building a pipeline to convert the PDB formatted code into an .fbx file in order for it to be read by the Autodesk software.

The pipeline is set up as follows:

1. PDB code --> VRML 2, .wrl file (via UCSF Chimera) --> .fbx file (via Blender)
2. Hosting models in LMV via their bucket storage
3. Checking against a list of already processed PDB codes, or generation of new 3D models and uploading to Autodesk.com
4. Potential room for development: working with extensions given a structure