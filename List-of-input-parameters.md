* **`SimLic`** [NULL]  
   * Path to a Simmetrix SimModSuite license file
* **`adv_log`** [0] 
   * Level of verbosity in screen. 1 is usually for users. 2 and more are usually for debugging purposes.

---
<u>**Magnetic Field**</u>
* **`eqdskFile`** [NULL] 
   * Name of geqdsk (usually a file name starts with) or eqd (usually a file extension is .eq`) file, which contains magnetic field information. Note that eqd doesn't have wall info. 
* **`reverse_psi`** [0]
    * 0 (default) : Use psi value from eqdskFile as it is.
    * 1 : Multiply -1 to psi value so that psi at minor axis (O-point) gets minimum value of psi in outboard midplane.
---
<u> **Meshing Domain**</u>
   * The meshing domain needs the user to define the values of magnetic flux (psi) for the specified regions. psi value is a scalar field of poloidal magnetic flux defined on the entire domain for meshing. The meshing code presumes that the value of magnetic flux is minimum at the magnetic axis and is monotonically increasing from the axis to the boundary on the outboard plane. If the flux at the magnetic axis is minimum, it is set to 0. Otherwise, it is set to 1.
* **`finite_domain_on`**[0]
   * To create mesh on part of the given domain (usually a whole Tokamak) by specifying psi range.  
* **`finite_domain_including_SOL_on`** [0] 
   * To include scrape-off layer (SOL) region (where the unstructured triangular mesh is filled) in meshing regions. 
* **`grid_bdry_psi1`**
   * To set the inner boundary of normalized psi for finite_domain_on. Note that specifying 0 includes axis.
* **`grid_bdry_psi2`**  
   * To set the outer boundary of normalized psi for finite_domain_on. This is the value of flux at the boundary on the outboard plan. As the separatrix curve is included on the outboard plane, its default value is set to 1.13 in Simmodeler Fusion Tab. From axis to inner separatrix, the value is increasing from 0 to 1. As separatrix is included in the outboard plane, the value from the inner separatrix to outer separatrix changes from 1 to 1.13.
* **`drop_open_psi`**  
   * (Δpsi) = psi(1) - psi(sep)
   * where psi(1) is magnetic flux value at the wall and psi(sep)is magnetic flux value at separatrix.
   * Flux surface curves with larger psi than (drop_open_psi) + (psi at innermost separatrix) are not generated.
   * This value is not optional and required for the generation of mesh. Its default value is set to 0.02 in Simmodeler Fusion Tab.
* **`drop_open_psi_hfs`**
   * The default drop_open_psi_hfs value is same as the given drop_open_psi value.
   * This setting is for a special need when flux curves in high field side should be limited without affecting flux curves in low field side.
   * This value is optional.
* **`limit_core[0]`**
   * This parameter is set to 1 get the mesh in the core region only. This excludes the SOL region from the mesh. The outermost flux curve depends on the last_closed_psi value. 
* **`last_closed_psi`**
   * Maximum magnetic flux by which flux surface curves are generated.
   * a psi (not-normalized) value to set the boundary of magnetic field geometry given by eqd. 
   * Used only for concentric circular magnetic field geometry where x-point does not exist.
   * **Note:** Apparently, finite_domain_on feature is not working. The domain remains the same no matter what value we use for grid_bdry_psi1 & grid_bdry_psi2.

---
<u>**Radial Inter Curve Spacing**</u>
* Radial inter curve spacing is the spacing between the flux curves along the radius of the domain. The illustration of radial and poloidal spacings are presented in the figure above.
* A start point for tracing each closed flux surface curve inside of an inner separatrix is chosen along the outboard midplane, and for tracing each open flux surface curve outside of the inner separatrix is done along the wall boundary.
* **`radial_uniform_meshing_unit`**
   * To select a unit of uniformity in radial meshing. 
   * There are 5 options available for radial uniform meshing unit.
   * radial_uniform_meshing_unit = 1, for constant delta psi (default) 
   * radial_uniform_meshing_unit = 2, for Constant delta sqrt (psi)
   * radial_uniform_meshing_unit = 3, for Ion gyroradius size
      * It is defined by local ion gyroradius size. A user needs to define the ion temperature (Ti) profile in detail. 
      * **`eq_tempi_shape`**: 
         * eq_tempi_shape =-1: Reading a file in XGC1 eqd format (“.prf extension)
         * eq_tempi_shape =0: Constant 
         * eq_tempi_shape =1: Tanh
         * eq_tempi_shape =2: Linear
         * eq_tempi_shape =3: Exponential 
         * eq_tempi_shape =4: Modified Tanh 
         * eq_tempi_shape =5: Modified Exponential

      * `eq_tempi_x1`, `eq_tempi_x2`, `eq_tempi_x3`, `eq_tempi_v1`, `eq_tempi_v2`, `eq_tempi_v3`: parameters corresponding to the selected `eq_tempi_shape` profile.
      * **`eq_tempi_file`**: A file name for ion temperature profile eqd format (".prf" extension). Only effective when eq_tempi_shape = -1
      * The spacing from the gyroradius is multiplied by a factor to determine the final spacing. This factor is equal to inter_curve_spaing (default value in code is 0.1). If we set this value to 1, the spacing between the curves will be equal to gyroradius. If set to 0.5, the spacing will be halved and number of curves will be doubled. If set to 2, the spacing will be doubled and hence the number of curves will be halved and so on. Use the parameter inter_curve_spacing to input the spacing factor. 
   * radial_uniform_meshing_unit = 4, for constant real distance (Unit: meter)
   * radial_uniform_meshing_unit = -1, for normalized psi unit in a text file
      * User needs to provide a text file where inter_curve_spacing is defined in normalized psi units.
      * The user file name should be denoted with inter_curve_spacing file in the input file. Note that regardless of data in the given file, 0 (axis) and 1 (inner separatrix curve) are always considered.
      * Note that 1 corresponds to the innermost separatrix.
      * The file format should follow the following format.
         * The number of following radial position data.
         * Radial node positions in normalized psi unit (i.e. range from 0 to 1)
	
* **`Inter_curve_spacing`** [0.1] 
   * It is defined as the interval size between adjacent flux curves as outboard midplane.
   * If an external file for the inter_curve_spacing is given (radial_uniform_meshing_unit = -1), the user does not need to specify this value.
   * For psi related units (radial_uniform_meshing_unit = 1 and 2), inter_curve_spacing interprets an input value as normalized by (psi at separatrix – psi at axis)
   * For example, if the inter_curve_spacing = 0.1, the interval size should be 0.1* (psi at separatrix – psi at axis).
   * For the gyroradius units (radial_uniform_meshing_unit = 3), inter_curve_spacing is a multiplication factor to local gyroradius size.
   * For the absolute value unit (radial_uniform_meshing_unit = 4), inter curve spacing is interval size in the real distance (i.e. meter)
   * Note that a change in inter_curve_spacing generally requires the change of inter_curve_spacing_min and inter_curve_spacing_max.

* **`inter_curve_spacing_min & inter_curve_spacing_max`**
   * **`inter_curve_spacing_min`** [0.02]
      * It is the minimum value of radial mesh size along the outboard midplane for closed magnetic flux surface curves.
   * **`inter_curve_spacing_max`**[0.05] 
      * It is the maximum value of radial mesh size along the outboard midplane for closed magnetic flux surface curves. 
   * inter_curve_spacing_min < inter_curve_spacing  < inter_curve_spacing_max
   * Note that the unit for inter_curve_spacing_min and inter_curve_spacing_max is meter. The input values should not be confused with the inter_curve_spacing which is using one of 5 available unit options.

* **`inter_curve_spacing_sol`**
   * This parameter is used to set a different value of inter_curve_spacing for the scrape-off-layer (SOL) in normalized psi unit. SOL is the region outside of the outermost separatrix.

* **`inter_curve_spacing_axis_forcing`**
   * This parameter is used to set a distance between the axis and its adjacent radial node (i.e. the first next point from the axis) on outboard midplane.
   * The conditions for axis forcing are
      * If inter_curve_spacing_axis_forcing is greater than 0, then the radial position of the second point from the axis will be greater than the addition of radial position of the first point from the axis and inter_curve_spacing_minimum.
      * Otherwise, the radial position of the first next point from the axis will be greater than inter_curve_spacing_minimum.
      * WARNING: In the case of inter curve spacing set by an external spacing file (radial_uniform_meshing_unit = -1), there is a chance that flux curve set by inter_curve_spacing_axis_forcing overlaps a curve defined in the spacing file. This can lead to a problematic mesh close to the axis. If there are troubles with the mesh near the axis, make sure there are no conflicting flux curves. The inter_curve_spacing report in the execution report of the xgc_meshgen can be used to check if there are conflicting psi values or not. If this happens, change the value of inter_curve_spacing_axis_forcing to avoid this conflicting curve.

* **`random_start`**
   * There are two options available to set the starting position for curve generation. The first one is “random” and the other one is “not random”.
   * **Random** (default): Starting points of the curve generation for closed flux surfaces are randomly shifted along the corresponding flux surfaces from the outboard midplane.  Set random_start to 1 for the random start.
   * **Not Random**: Starting points of the curve generation for closed flux surfaces are aligned in the outboard midplane. Set random_start to 0 for non-random start.

* **`inboard_start`**[0]
   * This parameter determines the plane of starting points of closed curves.
   * The default value is set to 0 and it will start the curves at the outboard plane.
   * Setting inboard_start 1 will start the closed curves at the inboard plane.

* **Radial Inter-Curve Spacing for Subgrid**
   * This function was implemented to support two scale meshing such that finer mesh (for electrons) is surrounded by coarser mesh (for ions). e.g., ETG simulation with kinetic ions
   * This feature or more flexibility than this subgrid feature can be covered by radial_uniform_meshing_unit=-1 and intra_curve_spacing_option=-1. Considering use_subgrid is unstable (that means it is vulnerable for some cases) it is not recommended to use `use_subgrid`.

   * Size with subgrid structure is structured in radial direction as below.
   ```
   (`inter_curve_spacing`) -- `grid_bdry_psi1` --(`subgrid_gradient_factor`)-- `subgrid_bdry_psi1` -- 
   (`subgrid_inter_curve_spacing`)-- `subgrid_bdry_psi2` --(`subgrid_gradient_factor`)-- `grid_bdry_psi2` -- 
   (`inter_curve_spacing`)
   ```

   * use_subgrid
   * subgrid_bdry_psi1
   * subgrid_bdry_psi2
   * subgrid_inter_curve_spacing
   * subgrid_inter_curve_spacing_min
   * subgrid_inter_curve_spacing_max
   * subgrid_gradient_factor
   * subgrid_inter_curve_spacing_unit
   * eq_temps_shape
        * eq_temps_v1
        * eq_temps_v2
        * eq_temps_v3
        * eq_temps_x1
        * eq_temps_x2
        * eq_temps_x3
        * eq_temps_file
        * eq_temps_file_xunit
   * Except subgrid_gradient_factor, rest of the parameters are same as explained in inter_curve_spacing.
   * **`subgrid_gradient_factor`** 
      * This factor is used to set a size of transition between a larger element of the main grid and a smaller element of the subgrid.

**Inter Curve Spacing in Private Regions**
* **`fluxC_in_privateR_on`** [1]
   * To create flux curves in private regions.
* **`inter_curve_spacing_private_on`** [0]
   * This option allows the user to define inter curve spacing in the private regions independent of the core and SOL regions. 	This option is set to 0 by default. Set it to 1 to use the capability. If its set to 0, the parameters given below for inter curve spacing in private regions will be ignored. This option is only available with radial_uniform_meshing_unit = -1,1,2. 
   * Note: This option is not available for radial_uniform_meshing_unit = 3,4.
* **`inter_curve_spacing_privateR7`** 
   * Inter curve spacing in private region 7 (Associated with inner separatrix) in terms of constant normalized delta psi.
   * Required for radial_uniform_meshing_unit = 1,2.
* **`inter_curve_spacing_privateR8`** 
   * Inter curve spacing in private region 8 (Associated with outer separatrix) in terms of constant normalized delta psi.
   * Required for radial_uniform_meshing_unit = 1,2.
   * Note: If none of the above values is specified, flux curves in private regions are placed according to Inter_curve_spacing. If spacing for region 7 is given and spacing for region 8 is not provided by the user, curves will be placed in both the private regions according to the given spacing in region 7(inter_curve_spacing_privateR7).

* **`inter_curve_spacing_private_file`**
   * This parameter is used to specify an external file containing inter curve spacings for both the private regions. This option is applicable for radial_uniform_meshing_unit = -1. Use the following option in input file (xgc_mesh_in) in the way given below. 
  ```
    inter_curve_spacing_private_file  name_of_file.txt
   ```
   * The format of the inter_curve_spacing_private_file is provided below. The first column specifies the normalized psi values of the curves in private region 7 and 2nd column provides the normalized psi values of the curves in private region 8. The two columns are separated by tab. The first line gives the number of flux curves desired by the user in private regions. Make sure the entries in both the column are equal.
  ```
       5
    0.99   1.08
    0.98   1.07
    0.97   1.0605
    0.96   1.06
    0.95   1.05
   ```
   * If an equal number of flux curves in both the private regions is not desired, simply set the values to 0.0 as provided in the example below. In the example below, we want 5 flux curves in the private region 7 but only 2 in the private region 8.
  ```
       5
    0.99   1.08
    0.98   1.05
    0.97   0.00
    0.96   0.00
    0.95   0.00
   ```
   * In the case of one X-point, providing a single column with desired spacing in private region 7 should be enough.
---
<u>**Poloidal Intra Curve Spacing**</u>
* Intra-curve spacing is the distance between vertices on the flux curves.
* **`intra_curve_spacing_option`**
   * Intra curve spacing can be set using two methods. The first one requires the users to define a value intra_curve_spacing in the unit format user selected (this is the default setting). The other option is to provide an input file with the name intra_curve_spacing_file (intra_curve_spacing_option = -1 for field-aligned  mesh and intra_curve_spacing_option = -2 for non-field aligned mesh).
   * For intra_curve_spacing_option < 0
      * **`intra_curve_spacing_file`** [NULL] : name of a text file containing user-specified intra-curve spacing in meter unit (normalized psi, meter).
   * For intra_curve_spacing_option = -2
      * **`intra_curve_spacing_propf_min`** : minimum limit of a proportional factor in the intra-curve spacing function.
      * **`intra_curve_spacing_propf_max`** : maximum limit of a proportional factor in the intra-curve spacing function.

* **`intra_curve_spacing`**
   * The value of desired intra-curve spacing in the selected unit
   * This option will be used when we are not using intra_curve_spacing_file.

* **`intra_curve_spacing_xpt`(factor and range)**
   * This parameter is used to change the intra-curve spacing near the X-point.
   * The parameter uses an exponential function which can be defined as the function of the distance between the X-point and a tracing point. This function is used as the multiplication factor of intra-curve spacing.
   * **`intra_curve_spacing_xpt_factor`**
      * A factor to increase the intra-curve spacing. 
   * **`intra_curve_spacing_xpt_range`** 
      * Effective range of the intra_curve_spacing_xpt_factor.
   * **Note**: This parameter is working fine in the code and can be used to increase the size of the elements near X-point.

* **`spacing_tolerance_absolute` & `spacing_tolerance_optimal`**
   * This feature is used to identify if target distance is achieved or not (a normalized value, i.e. 0 < spacing_tolerance_optimal/spacing_tolerance_absolute < 1 ).
   * **`spacing_tolerance_absolute`** [0.61803398874989484820] 
      * It is defined as strict tolerance factor for intra_curve_spacing.
   * **`spacing_tolerance_optimal`** [0.5]
      * It is the optimal tolerance factor for intra_curve_spacing.

* **`num_phi_planes`**
   * Number of poloidal planes (to be set in XGC). A parameter related to the field-following feature.

* **`step_normalized`** [0.0125]
   * Normalized step size to find a point that has a given psi value in find_psi search (two-point line search).
 
* **`step_radians`** [0.00125]
   * step size in radian for searching next point for tracing a given flux curve.

* **`max_step_meters`** [0.0025]
   * limiting maximum step size in finding the nearest point for the given psi.

* **`eqd_psi_factor`** 
   * multiplication factor to psi values from the given eqd file.

* **`vary_curve_spacing`**
   * Its original purpose is to increase the size of intra_curve_spacing near X-point in the old documents. I tried to run it a few times and apparently it is also changing the intra_curve_spacing in the main domain.
   * intra_curve_spacing_xpt_factor seems to be a better tool to increase the intra-curve spacing near X-point.
   * Setting its value to 0 turns off this feature ( Default)
   * Otherwise, 'intra_curve_spacing' is multiplied by 1 + 2 x |psi-psi_sep|/psi_sep. Where psi_sep is the value of psi at the separatrix. 
* **`intra_curve_minlength_lastedge`**
   * To set a minimum limit for the length of the last edge on an open curve.
   * If the length of the last edge is smaller than the intra_curve_minlength_lastedge specified by the user, then a node from the curve will be removed.
   * This parameter is not used in the default settings so a user needs to set it in the input file to use it.
   * This is helpful in the cases where the last point of the curve and its corresponding point on the wall are placed too close to each other leading to the very small or negligible distance between them. This might lead to triangular elements with areas close to zero or negligible areas.

---
<u>**Unstructured Mesh Options**</u>
* **`meshSizeWall`** [SHOULD BE GIVEN] 
   * This parameter is used to adjust the size of the elements on the wall. 
   * The unit used for it is centimeters.
* **`sepFaceMeshType`**[0]
   * Use this parameter to set the type of mesh (general purpose unstructured mesh or one-element deep mesh) on the model faces adjacent to the separatrix curves.
   * ``0 (default)``: sets unstructured mesh size = 0.01*meshSizeWall on the model faces adjacent to the separatrix curves.
   * ``1``: enforces one element deep mesh on the model faces adjacent to the separatrix curves.

* **`transitionFacesOn`**[0]
   * Use this for the smooth transitioning of mesh from one-element deep mesh elements to unstructured mesh elements near wall edges.
   * Not recommended if the intra-curve spacing is already large. Not very effective in that case.
   * Helpful in the cases where the intra-curve spacing on the flux curves is extremely small as compared to the inter-curve spacing.
   * ``0 (default)``: no transition layer meshes.
   * ``1``: transition layer meshes on all the model faces interacting with wall curves (bounded by two open curves) and also on any model faces adjacent to   the separatrices. 
   * ``2``: transition layer meshes only on model faces adjacent to the separatrices.
   * ``3``: transition layer meshes on all the model faces interacting with wall curves (bounded by two open curves) but not on any model faces adjacent to   the separatrices. This mode ignores the model faces that are adjacent on to the separatrices.
---
<u>**Wall Model Control**</u>
* **`limiterFile`** 
      * A filename that contains a user-specified wall curve. Used when a complex wall curve causes trouble in meshing or in XGC run
* **`parallel_cutoff`** [0.999975] 
    * A factor to decide if given three points are on a straight line or not.
    * If 1 - parallel_cutoff < Sin ( 3 points ) : considered as a geometric corner
    * Otherwise, 3 points are considered on a straight line.
* **`wall_0Xpt`** [0]
    * A parameter to add the wall curve for zero X-point cases.
    * Its default value is 0 and it will create a mesh limited by last_closed_psi instead of actual wall curve.
    * Set the value of wall_0Xpt to 1 to add the wall curve in such cases.
* **`wallSplinesOn`** [0]
    * A parameter to set the splines on the parts of the wall that are on a curve.
    * By default, a linear edge is created between two consecutive points on the wall curve.
    * Using this parameter, the points that are on a curve will have a spline fitted through them.
---
<u>**Options for Critical Point Search**</u>

_Critical points_ mean `O-point` and `X-point` in magnetic field geometry.

* **`search_newton_update_factor`** [1.0] : to control an update parameter to set next trial point in newton search method

---
<u>**Output for XGC**</u>
* **`nodeFile`** : To specify name of `.node` file in XGC format
* **`elmFile`** : To specify name of `.ele` file in XGC format
* **`addinfoflxFile`** : To specify name of `.flx.aif` that provides vertices on flux curves and the other remaining vertices for flux surface average
* **`output_xgc`** : output control of XGC format (.node, .ele)
---
<u>**Checking correctness**</u>
* **`-c`**  (DEVELOPMENT)
   * This is not in the input file but an argument to `xgc_mesh`.
   * Use in directory where `xgc_mesh` was previously run to check correctness of output (`.node`, `.ele`, `.aif` files).
---
<u>**Wall manipulation**</u>

These are command line options to `xgc_mesh` and do not lie in the input file. They are usually used via SimModeler and not directly.

* **`-p start:incr:stop`** (DEVELOPMENT)
  * Generates flux curve data for SimModeler's wall manipulation ability (step 1). It does not generate model, mesh or input for XGC. Triplet `start`, `incr`, `stop` denote the range of normalized psi values `(psi = start; psi <= stop; psi += incr)` for which to generate flux curves.
  * This overrides `inter_curve_spacing`, `inter_curve_spacing_privateR`, `inter_curve_spacing_axis_forcing`, `drop_open_psi_norm`, `drop_open_psi_hfs_norm`, `grid_bdry_psi2`, `radial_uniform_meshing_unit`.
  * Usually run via SimModeler and not on the command line.
* **`-ww wallFile`** (DEVELOPMENT)
  * Writes wall curve to `wallFile` for manipulation in SimModeler (step 1).
* **`-wr wallFile`** (DEVELOPMENT)
  * Reads wall from `wallFile` after manipulation in SimModeler (step 2), and generates model, mesh and input for XGC as usual.
---
<u>**User Defined Separatrix Curve from a file**</u>

The capability to add separatrix curve from a set of coordinates defined in a file was requested for an ongoing project in SCOREC. The capability is only supported for 1 X-Point cases.

* **`separatrix_file_on`** 
  * To define a separatrix curve from a file, set separatrix_file_on 1. If it is set to 0 (default), the separatrix curve is generated using the regular procedure (following the magnetic field). 
* **`separatrix_file`** 
  * Set the external separatrix file using the parameter separatrix_file. The first line of the file must contain the number of coordinates in the separatrix. The coordinates should start from the wall of left leg, passing through the X-point, going anti-clockwise in the closed curve and then again going through the X-Point to the last point of right leg on the wall.
* **`xptR`** 
  * Specify the R-coordinate of the X-Point.
* **`xptZ`** 
  * Specify the Z-coordinate of the X-Point.

* Note: If separatrix_file_on is set to 1, user needs to define the coordinates of X-point (xptR,xptZ). If coordinates are not given, the warning will be issued asking for coordinates. Make sure to give the same coordinates as in the separatrix curve. The inconsistency in the coordinates of X-point might lead to wrong curve.
---
<u>**Wave I/O Project 2018-05-25**</u>
* **`waveio_on`**
* **`waveio_psinorm`**
* **`waveio_rot_tor`**
* **`waveio_outfile`**
---
<u>**Accuracy Control**</u>
_These epsilons are subject to be modified or unified later in DOE SBIR PHASE II by finding a minimal set of error tolerance. currently some of those are redundant_
* **`tolerance_psi_deriv`** [1e-10] : = epsilon_deriv;
* **`tolerance_psi`** [1e-8] : = epsilon_psi;
* **`tolerance_psi_abs`** [1e-8] : = epsilon_psi_abs;
* **`tolerance_rel`** [1e-8] : = epsilon_rel;
* **`epsilon_rel`** [1e-8]
* **`tolerance_meters`** [5e-10] : = epsilon_meters_small;  
* **`epsilon_meter_abs`** [1e-5]
* **`epsilon_norm_psiplan_pr`** [-1]
---
<u>**Output Files**</u>
* **`xgcmflxFile`** [0] 

    * Setting xgcmflxFile [1] generates a flux file (.flx.aif) that is consistent with Simmetrix mesh (.sms)  in terms of node indexing.
    * The default xgcmflxFile is set to 0 and it generates a flx.aif file where index numbering starts from 1 at the origin, and it increases as the psi value of flux curves increases. 
    * Setting xgcmflxFile to 1 generates an output file with extension .flx.aif_xgcm

* **`adjOrder`** [0] 
    * This option is used for the adjacency-based reordering of the nodes and elements.
    * The queue for the reordering starts from the lower side of the mesh.

* **`reOrder`** [0]
    * A new option that is a mix of both the field-following ordering and adjacency-based ordering is available now.
    * For closed curves, the node numbers are following the field along the curves.
    * After closed curves, adjacency-based reordering is used in this option.

* **`reverseClassification`** [0]
    * To get the mesh vertices information on model entities. 
    * Set reverseClassification 1 in the input file to get this information.
    * The information is written to the output file "meshRclassification.txt".
    * The first line of the output file gives the total number of mesh vertices.
    * After that every two lines provide mesh vertices information on a single model entity such that the first line gives geometric entity dimension (0 for model vertex, 1 for model edge, and 2 for model face) followed by geometric entity Id in Simmetrix model(.smd). The second line provides the list of mesh vertices classified on that model entity.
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
* ~`meshSizeXpt`~ : Mesh size near x-point for adaptation - No longer needed/used.
* ~`meshSizeGradXpt`~ : Mesh size gradation near X-point for adaptation - No longer needed/used.
* ~`meshSizeGrad`~ : Unused.
* ~`maxAspectRatioXpt`~ : I tried to run it with multiple cases and values, but it seems to not work anymore.
* ~`grid_bdry_psi2hfs`~ : To control a boundary flux curve at high field side (hfs) different with one at low field side. Note that this is relevant to 2-xpoint magnetic field geometry where high field side and low field side are disconnected and consequently a flux curve in low field side SOL cannot traverse to high field side region. 
* ~`ptl_mass_au`~
* ~`search_critical_point_option`~ : This parameter was used to select a method (Simplex or Newton Methods) to search the critical points. The updated version only uses Simplex Method to search critical points, so this parameter are not needed anymore.
* ~`wall1LayAdapt`~ : The parameter "transitionFacesOn" does a better job of improving meshes near wall edges.
* ~`xptInfluDist`~ :  The parameter "transitionFacesOn" does a better job of improving meshes on model faces adjacent to Xpoints.


