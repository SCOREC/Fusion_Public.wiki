LAST MODIFIED: July 13, 2017

This page will contain up-to-date User Guide for the **release** version of XGC meshing code.

# Input parameters

## Related to <u>Inter-curve spacing</u>

* `epsilon_norm_psiplan_pr` (default = -1, as of 20170618)
    * To remove flux surfaces right next to flux surfaces emanated from (inner & outer if available) x-points are removed.
    * negative value (default) turns off this feature.
    * `double` type
    * Note that flux surface curves emanated from x-points should always exist in meshing. Therefore, neighbor surfaces are removed by this option to avoid very small elements.

* `eq_tempi_file_xunit` (default = 1, as of 20170709)
    * To select a unit for X-axis of the reading `eq_tempi_file` when `eq_tempi_shape = -1`
    * = 1 (psi, default), = 4 (major radius unit in meter)

### Private region

* If flux surface curves are needed in private region with inter-curve spacing under control, simply set **inter_curve_spacing_privateR** to a value in meter unit. Other settings will be automatically turned on.
* **intra_curve_spacing** sets intra-curve spacing not only for core/edge region but also for private region.

[A FIGURE TO BE APPEARED IN THIS PLACE]

```       
if( inter_curve_spacing_privateR > 0. ) {
    inter_curve_spacing_privateR_on = true;
    fluxC_in_privateR_on = true; // forced for consistency
} else {
    inter_curve_spacing_privateR_on = false;
    (NOTE THAT even in this case, fluxC_in_privateR_on can be "true")
}

if ( fluxC_in_privateR_on == true && inter_curve_spacing_privateR_on == true )
    use on-the-fly algorithm to put radial points for private region from the given inter_curve_spacing_privateR
if ( fluxC_in_privateR_on == true && inter_curve_spacing_privateR_on == false )
    use the plan in the "inter_curve_spacings" for private region as well as core and edge
```

* `fluxC_in_privateR_on` (default = false, as of 20161222)
    * To create flux surface curves in private regions
    * `bool` type ( 0 or 1 can be used in the input file )
* `inter_curve_spacing_privateR` (default = -1., as of 20170629)
    * A value to be used with `inter_curve_spacing_privateR_unit` unit
* `inter_curve_spacing_privateR_on` (default = false, as of 20170629)
    * `bool` type ( 0 or 1 can be used in the input file )
* `inter_curve_spacing_privateR_unit` (default = 4, as of 20170629)
    * Only `meter` unit (option 4) is supported. (Options can be added by requests)
    * `integer` type

# Output Format

* `.flx.aif`

```
<<The number of flux curves including the minor axis point>>
<<The number of vertices on each flux curve from core to edge>>
<<vertex index for 0th curve (axis point)>>
<<vertices indices for the 1st curve>>
<<vertices indices for the 2nd curve>>
<<vertices indices for the 3rd curve>>
<<vertices indices for the ... curve>>
<<-1 for sanity check>>
<<The number of vertices NOT on flux curves>>
<<index of a vertex>><<The number of flux curves adjacent to the vertex>>
<<index of the 1st flux curve adjacent to the vertex>> <<index of the 2nd flux curve adjacent to the vertex>> ...
<<-1 for final sanity check>>
```

For instance,

```
4
1 3 5 7
1
2 3 4
5 6 7 8 9
10 11 12 13 14 15 16
-1
3
17 2
1 2
18 2
2 3
19 2
3 4
-1
``
