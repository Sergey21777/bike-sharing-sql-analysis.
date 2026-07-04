Анализ базы данных сервиса шеринга велосипедов на PostgreSQL
 
Цель проекта
Спроектировать структуру базы данных, связать таблицы между собой и написать SQL-запросы для извлечения бизнес-метрик.

Структура базы данных
1. `stations` — справочник станций (идентификатор, название, район, дата открытия).
2. `trips` — лог поездок пользователей (длительность, статус `completed`/`cancelled`, связь со станциями).
3. `maintenance` — история обслуживания и ремонта велосипедов (тип ремонта, стоимость).


1. Подсчет успешных поездок длительностью более 30 минут:
```sql
SELECT COUNT(*) AS completed_trips_count
FROM trips
WHERE status = 'completed'
  AND duration_min >= 30;
```

2.Поиск самого популярного района по количеству стартов:
```sql
SELECT s.district
FROM trips t
JOIN stations s ON t.start_station_id = s.station_id
WHERE t.status = 'completed'
GROUP BY s.district
ORDER BY COUNT(*) DESC, s.district ASC
LIMIT 1;
```

3. Расчет средней стоимости ремонта:
```sql
SELECT ROUND(AVG(cost), 2) AS avg_repair_cost
FROM maintenance
WHERE maintenance_type = 'repair';
```
