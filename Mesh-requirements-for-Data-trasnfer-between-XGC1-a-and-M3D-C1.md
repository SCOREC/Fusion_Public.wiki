
## E-mail exchange


>Sent: Friday, March 3, 2017 12:06 AM
>Subject: Re: Some questions on background of the data transfer from M3D-C1 to XGC1/a
 
>Hi Eisung,

>I did not intend to go into that much detail because I do not think it is important for creating an XGC mesh at this point, and much of the future applications have not been discussed on the physics side yet.
Above all, I did not want this to take up a lot of your time.

>But let’s go over your questions, and please take my answers with a grain of salt:

>1) This is an established workflow, except that I am still using EFIT for getting the axisymmetric background field. The RMP case uses an axisymmetric background field + a small 3D perturbation. The RMP module is currently implemented only in XGCa, but can be used in XGC1 as well. In the static RMP mode, all magnetic fields are constant, in the dynamic mode, XGCa uses a simple reduced MHD solver to evolve the perturbation, i.e. the total perturbed field is the static, initial perturbed field + the 3D field resulting from the response currents evaluated by XGCa. The initial 3D field is read from M3D-C1 at the beginning of the simulation and interpolated to the XGC (unstructured) mesh. From that point on, we use XGC’s linear FEM interpolation to evaluate the 3D field perturbation at the particle positions.

>1. For RMP case, are you trying to use "electrostatic (ES)" XGCa code? 
>Yes

>Is magnetic field statically given by M3D-C1 as a pre-processing step?? 
>Yes

>So is there no interaction (two-way) between XGCa and M3D-C1 (i.e. one way one time data transfer)?
>No two-way interaction

>This might be viewed as data transfer on "M3D-C1 C1 element -> XGCa uniform rectangular background grid", correct?
>Not to the rectangular, uniform grid, but to the unstructured XGC mesh.

>2) This case applies to the electromagnetic kinetic-fluid hybrid version of XGC1, where the gradient of the equilibrium plasma current (the one that generates the axisymmetric background field) appears in the equations. When using input data from the EFIT gqdsk files, we need to evaluate 3rd derivatives of the poloidal flux, which produces artifacts around the separatrix. This is the reason why I want to read the equilibrium data (background magnetic field and current) from M3D-C1. At first (and this is where we are now), this will be a one-time, one-way data transfer from the M3D-C1 C1-FEM mesh to a uniform rectangular R,Z grid.

>Later, we might (and I say “might” because I have not discussed this with CS, Seung-Hoe or Nate yet) have a periodic two-way data exchange like this
•	Read equilibrium (maybe +perturbed like in the RMP case) field from M3D-C1 in XGC1
o	M3D-C1 mesh —> rectangular R,Z grid
•	Run XGC1 and evolve the plasma profiles
•	Read new plasma profiles in M3D-C1 and update the magnetic field
o	XGC mesh (or even only 1D psi grid) —> M3D-C1 mesh
•	(Re-mesh for XGC1)
•	Read updated field and mesh and run XGC1 again
o	M3D-C1 mesh —> rectangular R,Z grid

>Also you mentioned bi-cubic is problematic in this application. Do you have a certain idea to resolve the interpolation issue?
>No, I do not have a specific idea. But bicubic splines may be fine as long as all we need is 2nd derivatives.


>3. In the long run, are you thinking of in-memory coupling between XGCa and M3D-C1?
Maybe, depending on how much data we actually need to transfer.

>4. I'm aware that Nate and you're working on this matter together. Could you tell us your short term and long term plan for M3D-C1 and XGCa coupling if those have been decided since EPSI proposal meeting?
My very, very short term goal is being able to generate a mesh from M3D-C1 data without having to change the way XGC handles the mesh and the background magnetic field. With Peter’s tool, we can do this already and implementing Peter’s module in the meshing tool is just a way of making the workflow more convenient. And that is all I originally asked for.

>I cannot comment on the long-term objectives at this time.

>Best

>Robert



>On Mar 2, 2017, at 7:06 PM, Yoon, Eisung wrote:

>Hi Robert,

>Would you mind if I have a few detailed questions about the background of the data (magnetic field) transfer from M3D-C1 to XGC1/a?

>In the previous e-mail, you mentioned two physics simulation cases - Kink mode, and RMP as a background of implementing the data converting routine into meshing code.

>1. For RMP case, are you trying to use "electrostatic (ES)" XGCa code? 
Is magnetic field statically given by M3D-C1 as a pre-processing step?? 
So is there no interaction (two-way) between XGCa and M3D-C1 (i.e. one way one time data transfer)?
This might be viewed as data transfer on "M3D-C1 C1 element -> XGCa uniform rectangular background grid", correct?

>2. For Kink mode case, you'll use EM XGCa code. You mentioned you'll get (charge) current field from M3D-C1. 

>Do you expect there will be any two-way data transfer between XGCa and M3D-C1? such that XGCa gives pressure contribution from marker particles to M3D-C1, and M3D-C1 provides solved currents to XGCa?? ( If two-way data transfer is needed, the way we're taking at the moment would NOT work. Also, will this be "current: M3D-C1 C1 element -> XGCa uniform rectangular grid" and "pressure: XGCa triangle grid -> M3D-C1 C1 element"???? )

>Also you mentioned bi-cubic is problematic in this application. Do you have a certain idea to resolve the interpolation issue?

>3. In the long run, are you thinking of in-memory coupling between XGCa and M3D-C1?

>4. I'm aware that Nate and you're working on this matter together. Could you tell us your short term and long term plan for M3D-C1 and XGCa coupling if those have been decided since EPSI proposal meeting?

>Thank you so much in advance.

>Best,
>ES
