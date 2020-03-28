## Steps

For filenames and numbers, the following steps assume we have a copy of `data/samples/D-g096333.03337/`, with the only contents being an `xgc_mesh_in` file and input files (in this case `g096333.03337`).

* `cd` to the above directory and run SimModeler. Go to the Fusion tab.
* Hit _XGC Setup_ and choose _xgc Executable_ (location to `xgc_meshgen`) using the file dialog.
* Hit _XGC Wall Edit_ and choose a **new** filename where the modified wall will go (e.g. `wm_wallcurve.txt`).
* This will bring up the original wall contour.
* At this point, you can specify a range of contours in the available fields (e.g. _Min_ 0.5, _Max_ 1.2, _Delta_ 0.1) and hit _Update_ to show those contours.
* Any points on the wall can now be modified by clicking on them with the mouse, which brings up a plus sign, and dragging the sign. Click _Update_ to redraw (after changing contours if needed).
* When done manipulating, it is currently best to close SimModeler completely, and restart to use the _XGC Setup_ and _XGC Input_ tab. Here select the `eqdsk` file and the wall file (`wm_wallcurve.txt`) used above. Hit _Apply_ to bring up the model and mesh on the modified wall as usual.
* If anything fails, please clean out the directory of all but `xgc_mesh_in` and reactor input files, and redo from scratch.
* Please report problems and feedback to Simmetrix support.

## Shortcomings
* Currently only existing points can be manipulated.
* Only dragging is supported.
