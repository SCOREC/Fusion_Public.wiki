* **`SimLic`** [NULL] : path to a Simmetrix Simmodsuite license file
* **`adv_log`** [0] : Level of verbosity in screen. `1` is usually for users. `2` and more are usually for debugging purposes.
---
<u>**Magnetic Field**</u>
* **`eqdskFile`** [NULL] : name of `geqdsk` (usually a file name starts with `g`) or `eqd` (usually a file extension is `.eqd`) file, which contains magnetic field information. Note that `eqd` doesn't have wall info. 
* **`reverse_psi`** [0]
    * `0` (default) : Use `psi` value from `eqdskFile` as it is.
    * `1` : Multiply `-1` to `psi` value so that `psi` at minor axis (O-point) gets minimum value of psi in outboard midplane.
---
<u> **Meshing Domain**</u>

The meshing domain needs the user to define the values of magnetic flux (psi) for the specified regions. psi value is a scalar field of poloidal magnetic flux defined on the entire domain for meshing. The meshing code presumes that the value of magnetic flux is minimum at the magnetic axis and is monotonically increasing from the axis to the boundary on the outboard plane. If the flux at the magnetic axis is minimum, it is set to 0. Otherwise, it is set to 1.
* **`finite_domain_on`**: To create mesh on part of the given domain (usually a whole Tokamak) by specifying psi range. Set the value of  0 to use this feature. 
* **`finite_domain_including_SOL_on`**: To include scrape-off layer (SOL) region (where the unstructured triangular mesh is filled) in meshing regions. Set 0 to use this feature.
* **`grid_bdry_psi1`**: To set the inner boundary of normalized psi for **`finite_domain_on`**. Note that specifying 0 includes axis.
* **`grid_bdry_psi2`** : To set the outer boundary of normalized psi for **`finite_domain_on`**. This is the value of flux at the boundary on the outboard plan. As the separatrix curve is included on the outboard plane, its default value is set to 1.13 in Simmodeler Fusion Tab. From axis to inner separatrix, the value is increasing from 0 to 1. As separatrix is included in the outboard plane, the value from the inner separatrix to outer separatrix changes from 1 to 1.13.
* **`grid_bdry_psi2hfs`**: To control a boundary flux curve at high field side (hfs) different with one at low field side. Note that this is relevant to 2-xpoint magnetic field geometry where high field side and low field side are disconnected and consequently a flux curve in low field side SOL cannot traverse to high field side region. **`Note: Not supported in new code-Though it still appears in Simmodeler Fusion Tab`**
* **`drop_open_psi`**  
   * (Δpsi) = psi(1) - psi(sep)
   * where psi(1) is magnetic flux value at the wall and psi(sep)is magnetic flux value at separatrix.
   * Flux surface curves with larger psi than (drop_open_psi) + (psi at innermost separatrix) are not generated.
   * This value is not optional and required for the generation of mesh. Its default value is set to 0.02 in Simmodeler Fusion Tab.
* **`drop_open_psi_hfs`**
   * The default drop_open_psi_hfs value is same as the given drop_open_psi value.
   * This setting is for a special need when flux curves in high field side should be limited without affecting flux curves in low field side.
   * This value is optional.
* **`last_closed_psi`**
   * Maximum magnetic flux by which flux surface curves are generated.
   * a psi (not-normalized) value to set the boundary of magnetic field geometry given by `eqd`. 
   * Used only for concentric circular magnetic field geometry where x-point does not exist.
   * Its default value is set 0.53 in Simmodeler Fusion Tab.
* **Note: Apparently, **`finite_domain_on`** feature is not working. The domain remains the same no matter what value we use for grid_bdry_psi1 & grid_bdry_psi2. The code is using the full Tokamak as domain so this thing is not creating any problem.** 

<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/drop_open_psi.png" width="80%">
                             
                           Illustration of drop_open_psi value

---
<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/meshing_direction.png" width="80%">

