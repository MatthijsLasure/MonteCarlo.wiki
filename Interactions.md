# Doel
Bereken de interacties via LJ of Gaussian

# Lennard-Jones
## Input - Output
* mol1, mol2: **Absolute coördinaten** van de 2 moleculen: zie [`RotMatrix`](https://github.com/MatthijsLasure/MonteCarlo/wiki/Library#rotation-matrix), `TYPE (vector), dimension(:)`
* sym1, sym2: Atoomtypes van de atomen in de moleculen: `character*4, dimension(:)`
* table_sym: tabel met symbolen voor de constanten, `character*4, dimension(:)`
* table_Q, table_e, table_s: tabellen met de parameters voor de LJ potentiaal, `double precision, dimension(:)`
* en: Resultaat, `double precision`

# Gaussian
## Input - Output
* I, J, `(INTEGER)`: Molecuul-ID's
* mol1, mol2: **Absolute coördinaten** van de 2 moleculen: zie [`RotMatrix`](https://github.com/MatthijsLasure/MonteCarlo/wiki/Library#rotation-matrix), `TYPE (vector), dimension(:)`
* sym1, sym2: Atoomtypes van de atomen in de moleculen: `character*4, dimension(:)`
* en: Resultaat, `double precision`