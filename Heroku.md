# Tareas CRON

Hacer siempre antes:

`heroku run python manage.py migrate`

`heroku pg:reset DATABASE_URL`


## Actualizar entradas RSS

`heroku run python manage.py runcrons "LTNews.cron.cron_update_rss"`