# Computational Methods and Tools

## 1. Databases

- **PubChem:** Retrieval of natural compound structures.
- **RCSB Protein Data Bank (PDB):** Retrieval of the protein structure (PDB ID: 7DTD).
- **UniProt:** Protein information resource, as referenced in the original thesis.

## 2. Software and Tools

| Tool | Purpose |
|---|---|
| BIOVIA Discovery Studio | Protein preparation and interaction visualization |
| MGL Tools | Preparation and conversion of structures into PDBQT format |
| AutoDockTools 1.5.7 | Docking preparation and workflow support |
| AutoDock Vina 1.2.7 | Molecular docking and virtual screening |
| PyMOL | Molecular visualization and analysis |

## 3. Protein Preparation

The target protein was the voltage-gated sodium channel NaV1.1 (SCN1A), associated with Dravet syndrome.

- **PDB ID:** 7DTD
- **Structure title:** Voltage-gated sodium channel Nav1.1 and beta4
- **Organism:** Homo sapiens
- **Experimental method:** Electron microscopy
- **Resolution:** 3.3 Å

The protein structure was processed by removing water molecules and co-crystallized ligands. Missing atoms were added, and hydrogen atoms and charges were assigned before conversion into PDBQT format.

## 4. Ligand Preparation

A total of 54 natural compounds were retrieved from the PubChem database in SDF format. The compounds were converted into PDB format and subsequently into PDBQT format for molecular docking.

## 5. Docking Configuration

Separate configuration settings were used for ligand screening. The configuration included:

- Receptor and ligand file paths.
- Grid-box centre coordinates (X, Y, and Z).
- Grid-box dimensions (X, Y, and Z).
- Exhaustiveness.
- Output file settings.
- Log file settings.

## 6. Molecular Docking: Command-Line Execution

### Software

AutoDock Vina v1.2.7

### Working Directory

```cmd
cd /d "C:\Users\Admin\OneDrive\Desktop\Docking"
```

### Docking Execution Command

```cmd
vina_1.2.7_win.exe --config config.txt > docking.log 2>&1
```

### Configuration File

The `config.txt` file contains the receptor and ligand file paths, docking search space coordinates, grid-box dimensions, and docking parameters.

### Output

- `docking.log` – Stores the docking program output and diagnostic information.
- Docking poses and binding affinity results are generated according to the configuration and execution status.

## 7. Output and Analysis

Docking output and log files were used to examine:

- Predicted binding affinities.
- Docking conformations.
- RMSD values.
- Docking parameters and statistics.

The top-ranked compounds were further examined using PyMOL and BIOVIA Discovery Studio.

## 8. Molecular Interaction Analysis

The following protein–ligand interactions were examined:

- Hydrogen bonds.
- Hydrophobic interactions.
- Electrostatic interactions.
- Pi–Pi interactions.
- van der Waals interactions.

## 9. Reproducibility Notes

For complete reproducibility, the following details should also be documented:

- Exact selected protein chain.
- Grid-box centre coordinates and dimensions.
- AutoDock Vina version.
- Number of binding modes.
- Original docking configuration files.
- Docking output and log files.
