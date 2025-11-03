### <u>**Sample ADIOS2 mesh file**</u>
A sample output ADIOS2 file from TOMMS. STOMMS supports similar output file but with multiple planes.  
This file contains a version number of the mesh generator, variables to define an Omega_h mesh, model adjacency information, and physics classification information.  
The hierarchy in this file is:  
* Mesh Generator Version (TOMMS, STOMMS version)
* MeshName
  * Planes
    * plane 0
      * Variables for Omega_h mesh definition
      * Model adjacencies
        * Dimension of the model entity
          * Dimension of adjacent entities
      * Physics Classification
        * Dimension of the model entity
          * Physics property associated with the model entity  
    * ...  
    * ...  
    * ...   
    * plane N-1
      * Variables for Omega_h mesh definition
      * Model adjacencies
        * Dimension of the model entity
          * Dimension of adjacent entities
      * Physics Classification
        * Dimension of the model entity
          * Physics property associated with the model entity    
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
### <u>**Query Functions to read data from this ADIOS2 mesh file**</u>

**`XgcMesh(std::string adiosFileName)`**
  
  This function creates an object of XgcMesh from the given ADIOS2 mesh file. Note all the query functions in the interface are part of XgcMesh and need to be called using XgcMesh object. For example:

```
XgcMesh mesh(adiosMeshFile);
int numPlanes = mesh.getNumPlanes();
```
  * **Parameters**
    * `adiosFileName`: Name of the given ADIOS2 mesh file.
---
**`int getNumPlanes()`**

This function returns the number of poloidal planes in the mesh.

---
**`Omega_h::Mesh getOmegahMeshatPlane(const int& planeNum)`**
  
Given the poloidal plane number, this function returns Omega_h mesh on that plane.

  * **Parameters**
    * `planeNum`: Plane number on which Omega_h is required.

---
**`int getNumCurvesAtRegion(int physicsRegion, PlaneId planeId)`**
  
  Given the physics region and poloidal plane id, this function returns number of flux curves that are classified on that particular physics region.
  The physics regions are numbered: (Core = 0, SOL = 1, Private_1 = 2, private_2 = 3, ...) as in current implementation of XGC. Can be changed in future if needed.
  * **Parameters**
    * `physicsRegion`: Physics region on which model curves are required.
    * `planeId`: Identifier of the plane (plane number).

---
**`std::vector <CurveIdType> getCurvesAtRegion (int physicsRegion, PlaneId planeId)`**
  
  Given the physics region and poloidal plane id, this function returns a vector of flux curves that are classified on that particular physics region.
  The physics regions are numbered: (Core = 0, SOL = 1, Private_1 = 2, private_2 = 3, ...) as in current implementation of XGC. Can be changed in future if needed.
  * **Parameters**
    * `physicsRegion`: Physics region on which model curves are required.
    * `planeId`: Identifier of the plane (plane number).

---
**`std::vector <VertexIdType> getCriticalPoints(PointType pType, PlaneId planeId)`**
  
 Given the required point type and plane #, return x-points or o-points on the plane. 
  * **Parameters**
    * `pType`: Desired critical point type (XPoint, OPoint). Pass as PointType::XPoint, PointType::OPoint.
    * `planeId`: Identifier of the plane (plane number).

---
**`CurveType getCurveType(CurveIdType curveId, PlaneId planeId)`**
  
 Given the id of a model curve and Plane #, return curve type. 
  * **Parameters**
    * `curveId`: Model curve id for which type is desired.
    * `planeId`: Identifier of the plane (plane number).

---
**`std::vector <CurveIdType> getCurvesForType(CurveType cType, PlaneId planeId)`**
  
  Given the curveType (closed,open etc.) and plane #, this function returns all flux curves of that type.
  * **Parameters**
    * `cType`: CurveType for which model curves are needed.
    * `planeId`: Identifier of the plane (plane number).
---
**`CurveIdType getCurveIdFromGeometricEdge(EdgeIdType edgeId, PlaneId planeId)`**
  
 Given the model edge id and plane #, this function return the curve id on which model edge is classified on.
  * **Parameters**
    * `edgeId`: Model edge id.
    * `planeId`: Identifier of the plane (plane number).
---
**`SurfaceType getPhysicsRegionType(SurfaceIdType surfaceId, PlaneId planeId)`**

  Given the id of a surface and plane #, returns physics type of the surface.
  * **Parameters**
    * `surfaceId`: Model face id.
    * `planeId`: Identifier of the plane (plane number).
---
**`std::vector<EdgeIdType> getCurveGeometricEdges(CurveIdType curveId, PlaneId planeId)`**
  
  Given the id of a model curve, and plane #, this function returns all the geometric edges on that model curve.
  * **Parameters**
    * `curveId`: Id of model curve for which model edges will be returned.
    * `planeId`: Identifier of the plane (plane number).
---
**`TopoType getGeometricTopology(TopoType topoType, MeshIdType id, PlaneId planeId)`**
  
  Function to return model topology of the model entity on which mesh entity is classified. This will return the dimension of the model entity on which mesh entity is classified.
  * **Parameters**
    * `topoType`: Topology of the mesh entity for which classification information is needed (e.g TopoType::Vertex for mesh vertices if classification for mesh vertex is needed).
    * `id`: id of the mesh entity.
    * `planeId`: Identifier of the plane (plane number).
