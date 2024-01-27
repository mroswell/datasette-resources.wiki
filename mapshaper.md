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
<img width="537" alt="Screen Shot 2024-01-27 at 8 02 58 AM" src="https://github.com/mroswell/datasette-resources/assets/192568/a242585a-e542-48bb-9ba3-1c7dede7187b">

```
% fields=$(cat info.json | jq -r '[.[0].attribute_data[].field] | map("!" + .) | join(" ")')
% echo $fields
% fname=info.json
% cat info.json  | jq -r \
  '[.[0].attribute_data[].field] |
   map("!" + .) |
   join(" ")' |
 awk "{print \"mapshaper wvStateSenateDistricts_wvLegislativeServices_2020_utm83.shp -filter-fields\", \$0, \"-o cleaned_$fname.geojson\"}"

