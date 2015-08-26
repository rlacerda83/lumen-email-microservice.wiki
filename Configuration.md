* Rename the .env.example file to .env.

```bash
mv .env.example .env
```

* Edit your .env file:

```
APP_ENV=local
APP_DEBUG=true
APP_KEY=key_32_characters

APP_LOCALE=en
APP_FALLBACK_LOCALE=en

DB_CONNECTION=mysql
DB_HOST=your_host
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_user
DB_PASSWORD=your_password

CACHE_DRIVER=array
SESSION_DRIVER=cookie
QUEUE_DRIVER=database

MAIL_DRIVER=smtp
MAIL_HOST=your_host
MAIL_PORT=smtp_port
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_password
MAIL_FROM_ADDRESS=your_email
MAIL_FROM_NAME=your_name
MAIL_SAVE=true or false
MAIL_SEND_TYPE=queue or now

# API CONFIGURATION
API_VENDOR=app
API_PREFIX=api
API_VERSION=v1
API_NAME=Service Email
API_CONDITIONAL_REQUEST=false
API_STRICT=false
API_DEFAULT_FORMAT=json
API_DEBUG=false
```
* Run migrations
```bash
- php artisan migrate:install
- php artisan migrate
```

[← Installation](https://github.com/rlacerda83/lumen-email-microservice/wiki/Installation) | [Usage →](https://github.com/rlacerda83/lumen-email-microservice/wiki/Rate-Limiting)