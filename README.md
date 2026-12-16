Motorsport Brake Rotor Design Optimization and Structural/Thermal Analysis

Author: Lance Jerome Henderson Jr.
Institution: The Pennsylvania State University
Software: SOLIDWORKS 2026 | Autodesk Fusion | SimulationXpress

Project Overview
This independent engineering project investigates how internal vane count and geometry affect the structural and thermal performance of ventilated motorsport brake rotors.

Using SOLIDWORKS and Autodesk Fusion, I designed and analyzed several gray cast iron brake rotor configurations to evaluate tradeoffs between mass, structural stress, displacement, and thermal behavior.

The project consisted of three phases:

Vane-count optimization: 16, 20, 24, and 30 vanes.
Vane-geometry comparison: Straight, curved, and diagonal vanes.
Structural and steady-state thermal analysis.
Software and Engineering Skills
SOLIDWORKS 2026: Parametric CAD modeling and engineering drawings
SOLIDWORKS SimulationXpress: Structural finite element analysis
Autodesk Fusion: Steady-state thermal simulation
Engineering: Design optimization, material selection, and structural/thermal analysis
Rotor Specifications
Parameter	Specification
Material	Gray Cast Iron
Outer Diameter	300 mm
Inner Friction Ring Diameter	184 mm
Overall Thickness	28 mm
Ventilation Gap	14 mm
Vane Width	4 mm
Fillet Radius	0.5 mm
Selected Vane Count	24
Phase 1: Vane-Count Optimization
Four straight-vane configurations were evaluated under identical structural loading conditions.


16:	Mass 4,783.35 g	 Max Stress 302.8 MPa	  Displacement 0.165 mm
20:	Mass 4,839.69 g	  Max Stress 264.5 MPa	  Displacement 0.146 mm
24:	Mass 4,896.03 g	 Max Stress 245.9 MPa	  Displacement 0.136 mm
30:	Mass 4,980.54 g	  Max Stress 199.9 MPa	Displacement 0.128 mm
Increasing vane count reduced maximum stress and displacement while increasing rotor mass.

The 24-vane configuration was selected as a reasonable compromise between structural performance and mass.

Phase 2: Structural Analysis
Three 24-vane rotor configurations were compared:

Straight vanes
Curved vanes
Diagonal vanes oriented at approximately 45 degrees
Structural Simulation Conditions
Material: Gray Cast Iron
Applied Pressure: 1 MPa
Fixture: Fixed inner cylindrical wall
Mesh: Maximum fine setting
Fillets: 0.5 mm
Structural Results
Configuration	Max Stress (MPa)	Max Displacement (mm)
Straight	245.9	0.136
Curved	242.0	0.212
Diagonal	172.1	0.197
The diagonal-vane rotor achieved approximately 30% lower reported peak von Mes stress** than the straight-vane baseline.

However, the straight-vane rotor exhibited the lowest maximum displacement.

Phase 3: Mass and Surface Area Comparison
Configuration	Mass (g)	Surface Area (mm²)
Straight	4,896.03 g	219,066.64 mm²
Curved	4,913.96 g	219,775.30 mm²
Diagonal	4,840.62 g	217,861.57 mm²
The diagonal-vane rotor achieved the lowest mass, approximately 1.13% lighter than the straight-vane baseline.

The curved-vane rotor had the largest surface area.

Phase 4: Thermal Analysis
Steady-state thermal simulations were conducted using Autodesk Fusion.

Thermal Conditions
Material: Iron, Gray
Nominal Heat Input: 1,000 W
Ambient Temperature: 293.15 K
Convection Coefficient: 50 W/(m²·K)
Cooling: Exposed rotor surfaces
Thermal Results
Configuration	Max Temperature (K)	Min Temperature (K)	Temperature Range (K)
Straight	387.216K  	379.483K  	7.733K
Curved	386.861K    	379.621K  	7.240K
Diagonal	386.056K  	379.025K  	7.031K
The diagonal-vane rotor produced the lowest peak steady-state temperature under the prescribed thermal conditions.

Temperature differences between the three designs were relatively small.

Final Engineering Recommendation
Based on the combined simulation results, I selected the 24-vane diagonal rotor as the preferred configuration for this study.

Compared with the straight-vane baseline, the diagonal design achieved:

30.0% lower reported maximum von Mises stress
1.13% lower rotor mass
1.16 K lower maximum steady-state temperature
The straight-vane configuration maintained the lowest displacement, demonstrating an important tradeoff between structural stress and deformation.

Study Limitations
This project was conducted as an independent computational engineering study.

Structural simulations used simplified pressure loading and fixed boundary conditions. A formal mesh-convergence study was not performed.

Thermal simulations used prescribed convection conditions rather than directly modeling rotor rotation or airflow through the ventilation passages.

Therefore, the findings represent comparative simulation results rather than experimentally validated motorsport brake rotor performance.

Technical Report
The complete technical report documents:

CAD development
Vane-count optimization
Structural FEA methodology
Vane-geometry comparison
Steady-state thermal analysis
Engineering conclusions and limitations
The final report and supporting CAD and simulation files will be available in this repository.

Project Status
Completed: CAD development, structural analysis, thermal simulation, design comparison, and technical report.

Future Work: Mesh-convergence testing, transient thermal analysis, CFD airflow modeling, and physical validation.

