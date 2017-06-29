LAST MODIFIED : Jun 29, 2017

This page will contain up-to-date User Guide for the **release** version of XGC meshing code.

# Input parameters

## Related to <u>Inter-curve spacing</u>

* `epsilon_norm_psiplan_pr` (default = -1, as of 20170618)
    * To remove a flux surface (normalized psi > 1) right next to the last closed flux surface (normalized psi = 1, innermost separatrix) within this distance (meter unit) is removed.
    * negative value (default) turns off this feature.
    * `double` type

* `fluxC_in_privateR_on` (default = false, as of 20161222)
    * To create flux surface curves in private regions
    * `bool` type ( 0 or 1 can be used in the input file )

