LAST MODIFIED: Oct 31, 2017

Output format is located at end of the page.

This page will contain up-to-date User Guide for the **release** version of XGC meshing code.

# Input parameters

## Related to <u>Inter-curve spacing</u>

* `epsilon_norm_psiplan_pr` (default = 0, as of 20170618)
    * To remove flux surfaces right next to flux surfaces emanated from (inner & outer if available) x-points within this tolerance of normalized psi, `epsilon_norm_psiplan_pr`.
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

## Small feature

### `getFaceSize`

   * Return a maximum value of dimensions in X (R) and Y (Z) for a rectangle embracing a given face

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
```
This can be read as
1. 4 flux curves
1. each curve has 1, 3, 5, and 7 vertices.
1. Index of a vertex on the curve 1 which has 1 vertex is 1. (cor axis)
1. Indices of vertices on the curve 2 which has 3 vertices are 2, 3, and 4.
1. Indices of vertices on the curve 3 which has 5 vertices are 5, 6, 7, 8, and 9.
1. Indices of vertices on the curve 4 which has 7 vertices are 10, 11, 12, 13, 14, 15, and 16.
1. Sanity check : -1
1. 3 vertices not on flux curves (:technically, vertices classified not on edge but on face)
1. Index 17 vertex not on flux curves is between 2 flux curves.
1. The 2 flux curves adjacent to the vertex 17 is 1 and 2.
1. Index 18 vertex not on flux curves is between 2 flux curves.
1. The 2 flux curves adjacent to the vertex 18 is 2 and 3.
1. Index 19 vertex not on flux curves is between 2 flux curves.
1. The 2 flux curves adjacent to the vertex 19 is 3 and 4.
1. Final sanity check : -1 (file ends)
