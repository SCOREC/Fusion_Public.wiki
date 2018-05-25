# Wave I/O
Requested by Kazem

## Requested
* a curve of two legs only for inner separatrix
    * To exclude a closed curve of the inner separatrix    
* an open curve in edge region
* Agreed to provide the info in text format.

## Current implementation

### Strategy
* The psi value for given input will be added to a list of psi for flux curves.

### Items for generalization later (i.e. items not supported)
* A case when a curve for the given psi value is located in core region: curve info for the private region should be filtered.
* A case when the given psi is separatrix: This is a wrong input because two legs should be always printed out.
* A case when the given psi curve hits a wall curve and is segmented.
* How about 2 x-point cases???
    * Two separatrices. Which curves are needed to be printed out

### Input parameters

* **waveio_on**
    * Turn on (=1) or off (=0) this feature
    * Default: Off (=0)
* **waveio_psinorm**
    * Normalized psi value
    * Only works for >1. (requested condition)
    * If a curve for the given normalized psi is segmented by a wall curve, code stops by assertion.
* **waveio_outfile**
    * File name to include curve information in text format
    * Default: `<YOUR geqdsk file name>.wio`
    * Detailed format: See below.

* ~~**waveio_rot_tor**~~

### File format
In `*.wio` file,

```
<<N_legs>> <<N_flx>>

<<X at vtx 1 of legs>> <<Y at vtx 1 of legs>>
<<X at vtx 2 of legs>> <<Y at vtx 2 of legs>>
<<X at vtx 3 of legs>> <<Y at vtx 3 of legs>>
...
<<X at vtx N_legs of legs>> <<Y at vtx N_legs of legs>>

<<X at vtx 1 of flx>> <<Y at vtx 1 of flx>>
<<X at vtx 2 of flx>> <<Y at vtx 2 of flx>>
<<X at vtx 3 of flx>> <<Y at vtx 3 of flx>>
...
<<X at vtx N_flx of flx>> <<Y at vtx N_flx of flx>>
```
, where `N_legs` is the number of vertices for the two legs including the inner x-point and `N_flx` is the number of vertices for the given flux curve.

### Matlab
Simple matlab script can show the result.
```
fileID=fopen('g1140613017.00949.wio','r');
npt=fscanf(fileID, '%d',2);
legs = zeros(npt(1), 2);
cv_wio = zeros(npt(2), 2);

for iv=1:npt(1)
    legs(iv,:)=fscanf(fileID,'%lf',2);
end

for iv=1:npt(2)
    cv_wio(iv,:)=fscanf(fileID,'%lf',2);
end

plot(legs(:,1),legs(:,2),cv_wio(:,1),cv_wio(:,2));
```