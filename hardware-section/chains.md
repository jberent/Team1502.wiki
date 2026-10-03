# Pitch Diameter
Dp = P/sin(180/N)

```pwsh
$P = 0.25; $N = 16;
$P/([Math]::sin([Math]::PI/$N)) 

16 => 1.28145772387075
48 => 3.82244707466963
```