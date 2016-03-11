# Doel
Huisvesten van verschillende constanten en functies

## Constanten
* PI
* e = exp(1)
* epsilon0 = 8.85: electrische veldconstante in vacuüm, in C^2N^-1m^-2
* HARTREE2KJMOL: omzetting Hartree -> kJ/mol

## Rotation Matrix
Het bepalen van de absolute coördinaten van de atomen van een bepaalde molecule.

### Parameters
* `TYPE (vector) :: CoM`: Centre of Mass: locatie van de molecule.
* `TYPE (vector), dimension(:) :: RelPos`: Relatieve posities van de atomen in de molecule.
* `TYPE (vector) :: hoek`: De hoeken waarmee geroteerd wordt.

### Result
`TYPE (vector), dimension(:) :: AbsPos`: Absolute posities van de atomen.

## FindSym
Vind een symbool. Brute force search

### Parameters
* `CHARACTER*4 :: TYPE`: welk symbool te zoeken
* `CHARACTER*4, DIMENSION(:) :: SYM`: de tabel waarin te zoeken is
* `INTEGER :: POS`: op welke positie het symbool gevonden is

### Remarks
Print een foutmelding naar 500 indien het symbool niet gevonden is.