<u>**Radial Inter Curve Spacing**</u>
* Radial inter curve spacing is the spacing between the flux curves along the radius of the domain. The illustration of radial and poloidal spacings are presented in the figure above.
* A start point for tracing each closed flux surface curve inside of an inner separatrix is chosen along the outboard midplane, and for tracing each open flux surface curve outside of the inner separatrix is done along the wall boundary.
* **`radial_uniform_meshing_unit`**
   * To select a unit of uniformity in radial meshing. 
   * There are 5 options available for radial uniform meshing unit.
   * **`radial_uniform_meshing_unit`** = 1, for constant delta psi (default) 
   * **'radial_uniform_meshing_unit'** = 2, for Constant delta sqrt (psi)
   * **`radial_uniform_meshing_unit`** = 3, for Ion gyroradius size
      * It is defined by local ion gyroradius size. A user needs to define the ion temperature (Ti) profile in detail. 
      * **'eq_tempi_shape'**: 
         * **`eq_tempi_shape`** =-1: Reading a file in XGC1 eqd format (“.prf extension)
         * **`eq_tempi_shape`** =0: Constant 
         * **`eq_tempi_shape`** =1: Tanh
         * **`eq_tempi_shape`** =2: Linear
         * **`eq_tempi_shape`** =3: Exponential 
         * **`eq_tempi_shape`** =4: Modified Tanh 
         * **`eq_tempi_shape`** =5: Modified Exponential

      * **`eq_tempi_x1`**, **`eq_tempi_x2`**, **`eq_tempi_x3`**, **`eq_tempi_v1`**, **`eq_tempi_v2`**, **`eq_tempi_v3`**: parameters corresponding to the selected **`eq_tempi_shape`** profile.
      * **`eq_tempi_file`**: A file name for ion temperature profile eqd format (".prf" extension). Only effective when **`eq_tempi_shape`** = -1
   * **`radial_uniform_meshing_unit`** = 4, for constant real distance (Uni: meter)
   * **`radial_uniform_meshing_unit`** = -1, for normalized psi unit in a text file
      * User needs to provide a text file where inter_curve_spacing is defined in normalized psi units.
      * The user file name should be denoted with **`inter_curve_spacing`** file in the input file. Note that regardless of data in the given file, 0 (axis) and 1 (inner separatrix curve) are always considered.
      * Note that 1 corresponds to the innermost separatrix.
      * The file format should follow the following format.
         * The number of following radial position data.
         * Radial node positions in normalized psi unit (i.e. range from 0 to 1)
         * See the example below.

         ```
         5
         0.1
         0.3
         0.5
         0.7
         0.9
         ```
         * _File Format where 5 is the number of radial positions, and 0.1-0.9 are radial node positions_	


* **`Inter_curve_spacing`**
   * It is defined as the interval size between adjacent flux curves as outboard midplane.
   * If an external file for the **`inter_curve_spacing`** is given (**`radial_uniform_meshing_unit`** = -1), the user does not need to specify this value.
   * For psi related units (**`radial_uniform_meshing_unit`** = 1 and 2), **`inter_curve_spacing`** interprets an input value as normalized by (psi at separatrix – psi at axis)
   * For example, if the inter_curve_spacing = 0.1, the interval size should be 0.1* (psi at separatrix – psi at axis).
   * For the gyroradius units (radial_uniform_meshing_unit = 3), inter_curve_spacing is a multiplication factor to local gyroradius size.
   * For the absolute value unit (radial_uniform_meshing_unit = 4), inter curve spacing is interval size in the real distance (i.e. meter)
   * The default value is set to 0.1 for **`inter_curve_spacing`** (**`radial_unifrom_meshing_unit`** = 1, constant delta psi)  in Simmodeler Fusion Tab.
   * Note that a change in **`inter_curve_spacing`** generally requires the change of **`inter_curve_spacing_min`** and **`inter_curve_spacing_max`**.

* **`inter_curve_spacing_min & inter_curve_spacing_max`**
   * **`inter_curve_spacing_min`** is the minimum value of radial mesh size along the outboard midplane for closed magnetic flux surface curves. Its default value is set to 0.02 in meter unit in Simmodeler Fusion Tab.
   * **`inter_curve_spacing_max`** is the maximum value of radial mesh size along the outboard midplane for closed magnetic flux surface curves. Its default value is set to 0.05 in the meter unit in Simmodeler Fusion Tab.
   * **`inter_curve_spacing_min`** < **`inter_curve_spacing`**  < **`inter_curve_spacing_max`**
   * Note that the unit for **`inter_curve_spacing_min`** and **`inter_curve_spacing_max`** is meter. The input values should not be confused with the **`inter_curve_spacing`** which is using one of 5 available unit options.

* **`inter_curve_spacing_sol`**
   * This parameter is used to set a different value of **`inter_curve_spacing`** for the scrape-off-layer (SOL) in normalized psi unit. SOL is the region outside of the outermost separatrix.

