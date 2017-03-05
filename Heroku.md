# Tareas CRON

Hacer siempre antes:

`heroku run python manage.py migrate`


## Actualizar entradas RSS

`heroku run python manage.py runcrons "LTNews.cron.cron_update_rss"`