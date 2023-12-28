```
SELECT datetime(ZDATECREATED + strftime('%s', '2001-01-01'), 'unixepoch', 'localtime') AS readable_date 
FROM ZASSET 
ORDER BY ZDATECREATED DESC limit 10;
```