---
**`GeomIdType getGeometricClassification(TopoType topoType, MeshIdType id, PlaneId planeId)`**
  
  Function to return id of the model entity on which mesh entity is classified.  
  This function must be used with the **`getGeometricTopology`** to get complete classification information.
  * **Parameters**
    * `topoType`: Topology of the mesh entity for which classification information is needed (e.g TopoType::Vertex for mesh vertices if classification        for mesh vertex is needed).
    * `id`: id of the mesh entity.
    * `planeId`: Identifier of the plane (plane number).
---
**`std::vector<MeshIdType> getMeshEntities(TopoType geomTopoType, GeomIdType geomId, TopoType meshTopoType, bool includeClosure, PlaneId planeId)`**
  
  Reverse Classification.   
  Given the geometric model id and topology, return the reverse classification for the desired mesh topology.  
  This function returns a vector of the mesh ids of the mesh entities classified on the given geometry entity.    
  * **Parameters**
    * `geomTopoType`: Input geometric topology on which mesh entities are required.
    * `geomId`: Id of the geometric entity.
    * `meshTopoType`: Topology of desired mesh entities.
    * `includeClosure`: set true to get mesh entities on the closure of the model entity.
    * `planeId`: Identifier of the plane (plane number).  
  Example: If all mesh vertices classified on a model face N (without closure) are desired, the usage of this API is:   
  `getMeshEntities(TopoType::Face, N, TopoType::Vertex, false, planeId);`   

---
**`std::vector <GeomIdType> getModelAdjEnts(TopoType geomTopoIn, GeomIdType geomEntId, TopoType geomTopoOut, PlaneId planeId)`**
  
  Given the model entity topology, and its geometric id, returns all adjacent entities of dimension `geomTopoOut`.   
  * **Parameters**
    * `geomTopoIn`: Input geometric topology on which adjacencies are needed.
    * `geomId`: Id of the geometric entity.
    * `geomTopoOut`: Geometric topology of the output geometric entity.
    * `planeId`: Identifier of the plane (plane number).  
    Example: If model faces adjacent to an model edge (with id = N) are desired, the usage of this API is:  
    `getModelAdjEnts(TopoType::Edge, N, TopoType::Face, planeId);`
---
**`std::vector<VertexIdType> getAdjacentXpoints(SurfaceIdType privateFaceIndex, PlaneId planeId)`**
  
  Function to take an index of a model face on a private region and returns a vector of the adjacent x-points to that private region.  
  Throws an exception if the passed index is not a private region
  * **Parameters**
    * `privateFaceIndex`: Index of the model face on a private region.
    * `planeId`: Identifier of the plane (plane number).
---
**`SurfaceType getPhysicsRegionForMeshEnt(TopoType meshTopoType, MeshIdType id, PlaneId planeId)`**
  
  Given the mesh entity (vertex or face) return the physics regions its classified on.  
  Note: If a mesh vertex is classified on a model vertex or edge, and not an model face, an exception will be thrown.   
  * **Parameters**
    * `meshTopoType`: Topology of mesh entity (TopoType::Vertex, TopoType::Face allowed).
    * `id`: id of the mesh entity.
    * `planeId`: Identifier of the plane (plane number).
---
**`std::map<MeshIdType, std::vector <CurveIdType>> getNonAlignedMeshVerticesOnModelSurface(SurfaceIdType surfaceId, PlaneId planeId)`**
  
  Given a surface (model face), return all non-aligned mesh vertices on it. The return map contains vertex id as key and vector of flux curves bounding it as mapped value. 
  * **Parameters**
    * `surfaceId`: Index of the model face on which non-aligned mesh vertices are required..
    * `planeId`: Identifier of the plane (plane number).
---
**`std::map<MeshIdType, std::vector <CurveIdType>> getNonAlignedMeshVerticesOnPlane(PlaneId planeId)`**
  
  Given just PlaneId, return all non-aligned mesh vertices on it. The return map contains vertex id as key and vector of flux curves bounding it as mapped value.
  * **Parameters**
    * `planeId`: Identifier of the plane (plane number).

---
### <u>**Data Types used in the functions**</u>

**`SurfaceType`**, **`CurveType `**, **`PointType`**, **`TopoType`** are the `enum classes` used in the reader. Each of these classes are explained below:

---
**`SurfaceType`**   
  
  The set of surfaces can be classified into seven different types depending on the physics they corresponds to.    
  The physics regions can be increased/decreased as required in future.  

  * **Types**  
    * `Core`
    * `ScrapeOffLayer`
    * `LowFieldSideEdge`
    * `HighFieldSideEdge`
    * `LowFieldSideNearVacuum`  
    * `HighFieldSideNearVacuum`
    * `Private`
    * `None`

---
**`CurveType`**   
  
   Curves are divided into four basics types. Three of them (closed, open, separatrix) are purely defined by physics and wall curve is the only one that is physical curve.  

  * **Types**  
    * `Closed`
    * `Open`
    * `Separatrix`
    * `Wall`
    * `None`

---
**`PointType`**   
   
   Two basic types of model vertices in terms of physics.  
   Magnetic Axis: OPoint  
   Saddle Points of field: Xpoints

  * **Types**  
    * `OPoint`
    * `XPoint`
    * `None`

---
**`TopoType`**   
   
   Basic Topology definition of model/mesh entities. The lowest is the vertex which is considered 0D, and region is the largest entity (3D). 

  * **Types**  
    * `Vertex`
    * `Edge`
    * `Face`
    * `Region`