# Collection of N2G examples

Here follows a number of gif samples to demonstrate N2G capabilities.

## Example-1: Using N2G CLI tool to generate CDP&LLDP diagram in yEd format

This examples shows how to use N2G CLI tool with [cli_l2_data](https://n2g.readthedocs.io/en/latest/data_plugins/cli_l2_data.html) 
data plugin to produce diagram based on network devices show lldp and show cdp neighbors commands output
for Cisco IOS devices.

<details><summary>GIF - N2G cli_l2_data demo</summary>
<img src="Example-1 - n2g_cli_l2_demo/n2g_cli_l2_demo.gif">  
</details>

<details><summary>Commands used in demonstration</summary>

```
n2g -d ./l2_data -L2
```
</details>


## Example-2: Using N2G CLI tool to generate CDP&LLDP diagram in yEd format with LAG/MLAG links

This examples shows how to use N2G CLI tool with [cli_l2_data](https://n2g.readthedocs.io/en/latest/data_plugins/cli_l2_data.html) 
data plugin to produce diagram with LAG/MLAG links based on network devices show lldp, show cdp neighbors, show interfaces and show 
running-configuration interfaces commands output for Cisco IOS&NXOS devices.

<details><summary>GIF - N2G cli_l2_data with LAG/MLAG demo</summary>
<img src="Example-2 - n2g_cli_l2_demo_with_lag/n2g_cli_l2_demo_with_lag.gif">  
</details>

<details><summary>Commands used in demonstration</summary>

```
n2g -d ./l2_data -L2 -L2-add-lag
```
</details>

<details><summary>Commands collected from devices</summary>

```
Cisco IOS and NXOS:

show cdp neighbors detail 
show lldp nei det
show run
show interface
```
</details>


## Example-3: Using N2G CLI tool to generate and view CDP&LLDP 3D diagram

This examples shows how to use N2G CLI tool with [cli_l2_data](https://n2g.readthedocs.io/en/latest/data_plugins/cli_l2_data.html) 
data plugin and v3d diagram plugin to generate and view 3D network diagram that contains 100 nodes.

<details><summary>GIF - N2G cli_l2_data V3D demo</summary>
<img src="Example-3 - n2g_cli_l2_demo_v3d_100nodes/n2g_cli_l2_demo_v3d_100nodes.gif">  
</details>

<details><summary>Commands used in demonstration</summary>

```
n2g -d ./l2_data -L2 -m v3d --run
```
</details>

<details><summary>Commands collected from devices</summary>

```
Cisco IOS:

show cdp neighbors detail 
show lldp nei det
```
</details>

 