LAST MODIFIED: July 13, 2017

This page will contain up-to-date User Guide for the **release** version of XGC meshing code.

# Input parameters

## Related to <u>Inter-curve spacing</u>

* `epsilon_norm_psiplan_pr` (default = -1, as of 20170618)
    * To remove a flux surface (normalized psi > 1) right next to the last closed flux surface (normalized psi = 1, innermost separatrix) within this distance (meter unit) is removed.
    * negative value (default) turns off this feature.
    * `double` type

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