* **`inter_curve_spacing_axis_forcing`**
   * This parameter is used to set a distance between the axis and its adjacent radial node (i.e. the first next point from the axis) on outboard midplane.
   * The conditions for axis forcing are
      * If **`inter_curve_spacing_axis_forcing`** is greater than 0, then the radial position of the second point from the axis will be greater than the addition of radial position of the first point from the axis and **`inter_curve_spacing_minimum`**.
      * Otherwise, the radial position of the first next point from the axis will be greater than **`inter_curve_spacing_minimum`**.

* **`random_start`**
   * There are two options available to set the starting position for curve generation. The first one is “random” and the other one is “not random”.
   * **Random** (default): Starting points of the curve generation for closed flux surfaces are randomly shifted along the corresponding flux surfaces from the outboard midplane.  Set **`random_start`** to 1 for the random start.
   * **Not Random**: Starting points of the curve generation for closed flux surfaces are aligned in the outboard midplane. Set **`random_start`** to 0 for non-random start.

* **`fluxC_in_privateR_on`**
   * To create flux curves in private region.
   * Set **`fluxC_in_privateR_on`** to 1 to use this feature.

* **Radial Inter-Curve Spacing for Subgrid**

   * This function was implemented to support two scale meshing such that finer mesh (for electrons) is surrounded by coarser mesh (for ions). e.g., ETG simulation with kinetic ions
   * This feature or more flexibility than this subgrid feature can be covered by **`radial_uniform_meshing_unit`=-1** and **`intra_curve_spacing_option`**=-1. Considering use_subgrid is unstable (that means it is vulnerable for some cases) it is not recommended to use **`use_subgrid`**.

   * Size with subgrid structure is structured in radial direction as below.
   ```
   (`inter_curve_spacing`) -- `grid_bdry_psi1` --(`subgrid_gradient_factor`)-- `subgrid_bdry_psi1` -- 
   (`subgrid_inter_curve_spacing`)-- `subgrid_bdry_psi2` --(`subgrid_gradient_factor`)-- `grid_bdry_psi2` -- 
   (`inter_curve_spacing`)
   ```

   * **`use_subgrid`**
   * **`subgrid_bdry_psi1`**
   * **`subgrid_bdry_psi2`**
   * **`subgrid_inter_curve_spacing`**
   * **`subgrid_inter_curve_spacing_min`**
   * **`subgrid_inter_curve_spacing_max`**
   * **`subgrid_gradient_factor`**
   * **`subgrid_inter_curve_spacing_unit`**
   * **`eq_temps_shape`**
        * **`eq_temps_v1`**
        * **`eq_temps_v2`**
        * **`eq_temps_v3`**
        * **`eq_temps_x1`**
        * **`eq_temps_x2`**
        * **`eq_temps_x3`**
        * **`eq_temps_file`**
        * **`eq_temps_file_xunit`**
   * Except **`subgrid_gradient_factor`**, rest of the parameters are same as explained in **`inter_curve_spacing`**.
   * **`subgrid_gradient_factor`** 
      * This factor is used to set a size of transition between a larger element of main grid and a smaller element of the subgrid.
---
<u>**Wall Model Control**</u>
* `limiterFile` : A filename that contains a user-specified wall curve. Used when a complex wall curve causes trouble in meshing or in XGC run
* `parallel_cutoff` [0.999975] : A factor to decide if given three points are on a straight line or not.
    * If 1 - `parallel_cutoff` < Sin ( 3 points ) : considered as a geometric corner
    * Otherwise, 3 points are considered on a straight line.
---
<u>**Options for Critical Point Search**</u>

_Critical points_ mean `O-point` and `X-point` in magnetic field geometry.

* `search_critical_point_option` [1] : to choose a method to find critical points.
    * 1 (default) : Simplex method (+ newton)
    * 0 : Newton method
* `search_newton_update_factor` [1.0] : to control an update parameter to set next trial point in newton search method

---
<img src="https://github.com/SCOREC/Fusion_Public/blob/master/wiki/meshing_direction.png" width="80%">

<u>**RADIAL INTER-CURVE SPACING (in general)**</u>
* A start point for tracing each closed flux surface curve inside of an inner separatrix is chosen along the outboard midplane, and for tracing each open flux surface curve outside of the inner separatrix is done along the wall boundary.
* `radial_uniform_meshing_unit` [1] : To select a unit for radial meshing.  
    * for `radial_uniform_meshing_unit` = -1
        * `inter_curve_spacing_file` [NULL]
    * for `radial_uniform_meshing_unit` = 3
        * `ptl_mass_au` [2.01410178, Deuterium]
        * `eq_tempi_shape` [1]
            * for `eq_tempi_shape` = -1
                * `eq_tempi_file` : Name of a text file containing user-specified temperature in eV unit (normalized psi, ion temperature in eV)
                * `eq_tempi_file_xunit` [1] : 1:psi(default), 4:meter 
        * `eq_tempi_v1` [1e3] : argument of the selected shape function 
        * `eq_tempi_v2` [0.1e3]
        * `eq_tempi_v3` [0.1e3]
        * `eq_tempi_x1` [0.001]
        * `eq_tempi_x2` [0.775]
        * `eq_tempi_x3` [0.0]

