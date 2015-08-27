## Config Files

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

## Config Queue

It can run the queues in two ways:
- With crontab
- With supervisord

If you use Ubuntu, you can run the install.sh file.
The installer will update the project dependencies and configure the queue in the way you want.

### Manual Instalattion

### Crontab
Run `crontab -e` in terminal and add this line:
`* * * * * php /path/project/artisan schedule:run 1>> /dev/null 2>&1`


### Supervisord
Install supervisord `sudo apt-get install -y supervisor`
Create a conf file in `/etc/supervisor/conf.d` and add the following lines:

```
[program:service-email-queue-listen]
command=php /path/project/artisan queue:listen --sleep=3 --tries=3 --daemon
user=your_user
process_name=%(program_name)s_%(process_num)d
directory=/path/project
stdout_logfile=/path/project/storage/logs/service.email.log
redirect_stderr=true
autostart=true
autorestart=true
startretries=3
numprocs=2
``` 

[← Installation](https://github.com/rlacerda83/lumen-email-microservice/wiki/Installation) | [Usage →](https://github.com/rlacerda83/lumen-email-microservice/wiki/Rate-Limiting)