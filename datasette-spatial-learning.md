http://2016.padjo.org/tutorials/sqlite-data-starterpacks/
```
SELECT violation_description, COUNT(*) AS count_of_records
FROM inspection_records
GROUP BY violation_description
ORDER BY count_of_records DESC;
```

https://www.kaggle.com/datasets
```
pip install geojson-to-sqlite
geojson-to-sqlite nh_county_geo.db nh_counties New_Hampshire_County_Boundaries.geojson
geojson-to-sqlite baltimore_neighborhoods.db balt_neighborhoods neighborhoods.json

python3 mvenv venv
source venv/bin/activate (reverse with deactivate)
pip3 install datasette
datasette install datasette-upload-csvs
datasette install datasette-enrichments
datasette install datasette-enrichments-jinja
datasette plugins
```
```
Mac brew install libspatialite
Linux: pipenv run datasette serve . --load-extension=/usr/lib/x86_64-linux-gnu/mod_spatialite.so

pipenv run datasette serve . --load-extension spatialite

find / -type f -name "filename.ext" 2>/dev/null
ogr2ogr -f GeoJSON output.geojson input.db
```

mapshaper.org

https://tech.co/news/grok-vs-chatgpt-elon-musk-ai
https://datasette.io/tutorials/codespaces
```
brew update
brew install spatialite-tools
```
