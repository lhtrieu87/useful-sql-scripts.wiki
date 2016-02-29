Welcome to the useful-sql-scripts wiki!

Get yesterday mid-night local time (SGT) - 2016-02-28 04:00:00UTC -> 2016-02-26 16:00:00UTC:
```
select concat((now() at time zone 'SGT' - interval '1 days')::date::timestamp, 'SGT')::timestamp with time zone;
```

Get day of week in local time:
```
select extract(DOW from now() at time zone 'SGT');
```

Get hour in local time:
```
select extract(hour from now() at time zone 'SGT');
```