* `inter_curve_spacing` [0.1] A value for inter-curve spacing. Please see `radial_uniform_meshing_unit` for its unit.
* `inter_curve_spacing_min` [0.01] A value to set a minimum inter-curve spacing in meter unit
* `inter_curve_spacing_max` [0.05] A value to set a maximum inter-curve spacing in meter unit
* `inter_curve_spacing_sol` [0.01] A value to set inter-curve spacing for SOL in normalized psi unit.
* `inter_curve_spacing_axis_forcing` [-0.1] : a normalized psi value to put one more flux curve right beside axis on outboard midplane. A negative value turns off this feature.
* `random_start` [1] : to locate starting points of tracing flux curves randomly in poloidal direction on a flux curve near outboard midplane.
    * 1 (default) : random start
    * 0 : starting points aligned on outboard midplane.

---
<u>**RADIAL INTER-CURVE SPACING for Private Region**</u>
* `fluxC_in_privateR_on` [0] : to create flux curves in private region

---
<u>**RADIAL INTER-CURVE SPACING for Subgrid**</u>

_This function was implemented to support two scale meshing such that finer mesh (for electrons) is surrounded by coarser mesh (for ions). e.g., ETG simulation with kinetic ions_

_This feature or more flexibility than this subgrid feature can be covered by `radial_uniform_meshing_unit=-1` and `intra_curve_spacing_option=-1`. Considering `use_subgrid` is unstable (that means it is vulnerable for some cases) it is not recommended to use `use_subgrid`._

Size with subgrid structure is structured in radial direction as below.
```
(`inter_curve_spacing`) -- `grid_bdry_psi1` --(`subgrid_gradient_factor`)-- `subgrid_bdry_psi1` --(`subgrid_inter_curve_spacing`)-- `subgrid_bdry_psi2` --(`subgrid_gradient_factor`)-- `grid_bdry_psi2` -- (`inter_curve_spacing`)
```


* `use_subgrid`
* `subgrid_ptl_mass_au`
* `subgrid_bdry_psi1`
* `subgrid_bdry_psi2`
* `subgrid_inter_curve_spacing`
* `subgrid_inter_curve_spacing_min`
* `subgrid_inter_curve_spacing_max`
* `subgrid_gradient_factor`
* `subgrid_inter_curve_spacing_unit`
    * `eq_temps_shape`
        * `eq_temps_v1`
        * `eq_temps_v2`
        * `eq_temps_v3`
        * `eq_temps_x1`
        * `eq_temps_x2`
        * `eq_temps_x3`
        * `eq_temps_file`
        * `eq_temps_file_xunit`
        * `subgrid_ptl_mass_au`
---
<u>**POLOIDAL INTRA-CURVE SPACING**</u>
* `intra_curve_spacing_option` [0]
    * for `intra_curve_spacing_option` < 0
        * `intra_curve_spacing_file` [NULL] : name of a text file containing user-specified intra-curve spacing in meter unit (nomralized psi, meter) 
    * for `intra_curve_spacing_option` = -2
        * `intra_curve_spacing_propf_min` : minimum limit of a proportional factor in the intra-curve spacing function
        * `intra_curve_spacing_propf_max` : maximum limit of a proportional factor in the intra-curve spacing function
* `intra_curve_spacing` [0.01] : intra-curve spacing in the selected unit
* `intra_curve_spacing_xpt_factor` [1.] : a factor to increase intra-curve spacing near x-point
* `intra_curve_spacing_xpt_range` [-1.] : effecitve range of the intra_curve_spacing_xpt_factor
* `intra_curve_spacing_small_variation` [0] : intra-curve spacing jump condition is released. 
    * 0 (Default) : division factor of trial distance is x2 or /2 to find a next field-following vertex
    * 1 : division factor is +=1 or -=1 to find a next field-following vertex
