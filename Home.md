This repo was made while taking the Advanced Physical Design course through [VLSI System Design](https://www.vlsisystemdesign.com/).<p>
This uses the [OpenLANE project](https://github.com/The-OpenROAD-Project/OpenLane).

## Day 1

Each logic element is comprised of one of several standard cells. Each cell is a fixed height and variable width. While the width of the cells is variable, the width is an integer multiple of a standard unit.

The flow.tcl file contains the entire script for creating the GDSII file. The script can be run in interactive mode to step through the process.

The first step after starting openlane and loading requirements is to create the filesystem with the prep command.

Synthesis is run with the "run_synthesis" command.
## Day 2 - Chip floor planning and library cells

Core utilization is the percentage of the available silicon used for the netlist. The utilization factor is found using the equation (area of netlist)/(total area of core). In practice utilization will be around 50 - 60%.
<p>
Aspect ratio is the height/width of the physical core.<p>
Floor planning is the process of placing discrete IP blocks. Each IP block is a standardized black box of logic circuitry. The user provided netlist is converted into common IP block prior to floor planning.<p>
Some cells/IP blocks are placed by the user, these cells are referred to as preplaced cells. They are called this because their placement is done before an automatic place and route tool is run. The place and route tool determines the optimal location for all remaining cells and makes the wire connections between them.
<p>
Decoupling capacitors are used to ensure when logic elements switch, the change in charge is sufficient that the signal is withing the noise margin. The decoupling capacitors are placed physically close to the cell to minimize the effects of resistive and inductive losses in the wire from VDD and VSS.
<p>
Power planning is an examination of the netlist to estimate the maximum IDD and ISS currents that could be experienced during switching. If IDD becomes too great the voltage VDD can sag, causing signals to exit the noise margin and enter the undefined region. Similarly if ISS is too great a voltage may appear on VSS (known as ground bounce) which can also cause undefined behavior. This can be mitigated by constructing a grid of power and ground wires from multiple power supplies. This way each cell will draw from the closest power supply which will lower the local current draw. 
<p>

floorplanning is run using run_floorplan

Chip area can be found in the header of the runs/%DATE%/results/floorplan/*.def file.
The floorplan can be viewed using magic. the command is magic -T %PATH_TO_TECH_FILE_IN_PDKS% ref read %PATH_TO_MERGED.LEF_IN_RUNS_DATE_FOLDER% def read %PATH_TO_DEF_FILE_IN_FLOORPLAN_FOLDER% &
In the case of the example ":~/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/29-06_20-37/results/floorplan$ magic -T /home/toomas/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130.tech ref read ../../tmp/merged.lef def read picorv32a.floorplan.def &" (The & keeps the terminal free after magic starts)

<p>
Magic, select whole core with s, then center with v.

### Libraries
Libraries contain information of the size of each standard cell. Standard cells have different sizes with different operational speeds (lower delays).voltage thresholds. created by foundry and determined by manufacturability.
<p>
After cells are placed, buffers are inserted as needed in the signal paths. Addition of buffers is determined by wire length and capacitance. drive strength is determined by cell width.