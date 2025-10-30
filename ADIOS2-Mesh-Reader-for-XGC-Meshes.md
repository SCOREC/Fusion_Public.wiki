A sample output ADIOS2 file from TOMMS. STOMMS supports similar output file but with multiple planes.

```
  int32_t  TommsVersion                                                                  scalar
  int32_t  tommsMesh/planes/0/comm_size                                                  {1}
  int32_t  tommsMesh/planes/0/dim                                                        {1}
  int32_t  tommsMesh/planes/0/downward_adj/1_to_0                                        {644552, 2}
  int32_t  tommsMesh/planes/0/downward_adj/2_to_1                                        {429226, 3}
  int8_t   tommsMesh/planes/0/downward_codes/2                                           {429226, 3}
  int32_t  tommsMesh/planes/0/family                                                     {1}
  int32_t  tommsMesh/planes/0/mesh_version                                               {1}
  int32_t  tommsMesh/planes/0/modelAdj/0/toEdge/data                                     {699, 1}
  int32_t  tommsMesh/planes/0/modelAdj/0/toEdge/range                                    {318, 1}
  int32_t  tommsMesh/planes/0/modelAdj/0/toFace/data                                     {610, 1}
  int32_t  tommsMesh/planes/0/modelAdj/0/toFace/range                                    {318, 1}
  int32_t  tommsMesh/planes/0/modelAdj/0/vertexIds                                       {317, 1}
  int32_t  tommsMesh/planes/0/modelAdj/1/edgeIds                                         {406, 1}
  int32_t  tommsMesh/planes/0/modelAdj/1/toFace/data                                     {610, 1}
  int32_t  tommsMesh/planes/0/modelAdj/1/toFace/range                                    {407, 1}
  int32_t  tommsMesh/planes/0/modelAdj/1/toVertex/data                                   {699, 1}
  int32_t  tommsMesh/planes/0/modelAdj/1/toVertex/range                                  {407, 1}
  int32_t  tommsMesh/planes/0/modelAdj/2/faceIds                                         {203, 1}
  int32_t  tommsMesh/planes/0/modelAdj/2/toEdge/data                                     {610, 1}
  int32_t  tommsMesh/planes/0/modelAdj/2/toEdge/range                                    {204, 1}
  int32_t  tommsMesh/planes/0/modelAdj/2/toVertex/data                                   {610, 1}
  int32_t  tommsMesh/planes/0/modelAdj/2/toVertex/range                                  {204, 1}
  int32_t  tommsMesh/planes/0/nghost_layers                                              {1}
  int32_t  tommsMesh/planes/0/nverts                                                     {1}
  int32_t  tommsMesh/planes/0/parting                                                    {1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/closed/fluxIds                  {112, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/closed/modelEdges/data          {112, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/closed/modelEdges/range         {113, 1}
  double   tommsMesh/planes/0/physicsClassification/edge/closed/psi                      {112, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/open/fluxIds                    {85, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/open/modelEdges/data            {85, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/open/modelEdges/range           {86, 1}
  double   tommsMesh/planes/0/physicsClassification/edge/open/psi                        {85, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/separatrix/fluxIds              {2, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/separatrix/modelEdges/data      {7, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/separatrix/modelEdges/range     {3, 1}
  double   tommsMesh/planes/0/physicsClassification/edge/separatrix/psi                  {2, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/wall/fluxIds                    {1, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/wall/modelEdges/data            {202, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/edge/wall/modelEdges/range           {2, 1}
  double   tommsMesh/planes/0/physicsClassification/edge/wall/psi                        {1, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/core                            {113, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/nearVacuumRegion/highFieldSide  {2, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/nearVacuumRegion/lowFieldSide   {2, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/plasmaEdgeRegion/highFieldSide  {10, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/plasmaEdgeRegion/lowFieldSide   {13, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/privateRegion/lower             {34, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/privateRegion/upper             {15, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/face/sol                             {14, 1}
  int32_t  tommsMesh/planes/0/physicsClassification/vertex/criticalPoints/oPoint/1       scalar
  int32_t  tommsMesh/planes/0/physicsClassification/vertex/criticalPoints/xPoint/1       scalar
  int32_t  tommsMesh/planes/0/physicsClassification/vertex/criticalPoints/xPoint/2       scalar
  int32_t  tommsMesh/planes/0/rank                                                       {1}
  int8_t   tommsMesh/planes/0/tags/0/class_dim/data                                      {215327, 1}
  int32_t  tommsMesh/planes/0/tags/0/class_id/data                                       {215327, 1}
  double   tommsMesh/planes/0/tags/0/coordinates/data                                    {215327, 2}
  int64_t  tommsMesh/planes/0/tags/0/global/data                                         {215327, 1}
  int8_t   tommsMesh/planes/0/tags/1/class_dim/data                                      {644552, 1}
  int32_t  tommsMesh/planes/0/tags/1/class_id/data                                       {644552, 1}
  int64_t  tommsMesh/planes/0/tags/1/global/data                                         {644552, 1}
  int8_t   tommsMesh/planes/0/tags/2/class_dim/data                                      {429226, 1}
  int32_t  tommsMesh/planes/0/tags/2/class_id/data                                       {429226, 1}
  int64_t  tommsMesh/planes/0/tags/2/global/data                                         {429226, 1}
```
---
<u>**Query Functions to read data from this ADIOS2 mesh file**</u>
#### **`XgcMesh(std::string adiosFileName)`**
  
  This function creates an object of XgcMesh from the given ADIOS2 mesh file. Note all the query functions in the interface are part of XgcMesh and need to be called using XgcMesh object. For example:

```
XgcMesh mesh(adiosMeshFile);
int numPlanes = mesh.getNumPlanes();
```
  * **Parameters**
    * `adiosFileName`: Name of the given ADIOS2 mesh file.
---
#### **`int getNumPlanes()`**
  This function returns the number of poloidal planes in the mesh.

---
#### **`Omega_h::Mesh getOmegahMeshatPlane(const int& planeNum)`**
  
  Given the number of the poloidal plane, this function returns Omega_h mesh on that plane.

  * **Parameters**
    * `planeNum`: Plane number on which Omega_h is required.

---
#### **`int getNumCurvesAtRegion(int physicsRegion, PlaneId planeId)`**
  
  Given the physics region and poloidal plane id, this function returns number of flux curves that are classified on that particular physics region.
  The physics regions are numbered: (Core = 0, SOL = 1, Private_1 = 2, private_2 = 3, ...) as in current implementation of XGC. Can be changed in future if needed.
  * **Parameters**
    * `physicsRegion`: Physics region on which model curves are required.
    * `planeId`: Identifier of the plane (plane number).

---
#### **`std::vector <CurveIdType> getCurvesAtRegion (int physicsRegion, PlaneId planeId)`**
  
  Given the physics region and poloidal plane id, this function returns a vector of flux curves that are classified on that particular physics region.
  The physics regions are numbered: (Core = 0, SOL = 1, Private_1 = 2, private_2 = 3, ...) as in current implementation of XGC. Can be changed in future if needed.
  * **Parameters**
    * `physicsRegion`: Physics region on which model curves are required.
    * `planeId`: Identifier of the plane (plane number).

---
#### **`std::vector <VertexIdType> getCriticalPoints(PointType pType, PlaneId planeId)`**
  
 Given the required point type and plane #, return x-points or o-points on the plane. 
  * **Parameters**
    * `pType`: Desired critical point type (XPoint, OPoint). Pass as PointType::XPoint, PointType::OPoint.
    * `planeId`: Identifier of the plane (plane number).

