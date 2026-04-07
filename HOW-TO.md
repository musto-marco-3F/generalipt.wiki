== COMANDO PER PULIRE LA CACHE

Passi da fare per pulire la cache su un ambiente:

* Sostituire l'url utilizzando quello del ambiente corretto.
* Sostituire il token presente nell’header Authorization con uno valido.
* Eseguire il seguente comando da terminale (bash):
----
curl --location 'https://insurance.dev1-pt.iiab.generali.com/iiab-gel/api/rest/admin/cache/clear' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCIsImFsZ0VudW0iOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOi8vd3d3LnJnaWdyb3VwLmNvbSIsInN1YiI6IlVTRVJfVEVTVF9HUFQiLCJhdWQiOiJQYXNzUG9ydGFsIiwiZXhwIjoxNzc1NTgwMjA5fQ.e99_OmMQDb3MQ_JuUqci4DuGBpMt-kb37Irv1A7ynP8'
----