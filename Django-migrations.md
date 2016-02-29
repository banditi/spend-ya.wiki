Для создания нового приложения в консоли наберите:

```sh
python manage.py startapp APP_NAME
```

Если созданное приложение требует изменения моделей (`APP_NAME/models.py`), то эти изменения надо смигрировать:

```sh
python manage.py makemigrations APP_NAME
```

После этой команды вы получите номер миграции, например 0001. Далее

```sh
python manage.py sqlmigrate APP_NAME 0001
python manage.py migrate
```

После того, как запушили изменения в `dev` ветку и приложение раскатилось в Хероку, надо смигрировать базу в Хероку:

```sh
heroku run python manage.py migarte --app APP_NAME_ON_HEROKU
```
