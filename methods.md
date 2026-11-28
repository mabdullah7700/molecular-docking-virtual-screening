Computational Methods and Tools:
Databases
- PubChem: Retrieval of natural compound structures.
- RCSB Protein Data Bank (PDB): Retrieval of the protein structure (PDB ID: 7DTD).
- UniProt: Protein information resource, as referenced in the original thesis.
Software and Tools:
| Tool | Purpose |
|---|---|
| BIOVIA Discovery Studio | Protein preparation and interaction visualization |
| MGL Tools | Preparation and conversion of structures into PDBQT format |
| AutoDockTools 1.5.7 | Docking preparation and workflow support |
| AutoDock Vina | Molecular docking and virtual screening |
| PyMOL | Molecular visualization and analysis |
Protein Preparation: The target protein was the voltage-gated sodium channel NaV1.1 (SCN1A), associated with Dravet syndrome.
- PDB ID: 7DTD
- Structure title: Voltage-gated sodium channel Nav1.1 and beta4
- Organism: Homo sapiens
- Experimental method: Electron microscopy
- Resolution: 3.3 Å
The protein structure was processed by removing water molecules and co-crystallized ligands. Missing atoms were added, and hydrogen atoms and charges were assigned before conversion into PDBQT format.
Ligand Preparation: A total of 54 natural compounds were retrieved from the PubChem database in SDF format. The compounds were converted into PDB format and subsequently into PDBQT format for molecular docking.
Docking Configuration: Separate configuration settings were used for ligand screening. The configuration included:
- Receptor and ligand file paths.
- Grid-box centre coordinates (X, Y, and Z).
- Grid-box dimensions (X, Y, and Z).
- Exhaustiveness.
- Output file settings.
- Log file settings.
Output and Analysis: Docking output and log files were used to examine:
- Predicted binding affinities.
- Docking conformations.
- RMSD values.
- Docking parameters and statistics.
The top-ranked compounds were further examined using PyMOL and BIOVIA Discovery Studio.
Molecular Interaction Analysis: The following protein–ligand interactions were examined:
- Hydrogen bonds.
- Hydrophobic interactions.
- Electrostatic interactions.
- Pi–Pi interactions.
- van der Waals interactions.
Reproducibility Notes:
For complete reproducibility, the following details should also be documented:
- Exact selected protein chain.
- Grid-box centre coordinates and dimensions.
- AutoDock Vina version.
- Number of binding modes.
- Original docking configuration files.
- Docking output and log files.
