
* `num_phi_planes`
* `eqdskFile`
* `SimLic`
---
* `finite_domain_on`
* `finite_domain_including_SOL_on`
* `grid_bdry_psi1`
* `grid_bdry_psi2`
* `grid_bdry_psi2hfs`
* `drop_open_psi` : = drop_open_psi_norm; `grid_bdry_psi2` = 1. + drop_open_psi_norm;
* `drop_open_psi_hfs` : = drop_open_psi_hfs_norm; `grid_bdry_psi2hfs` = 1. + drop_open_psi_hfs_norm;
---
* `last_closed_psi`
* `reverse_psi`
* `adv_log`

---
_These epsilons are subject to be modified or unified later in DOE SBIR PHASE II by finding a minimal set of error tolerance. currently those are redundant_
* ~`small_feature`~ _(NOT SUPPORTED)_
* `tolerance_psi_deriv` : = epsilon_deriv;
* `tolerance_psi` : = epsilon_psi;
* `tolerance_psi_abs` : = epsilon_psi_abs;
* `tolerance_rel` : = epsilon_rel;
* `epsilon_rel`
* `tolerance_meters` : = epsilon_meters_small;  
* `epsilon_meter_abs`
* `epsilon_norm_psiplan_pr`
---
* `parallel_cutoff`
* `search_newton_update_factor`
---
<u>**RADIAL INTER-CURVE SPACING**</u>
* `radial_uniform_meshing_unit`
    * for `radial_uniform_meshing_unit` = -1
        * `inter_curve_spacing_file`
    * for `radial_uniform_meshing_unit` = 3
        * `ptl_mass_au`
        * `eq_tempi_shape`
            * for `eq_tempi_shape` = -1
                * `eq_tempi_file` : Name of a text file containing user-specified temperature in eV unit (normalized psi, ion temperature in eV)
                * `eq_tempi_file_xunit` : 1:psi(default), 4:meter 
        * `eq_tempi_v1` : argument of the selected shape function 
        * `eq_tempi_v2`
        * `eq_tempi_v3`
        * `eq_tempi_x1`
        * `eq_tempi_x2`
        * `eq_tempi_x3`

* `inter_curve_spacing`
* `inter_curve_spacing_min`
* `inter_curve_spacing_max`
* `inter_curve_spacing_sol`
* `inter_curve_spacing_axis_forcing`
* `random_start`

