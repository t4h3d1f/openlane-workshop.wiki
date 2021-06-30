This repo was made while taking the Advanced Physical Design course through [VLSI System Design](https://www.vlsisystemdesign.com/).<p>
This uses the [OpenLANE project](https://github.com/The-OpenROAD-Project/OpenLane).

Each logic element is comprised of one of several standard cells. Each cell is a fixed height and variable width. While the width of the cells is variable, the width is an integer multiple of a standard unit.

## Day 2 - Chip floor planning and library cells

Core utilization is the percentage of the available silicon used for the netlist. The utilization factor is found using the equation (area of netlist)/(total area of core). In practice utilization will be around 50 - 60%.
<p>
Aspect ratio is the height/width of the physical core.<p>
Floor planning is the process of placing discrete IP blocks. Each IP block is a standardized black box of logic circuitry. The user provided netlist is converted into common IP block prior to floor planning.<p>
Some cells/IP blocks are placed by the user, these cells are referred to as preplaced cells. They are called this because their placement is done before an automatic place and route tool is run. The place and route tool determines the optimal location for all remaining cells and makes the wire connections between them.
<p>