
| name         | continent | area    | population | gdp           |
|--------------|-----------|---------|------------|----------------|
| Afghanistan  | Asia      | 652230  | 25500100   | 20343000000    |
| Albania      | Europe    | 28748   | 2831741    | 12960000000    |
| Algeria      | Africa    | 2381741 | 37100000   | 188681000000   |
| Andorra      | Europe    | 468     | 78115      | 3712000000     |
| Angola       | Africa    | 1246700 | 20609294   | 100990000000   |


***WHERE***
В примере используется оператор WHERE, чтобы показать население Франции. Обрати внимание, что строковые значения должны быть заключены в одиночные кавычки.


***TASK 1***
Modify it to show the population of Germany

```sql
SELECT population FROM world
  WHERE name = 'Germany'

```

***IN***
Оператор IN позволяет проверить, находится ли значение в заданном списке.  
В примере выводятся название и население стран: «Бразилия», «Россия», «Индия» и «Китай».

***TASK 2***
Show the **name** and the **population** for 'Sweden', 'Norway' and 'Denmark'.

```sql
SELECT name, population FROM world
WHERER name IN ('Sweden', 'Norway', 'Denmark');
```


***BETWEEN***
Какие страны не слишком маленькие и не слишком большие?  
Оператор BETWEEN позволяет проверять диапазон (границы включаются).  
Пример ниже показывает страны с площадью от 250 000 до 300 000 кв. км.


***TASK 3***
Modify it to show the country and the area for countries with an area between 200,000 and 250,000
```sql
SELECT name, area FROM world
WHERE area BETWEEN 200000 AND 250000;
```

***ROUND***
функция SQL, которая используется для **округления чисел**

```sql
SELECT ROUND(3.14159, 2);   -- 3.14
SELECT ROUND(123.987, 0);   -- 124
SELECT ROUND(123.987, 1);   -- 124.0
```

***TASK 4***
Show the `name` and `population` in millions and the GDP in billions for the countries of the `continent` 'South America'. Use the [ROUND](https://sqlzoo.net/wiki/ROUND "ROUND") function to show the values to two decimal places.

For Americas show population in millions and GDP in billions both to 2 decimal places.
```sql
SELECT name , ROUND(population/1000000.0,2), ROUND(gdp/1000000000.0,2) 
FROM world
WHERE continent = 'South America';
```



***LENGTH***
Возвращает **количество символов** (или байтов, зависит от СУБД) в текстовом поле.

```sql
SELECT LENGTH('Hello');   -- 5
SELECT LENGTH('Australia');  -- 9

```

***TASK 5***
Each of the strings 'Greece', and 'Athens' has 6 characters.
Show the name and capital where the name and the capital have the same number of characters.
- You can use the [LENGTH](https://sqlzoo.net/wiki/LENGTH "LENGTH") function to find the number of characters in a string
For Microsoft SQL Server the function LENGTH is LEN

```sql
SELECT name, LENGTH(name), continent, LENGTH(continent), capital, LENGTH(capital)
  FROM world
 WHERE name LIKE 'G%'

```



***LEFT***
берёт **самую левую часть строки**, нужного размера.

***TASK 6***
Show the name and the capital where the first letters of each match. Don't include countries where the name and the capital are the same word.

- You can use the function [LEFT](https://sqlzoo.net/wiki/LEFT "LEFT") to isolate the first character.
- You can use `<>` as the **NOT EQUALS** operator.

```sql
SELECT name ,capital
FROM world
WHERE LEFT(name ,1) = LEFT(capital, 1) AND name <> capital
```


