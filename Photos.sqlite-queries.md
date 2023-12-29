```
SELECT datetime(ZDATECREATED + strftime('%s', '2001-01-01'), 'unixepoch', 'localtime') AS readable_date 
FROM ZASSET 
ORDER BY ZDATECREATED DESC limit 10;
```
THE FOLLOWING QUERY DOESN'T WORK
``` 
SELECT a.*, o.* 
FROM ZASSET a
JOIN ZADDITIONALASSETATTRIBUTES o ON a.ZUUID = o.ZPUBLICGLOBALUUID
ORDER BY a.ZDATECREATED DESC limit 7;
```
My iPhone has a screen width of 1170
```
select Z_PK, ZORIGINALFILENAME, ZEXIFTIMESTAMPSTRING, ZORIGINALWIDTH, ZTIMEZONENAME, ZIMPORTEDBYDISPLAYNAME, ZASSET, ZFACEANALYSISVERSION, ZCLOUDKINDSUBTYPE, ZIMPORTEDBY  
from ZADDITIONALASSETATTRIBUTES  
WHERE ZORIGINALWIDTH = 1170 
ORDER BY Z_PK DESC limit 200;

```

```
{'ZADDITIONALASSETATTRIBUTES': ['ZADJUSTEDFINGERPRINT', 'ZMASTERFINGERPRINT'], 'ZCLOUDMASTER': ['ZCLOUDMASTERGUID'], 'ZINTERNALRESOURCE': ['ZFINGERPRINT'], 'ZMEDIAANALYSISASSETATTRIBUTES': ['ZCOLORNORMALIZATIONDATA'], 'ZUNMANAGEDADJUSTMENT': ['ZOTHERADJUSTMENTSFINGERPRINT']}
```

```
ModuleNotFoundError: No module named 'sqlite_utils'
pip3 install sqlite-utils
datasette install datasette-upload-csvs
datasette install datasette-enrichments
datasette install datasette-enrichments-jinja

 1047  pip3 install datasette
 1048  datasette
 1049  ls
 1050  cd Projects
 1051  python3 -mvenv venv
 1052  source venv/bin/activate\n
 1053  pip install -e '.[test]'\n
 1054  pip3 install -e '.[test]'\n
 1055  datasette --root
 1056  datasette --root data.db --create
 1057  datasette install datasette-enrichments-opencage
 1058  datasette --root data.db --create
 1059  datasette install datasette-enrichments-gpt
```
amazon textract for OCR
AWS Account
debugging tool. Upload Page PDF... really difficult to find.
API