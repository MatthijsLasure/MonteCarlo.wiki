# Doel
Vereenvoudig het werken met vectoren

## Definitie
`TYPE (vector) :: v`

Subelementen: `x`, `y`, `z` in `double precision`

## Mathematische functies
1. `v1 + v2`,`v1 - v2`: standaard optellen/aftrekken van 2 vectoren. 
    * Syntax: `vecadd(v1,v2)`, `vecsub(v1,v2)`
    * Result: `vector`
1. `v1 * m`, `v1 / m`: vermenigvuldigen met een reël getal.
    * Syntax: `vecmult(v1, m)`, `vecdiv(v1, m)`
    * Result: `vector`
1. `v1 * v2`: vectoriëel product
    * Syntax: `cross(v1, v2)`
    * Result: `vector`
1. `dot(v1, v2)`: dot product
    * Syntax: `dot(v1, v2)`
    * Result: `double precision`

## Andere functies
1. Kwadratische lengte: geeft de kwadratische lengte van de vector
    * Syntax: `length_sq(v)`
    * Result: `double precision`
1. Lengte: geeft de lengte van de vector
    * Syntax: `length(v)`
    * Result: `double precision`
1. Normaliseren: zet de lengte van de vector op 1
    * Syntax: `norm(v)`
    * Result: `vector`
1. Bepaal lengte: zet de lengte van de vector op `m (double precision)`
    * Syntax: `setLength(v, m)`
    * Result: `vector`
1. Bepaal afstand: bepaal afstand tussen 2 vectoren
    * Syntax: `getDist(v1, v2)`
    * Result: `double precision`
1. Bepaal afstand kwadraat: bepaal de kwadratische afstand tussen 2 vectoren
    * Syntax: `getDistSq(v1, v2)`
    * Result: `double precision`

## Array conversions
Vertalen van vector naar een 1x3 array en terug.

`
    
    a = getArray(v)
    
    v = fromArray(a)
`