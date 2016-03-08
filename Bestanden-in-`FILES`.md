# Doel
De array files bevat de belangrijke bestanden voor het in- en uitlezen van de nodige gegevens.

`CHARACTER*500, DIMENSION(8) :: FILES`

# Volgorde
## INPUT
1. box: CoM's van de DMSO moleculen + hoeken
1. dmso: Interne coördinaten van de solvent molecule
1. solute: Interne coördinaten van de solute molecule
1. param: Interactieparameters voor de LJ potentiaal

## OUTPUT
4. out: Interne standaard output
4. err: Interne standaard error
4. dump: output van de coördinaten
4. solventsolvent: Dump van de solvent-solvent interactiematrix