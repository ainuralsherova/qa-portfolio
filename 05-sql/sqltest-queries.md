# SQL-запросы: тренажёр sqltest.online

**Тренажёр:** https://sqltest.online/ru/
**СУБД:** MySQL, учебная база Sakila (прокат фильмов)

## Основы SQL

**Задание 1. Получить список актёров**
Выберите все записи из таблицы actor.

```sql
SELECT * FROM actor;
```

**Задание 6. Длинные фильмы**
Найдите все фильмы продолжительностью более трёх часов. Выведите название, описание и продолжительность, отсортируйте по длине.

```sql
SELECT title, description, length
FROM film
WHERE length > 180
ORDER BY length;
```

## Вычисления

**Задание 1. Адреса с чётными почтовыми индексами**
Выведите address_id и postal_code для адресов с чётным почтовым индексом, отсортируйте по address_id.

```sql
SELECT address_id, postal_code
FROM address
WHERE postal_code % 2 = 0
ORDER BY address_id;
```

## Агрегатные функции

**Задание 2. Средняя продолжительность фильма**
Найдите среднюю продолжительность фильма и выведите её в колонке avg_film_length.

```sql
SELECT AVG(length) AS avg_film_length
FROM film;
```

## Подзапросы

**Задание 1. Фильмы с максимальной стоимостью замены**
Найдите фильмы с самой высокой стоимостью замены, используя подзапрос. Выведите film_id, title и replacement_cost, отсортируйте по film_id.

```sql
SELECT film_id, title, replacement_cost
FROM film
WHERE replacement_cost = (SELECT MAX(replacement_cost) FROM film)
ORDER BY film_id;
```
