```
marjorieroswell@Marjories-2023-MacBook wvStateSenateDistricts_wvLegislativeServices_2020_utm83 % mapshaper wvStateSenateDistricts_wvLegislativeServices_2020_utm83.shp -info

[info]
==================================================
Layer:    wvStateSenateDistricts_wvLegislativeServices_2020_utm83
--------------------------------------------------
Type:     polygon
Records:  17
Bounds:   355930.4768871106,4117445.6207779977,782804.0881561164,4498773.002884961
CRS:      +proj=utm +zone=17 +datum=NAD83
Source:   wvStateSenateDistricts_wvLegislativeServices_2020_utm83.shp

Attribute data
------------+-------------------
 Field      | First value
------------+-------------------
 AREA       |    499.42
 DEVIATION  |  -2538
 DISTRICT   | '1'
 DISTRICT_L | '1|-2.41%'
 F_DEVIATIO |     -0.0241
 ID         |      1
 IDEAL_VALU | 105513
 LOCKED     | ''
 MEMBERS    |      1
 MULTIPLE_F | '1|-2.41%|102975'
 NAME       | ''
 POPULATION | 102975
------------+-------------------
```

Two ways to generate a list of fields to exclude
```
% cat StateSenateinfo.json | jq -r '.[0].attribute_data[].field' | sed 's/^/!/' | tr '\n' ' '

!AREA !DEVIATION !DISTRICT !DISTRICT_L !F_DEVIATIO !ID !IDEAL_VALU !LOCKED !MEMBERS !MULTIPLE_F !NAME !POPULATION %

% cat StateSenateinfo.json | jq -r '[.[0].attribute_data[].field] | map("!" + .) | join(" ")'
!AREA !DEVIATION !DISTRICT !DISTRICT_L !F_DEVIATIO !ID !IDEAL_VALU !LOCKED !MEMBERS !MULTIPLE_F !NAME !POPULATION
```
