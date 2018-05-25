# Wave I/O
Requested by Kazem

## Requested
* a curve of two legs only for inner separatrix
    * To exclude a closed curve of the inner separatrix    
* an open curve in edge region
* Agreed to provide the info in text format.

## Concerns on general cases
* What if a given open curve hits a wall and segmented?
* How about 2 x-point cases???
    * Two separatrices. Which curves are needed to be printed out

## Current implementation

### Strategy
* The psi value for given input will be added to a list of psi for flux curves.

### Items for generalization later (i.e. items not supported)
* A case when a curve for the given psi value is located in core region: curve info for the private region should be filtered.
* A case when the given psi is separatrix: This is a wrong input because two legs should be always printed out.
* A case when the given psi curve hits a wall curve and is segmented.

### Input parameters

* **waveio_on**
* **waveio_psinorm**
* **waveio_rot_tor**
* **waveio_outfile**
    * File name to include curve information in text format
    * Default: `<YOUR geqdsk file name>.wio`
    * Detailed format: See below.

### File format

