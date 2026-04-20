# Electronic Structure & Quantum Chemistry Portfolio
**Author: Kathy Schroeder**

## Quick Start
1. Download and extract the ZIP
2. Open any `.vtk` file in ParaView
3. Apply a Contour filter to visualize

## Contents (12 VTK files)

### molecular-orbitals/ (4 files)
Formaldehyde (H2CO) frontier orbitals:
- `HOMO.vtk` - π bonding orbital
- `LUMO.vtk` - π* antibonding orbital  
- `sigma.vtk` - C-O σ bond
- `lone_pair.vtk` - Oxygen lone pair

**How to view:** Contour → wavefunction → isovalues ±0.02

### electron-density/ (1 file)
- `benzene_density.vtk` - Aromatic ring with density, Laplacian, ELF

**How to view:** Contour → rho=0.05 → color by laplacian

### atomic-orbitals/ (4 files)
Complex angular momentum orbitals:
- `4f_z3.vtk` - Lanthanide 4f orbital
- `4f_cubic.vtk` - 4f cubic set
- `5g_z4.vtk` - Superheavy 5g orbital
- `5g_xy.vtk` - 5g with 4 angular nodes

**How to view:** Contour → wavefunction → isovalues ±0.01

### electrostatic-potential/ (3 files)
Organic chemistry reactivity:
- `acetone_esp.vtk` - Carbonyl electrophilicity
- `aniline_esp.vtk` - Electron donating group
- `nitrobenzene_esp.vtk` - Electron withdrawing group

**How to view:** Contour → density=0.01 → color by esp
- Blue = electrophilic (δ+)
- Red = nucleophilic (δ-)

## Requirements
- ParaView 5.x (free at paraview.org)
- Python 3.x (to regenerate files)

## License
MIT License - Kathy Schroeder 2026