* `spacing_tolerance_absolute` [0.61803398874989484820] : strict tolerance factor for intra-curve spacing
* `spacing_tolerance_optimal` [0.5] : optimal tolerance factor for intra-curve spacing
* `num_phi_planes` [64] : number of poloidal planes (to be set in XGC). A parameter related to field-following feature. 
* `step_normalized` [0.0125] : normalized step size to find a point that has a given psi value in `find_psi` search (two point line search)
* `step_radians` [0.00125] : step size in radian for searching next point for tracing a given flux curve
* `max_step_meters` [0.0025] : limiting maximum step size in finding the nearest point for the given psi
* `eqd_psi_factor` [1.0] : multiplication factor to psi values from the given eqd file
* `vary_curve_spacing` [0] : to get increased intra_curve_spacing near x-point
    * 0 (Default) : turn off this feature
    * Otherwise, intra_curve_spacing is multiplied by 1 + 2 x |psi-psi_sep|/psi_sep.
---
<u>**Refinement near X-point and Control of Wall Mesh**</u>
* `meshSizeWall` [SHOULD BE GIVEN] : mesh size at wall. `cm` unit. 
* `meshSizeGradXpt` [0.3] : Mesh size gradation near x-point for adaptation. 0.3 is forced if negative is given (for now)

---
<u>**Output for XGC**</u>
* `nodeFile` : To specify name of `.node` file in XGC format
* `elmFile` : To specify name of `.ele` file in XGC format
* `addinfoflxFile` : To specify name of `.flx.aif` that provides vertices on flux curves and the other remaining vertices for flux surface average
* `output_xgc` : output control of XGC format (.node, .ele)
---
<u>**Wave I/O Project 2018-05-25**</u>
* `waveio_on`
* `waveio_psinorm`
* `waveio_rot_tor`
* `waveio_outfile`
---
<u>**Accuracy Control**</u>
_These epsilons are subject to be modified or unified later in DOE SBIR PHASE II by finding a minimal set of error tolerance. currently some of those are redundant_
* `tolerance_psi_deriv` [1e-10] : = epsilon_deriv;
* `tolerance_psi` [1e-8] : = epsilon_psi;
* `tolerance_psi_abs` [1e-8] : = epsilon_psi_abs;
* `tolerance_rel` [1e-8] : = epsilon_rel;
* `epsilon_rel` [1e-8]
* `tolerance_meters` [5e-10] : = epsilon_meters_small;  
* `epsilon_meter_abs` [1e-5]
* `epsilon_norm_psiplan_pr` [-1]
---
**NOT SUPPORTED**
* ~`small_feature`~ _(NOT SUPPORTED)_
* ~`inter_curve_spacing_privateR_unit`~ _(NOT SUPPORTED)_
* ~`inter_curve_spacing_privateR`~ _(NOT SUPPORTED)_
* ~`inter_curve_spacing_privateR_on`~ _(NOT SUPPORTED)_
* ~`refineXpt_level`~ : (NOT SUPPORTED) The number of adjacent flux bands subject to adaptation from x-points
* ~`maxAspectRatioXpt`~ : (NOT SUPPORTED) maximum aspect ratio allowed near x-points
* ~`useAdapt`~ : (NOT SUPPORTED - Elements near x-points are always adapted/refined) Turning on/off adaptation near x-points
* ~`addinfoFil`~ :  (NOT SUPPORTED) output to denote vertices on wall curves
* ~`preadaptFile`~ : (NOT SUPPORTED) Simmetirx mesh file before adaptation
* ~`bdyNodeOrder`~ : (NOT SUPPORTED) reverse wall curve orientation (true :as it is, false: reverse)
* ~`vtk_3d`~ : (NOT SUPPORTED) create 3d extruded mesh in vtk
* ~`vtk_3d_npol`~ : total number of poloidal plane in 3D mesh
* ~`vtk_3d_nsec`~ : number of sections to be written in vtk
* ~`output_updown_flip`~ : flipping upside down in outputs (xgc and vtk)
* ~`output_vtk`~ : minimal output in vtk format
* ~`output_vtk_steps`~ : all step-by-step output in vtk format
* ~`output_pumi`~ : output control of PUMI format
* ~`output_simmetrix`~ : output control of Simmetrix format
* ~`output_matlab`~ : output control of matlab format
* ~`distance_factor_vtx_adjacent2wall`~
* ~`meshSizeGrad`~ : mesh gradation from edge to wall
* ~`meshSizeXpt`~ : mesh size near x-point for adaptation - Role of this parameter is now taken over by meshSizeGradXpt (Simmetrix update)