---
_RADIAL INTER-CURVE SPACING for Private Region_
* `fluxC_in_privateR_on`
* ~`inter_curve_spacing_privateR_unit`~ _(NOT SUPPORTED)_
* ~`inter_curve_spacing_privateR`~ _(NOT SUPPORTED)_
* ~`inter_curve_spacing_privateR_on`~ _(NOT SUPPORTED)_
---

        // === <POLOIDAL INTRA-CURVE SPACING> === 
        else if(token == "intra_curve_spacing_option") input >> intra_curve_spacing_option;  
        else if(token == "intra_curve_spacing") input >> intra_curve_spacing; //intra-curve spacing in the selected unit
        else if(token == "intra_curve_spacing_xpt_factor") input >> intra_curve_spacing_xpt_factor; // a factor to increase intra-curve spacing near x-point
        else if(token == "intra_curve_spacing_xpt_range") input >> intra_curve_spacing_xpt_range; // effecitve range of the intra_curve_spacing_xpt_factor

            // -- only effective for intra_curve_spacing_option < 0
            else if(token == "intra_curve_spacing_file") input >> intra_curve_spacing_file; // name of a text file containing user-specified intra-curve spacing in meter unit (nomralized psi, meter) 

            // -- only effective for intra_curve_spacing_option = -2
        else if(token == "intra_curve_spacing_propf_min") input >> intra_curve_spacing_propf_min; // minimum limit of a proportional factor in the intra-curve spacing function 
        else if(token == "intra_curve_spacing_propf_max") input >> intra_curve_spacing_propf_max; // maximum limit of a proportional factor in the intra-curve spacing function 

	else if(token == "intra_curve_spacing_small_variation") input >> intra_curve_spacing_small_variation;  // intra-curve spacing jump condition is released 
        else if(token == "spacing_tolerance_absolute") input >> spacing_tolerance_absolute; // strict tolerance factor for intra-curve spacing
        else if(token == "spacing_tolerance_optimal") input >> spacing_tolerance_optimal;   // optimal tolerance factor for intra-curve spacing
        else if(token == "step_normalized") input >> step_normalized; // normalized step size for find_psi search (two point line search)
        else if(token == "step_radians") input >> step_radians; //step size in radian for searching next point for tracing a given flux curve
        else if(token == "max_step_meters") input >> max_step_meters; //limiting maximum step size in finding the nearest point for the given psi
        else if(token == "eqd_psi_factor") input >> eqd_psi_factor; //multiplication factor to psi values from the given eqd file
        else if(token == "vary_curve_spacing") input >> vary_curve_spacing; // legacy, should be deleted later

        else if(token == "meshSizeWall") input >> meshSizeWall; //mesh size at wall 
        else if(token == "meshSizeGrad") input >> meshSizeGrad; //mesh gradation from edge to wall
        else if(token == "maxAspectRatioXpt") input >> maxAspectRatioXpt; //maximum aspect ratio allowed near x-points
        else if(token == "meshSizeXpt") input >> meshSizeXpt; //mesh size near x-point for adaptation
        else if(token == "refineXpt_level") input >> refineXpt_level; //flux bands subject to adaptation from x-points
        else if(token == "meshSizeGradXpt") input >> meshSizeGradXpt; //mesh gradation near x-point for adaptation 
        else if(token == "useAdapt") input >> useAdapt; //Turning on/off adaptation near x-points

        else if(token == "nodeFile") input >> nodeFile; //.node file in XGC format
        else if(token == "elmFile") input >> elmFile;   //.ele file in XGC format
        else if(token == "addinfoFile") input >> addinfoFile; // output to denote vertices on wall curves
        else if(token == "addinfoflxFile") input >> addinfoflxFile; //output to denote vertices on flux curves and the other vertices
        else if(token == "preadaptFile") input >> preadaptFile; //Simmetirx mesh file before adaptation
        else if(token == "limiterFile") input >> limiterFile;   //user-specified wall curve
        else if(token == "bdyNodeOrder") input >> bdyNodeOrder; //reverse wall curve orientation (true :as it is, false: reverse)
    else if(token == "vtk_3d") input >> vtk_3d; // create 3d extruded mesh in vtk
    else if(token == "vtk_3d_npol") input >> vtk_3d_npol; // total number of poloidal plane in 3D mesh
    else if(token == "vtk_3d_nsec") input >> vtk_3d_nsec; // number of sections to be written in vtk
    else if( token == "output_xgc")         input >> output_xgc;          //output control of XGC format (.node, .ele)
    else if( token == "output_updown_flip") input >> output_updown_flip;  //flipping upside down in outputs (xgc and vtk)
    else if( token == "output_vtk")         input >> output_vtk;          //minimal output in vtk format
    else if( token == "output_vtk_steps")   input >> output_vtk_steps;    //all step-by-step output in vtk format
    else if( token == "output_pumi")        input >> output_pumi;         //output control of PUMI format
    else if( token == "output_simmetrix")   input >> output_simmetrix;    //output control of Simmetrix format
    else if( token == "output_matlab")   input >> output_matlab;    //output control of matlab format
    else if( token == "use_subgrid")                       input >> use_subgrid;
    else if( token == "subgrid_ptl_mass_au")               input >> subgrid_ptl_mass_au;
    else if( token == "subgrid_bdry_psi1")                 input >> subgrid_bdry_psi1;
    else if( token == "subgrid_bdry_psi2")                 input >> subgrid_bdry_psi2;
    else if( token == "subgrid_inter_curve_spacing")       input >> subgrid_inter_curve_spacing;
    else if( token == "subgrid_inter_curve_spacing_min")   input >> subgrid_inter_curve_spacing_min;
    else if( token == "subgrid_inter_curve_spacing_max")   input >> subgrid_inter_curve_spacing_max;
    else if( token == "subgrid_gradient_factor")           input >> subgrid_gradient_factor;
    else if( token == "subgrid_inter_curve_spacing_unit")  input >> subgrid_inter_curve_spacing_unit;
    else if( token == "eq_temps_shape")                    input >> eq_temps_shape;
    else if( token == "eq_temps_v1")                       input >> eq_temps_v1;
    else if( token == "eq_temps_v2")                       input >> eq_temps_v2;
    else if( token == "eq_temps_v3")                       input >> eq_temps_v3;
    else if( token == "eq_temps_x1")                       input >> eq_temps_x1;
    else if( token == "eq_temps_x2")                       input >> eq_temps_x2;
    else if( token == "eq_temps_x3")                       input >> eq_temps_x3;
    else if( token == "eq_temps_file")                     input >> eq_temps_file;
    else if( token == "eq_temps_file_xunit")               input >> eq_temps_file_xunit;
    else if( token == "subgrid_ptl_mass_au")               input >> subgrid_ptl_mass_au;
    else if( token == "search_critical_point_option")      input >> search_critical_point_option;
    else if( token == "distance_factor_vtx_adjacent2wall") input >> distance_factor_vtx_adjacent2wall;
    // == Wave I/O Project 2018-05-25 ==
    else if( token == "waveio_on" ) input >> waveio_on;
    else if( token == "waveio_psinorm" ) input >> waveio_psinorm;
    else if( token == "waveio_rot_tor" ) input >> waveio_rot_tor;
    else if( token == "waveio_outfile" ) input >> waveio_outfile;

