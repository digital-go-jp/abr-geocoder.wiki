- `town`テーブルから`koaza_name`が空でないレコードを抽出。

```
SELECT lg_code,town_id,pref_name,county_name,city_name,od_city_name,oaza_town_name,koaza_name FROM town WHERE koaza_name !='';
```

- `town`テーブルから`koaza_name`が空でないレコードを選択し、`lg_code`ごとにグループ分けして、各グループ内で最初のレコードのみを抽出。

```
SELECT 
  pref_name,
  county_name,
  city_name,
  od_city_name,
  oaza_town_name,
  chome_name,
  koaza_name 
FROM (
  SELECT 
    *,
    ROW_NUMBER() OVER (PARTITION BY lg_code ORDER BY town_id) as row_num
  FROM 
    town 
  WHERE 
    koaza_name != ''
) as subquery
WHERE 
  row_num = 1;
```

- 小字ユニーク抽出
```
SELECT DISTINCT koaza FROM town WHERE city_key="3819206177" AND koaza <> '' ORDER BY koaza
```