![FlowVisor IO](https://github.com/OPENNETWORKINGLAB/flowvisor/wiki/IOOverview.png)

# Notes
* All connections (to switches and controllers) are handled through a single poll loop
* Switches are handed off to an FVClassifier instance per switch once they make a connection to FlowVisor
* For each switch, FlowVisor internally creates an FVSlicer instance for each slice (making for Switch x Slice number of FVSlicer instances in the FlowVisor process)