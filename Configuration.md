## Basic configuration

The only required option is the Email aka Username to your TGTG account.

A minimalistic configuration could look like this:

```ini
[TGTG]
Username = my_mail@example.com
```

This config will start the scanner and lead you through the login process.
After the successful login, you will see changes in the available amounts of your favorite magic bags in the console window.

## Variables

Some of the following options allow the inclusion of special variables that contain item (magic bag) information.

Example to include the display name of the item: `${{display_name}}`

Variables with the `locale` property are affected by the `locale` option and returned in the given language.

| variable           | description                         | example                                                                                                | locale |
| ------------------ | ----------------------------------- | ------------------------------------------------------------------------------------------------------ | ------ |
| item\_id           | unique identifier of the item       | `774625`                                                                                               |        |
| items\_available   | number of available items           | `2`                                                                                                    |        |
| display\_name      | name of the item as in the APP      | `Chutney Indian Food - Hamburg – Europapassage 2.OG`                                                   |        |
| description        | item description                    | `Rette eine Magic Bag mit leckerem indischen Essen.`                                                   |        |
| price              | item price                          | `3.20`                                                                                                 |        |
| previous\_price    | previous item price                 | `3.40`                                                                                                 |        |
| price\_drop        | recent price drop                   | `YES`                                                                                                  |        |
| value              | item value                          | `9.60`                                                                                                 |        |
| currency           | price/value currency                | `EUR`                                                                                                  |        |
| pickupdate         | formatted string                    | `tomorrow, 18:00 - 21:50`                                                                              | YES    |
| favorite           | is favorite                         | `YES` or `NO`                                                                                          |        |
| rating             | overall rating                      | `3.3`                                                                                                  |        |
| buffet             | is buffet                           | `YES` or `NO`                                                                                          |        |
| item\_category     |                                     | `MEAL`                                                                                                 |        |
| item\_name         |                                     |                                                                                                        |        |
| packaging\_option  |                                     | `BAG_ALLOWED`                                                                                          |        |
| pickup\_location   |                                     | `Ballindamm 40, 20095 Hamburg, Deutschland`                                                            |        |
| store\_name        |                                     | `Chutney Indian Food`                                                                                  |        |
| item\_logo         | item logo url                       | `https://tgtg-mkt-cms-prod.s3.eu-west-1.amazonaws.com/13512/TGTG_Icon_White_Cirle_1988x1988px_RGB.png` |        |
| item\_cover        | item cover url                      | `https://images.tgtg.ninja/standard_images/GENERAL/other1.jpg`                                         |        |
| scanned\_on        | timestamp when the item was scanned | `2023-02-14 20:43:21`                                                                                  |        |
| item\_logo\_bytes  | item logo as data blob              |                                                                                                        |        |
| item\_cover\_bytes | item cover as data blob             |                                                                                                        |        |
| link               | url of the item                     | `https://share.toogoodtogo.com/item/774625`                                                            |        |
| distance\_walking  | walking distance from home          | `5.9 km`                                                                                               | YES    |
| distance\_driving  | driving distance from home          | `8 km`                                                                                                 | YES    |
| distance\_transit  | transit distance from home          | `8 km`                                                                                                 | YES    |
| distance\_biking   | biking distance from home           | `6.1 km`                                                                                               | YES    |
| duration\_walking  | walking duration from home          | `1 hour`                                                                                               | YES    |
| duration\_driving  | driving duration from home          | `20 minutes`                                                                                           | YES    |
| duration\_transit  | transit duration from home          | `45 minutes`                                                                                           | YES    |
| duration\_biking   | biking duration from home           | `30 minutes`                                                                                           | YES    |

## Cron Scheduler

For formatting support see: <https://crontab.guru/#*_12-14_*_*_1-5>

You can combine multiple crons as semicolon separated list.

## Available options

### \[MAIN] / general settings

| config.ini      | environment       | description                                                                       | default     |
| --------------- | ----------------- | --------------------------------------------------------------------------------- | ----------- |
| Debug           | DEBUG             | enable debugging mode                                                             | `false`     |
| SleepTime       | SLEEP\_TIME       | time between two consecutive scans in seconds                                     | `60`        |
| ScheduleCron    | SCHEDULE\_CRON    | run only on schedule                                                              | `* * * * *` |
| ItemIDs         | ITEM\_IDS         | **Depreciated!** comma-separated list of additional (none favorite) items to scan |             |
| Metrics         | METRICS           | enable Prometheus metrics HTTP server                                             | `false`     |
| MetricsPort     | METRICS\_PORT     | port for metrics server                                                           | `8000`      |
| DisableTests    | DISABLE\_TESTS    | disable test notifications on startup                                             | `false`     |
| Quiet           | QUIET             | minimal console output                                                            | `false`     |
| Locale          | LOCALE            | localization                                                                      | `en_US`     |
| TimeFormat      | TIME\_FORMAT      | 12h or 24h                                                                        | `24h`       |
| PriceMonitoring | PRICE\_MONITORING | Send notifications on price drops                                                 | `false`     |
| Activity        | ACTIVITY          | show running indicator (always disabled in docker)                                | `true`      |
| Port            | PORT              | Port for Login Process Webserver. (Defaults to random free port)                  | `0`         |
|                 | TZ                | timezone for docker based setups, e.g. `Berlin/Europe`                            |             |
|                 | UID               | set user id for docker container                                                  | `1000`      |
|                 | GID               | set group id for docker container                                                 | `1000`      |

### \[TGTG] / TGTG account

| config.ini          | environment                   | description                             | default | required |
| ------------------- | ----------------------------- | --------------------------------------- | ------- | :------: |
| Username            | TGTG\_USERNAME                | email connected to your TGTG Account    |         |    YES   |
| AccessToken         | TGTG\_ACCESS\_TOKEN           | TGTG API access token                   |         |          |
| RefreshToken        | TGTG\_REFRESH\_TOKEN          | TGTG API refresh token                  |         |          |
| Datadome            | TGTG\_DATADOME                | TGTG API datadome protection cookie     |         |          |
| Timeout             | TGTG\_TIMEOUT                 | timeout for API requests                | `60`    |          |
| AccessTokenLifetime | TGTG\_ACCESS\_TOKEN\_LIFETIME | access token lifetime in seconds        | `14400` |          |
| MaxPollingTries     | TGTG\_MAX\_POLLING\_TRIES     | max polling retries during login        | `24`    |          |
| PollingWaitTime     | TGTG\_POLLING\_WAIT\_TIME     | time between polling retries in seconds | `5`     |          |
| APKVersion          | TGTG\_APK\_VERSION            | APK Version used in User Agent Header   | latest  |          |
| UserAgent           | TGTG\_USER\_AGENT             | Fixed User Agent Header                 | auto    |          |

### \[LOCATION] / Location settings

| config.ini       | environment                      | description                                             | default | required if enabled | variables |
| ---------------- | -------------------------------- | ------------------------------------------------------- | ------- | :-----------------: | :-------: |
| Enabled          | LOCATION                         | enable location service                                 | `false` |                     |           |
| GoogleMapsAPIKey | LOCATION\_GOOGLE\_MAPS\_API\_KEY | API key for google maps service                         |         |         YES         |           |
| OriginAddress    | LOCATION\_ORIGIN\_ADDRESS        | origin for distance calculation, e.g. your home address |         |         YES         |           |

### \[CONSOLE] / Console Notifier

| config.ini | environment   | description                          | default                                                                | required if enabled | variables |
| ---------- | ------------- | ------------------------------------ | ---------------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled    | CONSOLE       | enable console notifications         | `false`                                                                |                     |           |
| Body       | CONSOLE\_BODY | message body                         | `${{scanned_on}} ${{display_name}} - new amount: ${{items_available}}` |                     |    YES    |
| Cron       | CONSOLE\_CRON | enable notification only on schedule | `* * * * *`                                                            |                     |           |

### \[SMTP] / SMTP Notifier

| config.ini        | environment                 | description                                                                      | default                                                           | required if enabled | variables |
| ----------------- | --------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled           | SMTP                        | enable SMTP notifications                                                        | `false`                                                           |                     |           |
| Host              | SMTP\_HOST                  | SMTP server host                                                                 | `smtp.gmail.com`                                                  |                     |           |
| Port              | SMTP\_PORT                  | SMTP server port                                                                 | `587`                                                             |                     |           |
| TLS               | SMTP\_TLS                   | enable TLS                                                                       | `true`                                                            |                     |           |
| SSL               | SMTP\_SSL                   | enable SSL                                                                       | `false`                                                           |                     |           |
| Timeout           | SMTP\_TIMEOUT               | set timeout in seconds                                                           | 60                                                                |                     |           |
| Username          | SMTP\_USERNAME              | login username                                                                   |                                                                   |                     |           |
| Password          | SMTP\_PASSWORD              | login password                                                                   |                                                                   |                     |           |
| Sender            | SMTP\_SENDER                | email sender                                                                     |                                                                   |                     |           |
| Recipients        | SMTP\_RECIPIENTS            | email recipients                                                                 |                                                                   |         YES         |           |
| RecipientsPerItem | SMTP\_RECIPIENTS\_PER\_ITEM | email recipients per item as JSON `{"ItemId_1": ["mail@example.com", ...], ...}` |                                                                   |                     |           |
| Subject           | SMTP\_SUBJECT               | email subject                                                                    | `New Magic Bags`                                                  |                     |    YES    |
| Body              | SMTP\_BODY                  | email html body                                                                  | `<b>${{display_name}}</b> </br> New Amount: ${{items_available}}` |                     |    YES    |
| Cron              | SMTP\_CRON                  | enable notification only on schedule                                             | `* * * * *`                                                       |                     |           |

### \[PUSHSAFER] / Pushsafer Notifier

| config.ini | environment            | description                                                 | default     | required if enabled | variables |
| ---------- | ---------------------- | ----------------------------------------------------------- | ----------- | :-----------------: | :-------: |
| Enabled    | PUSHSAFER              | enable Pushsafer notifications                              | `false`     |                     |           |
| Key        | PUSHSAFER\_KEY         | Pushsafer API key                                           |             |         YES         |           |
| DeviceIDs  | PUSHSAFER\_DEVICE\_IDS | Pushsafer device IDs, comma seperated list for multiple IDs |             |         YES         |           |
| Cron       | PUSHSAFER\_CRON        | enable notification only on schedule                        | `* * * * *` |                     |           |

### \[IFTTT] / IFTTT Notifier

| config.ini | environment    | description                          | default                                                                                  | required if enabled | variables |
| ---------- | -------------- | ------------------------------------ | ---------------------------------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled    | IFTTT          | enable IFTTT notifications           | `false`                                                                                  |                     |           |
| Event      | IFTTT\_EVENT   | IFTTT webhook event                  |                                                                                          |         YES         |           |
| Key        | IFTTT\_KEY     | IFTTT webhook key                    |                                                                                          |         YES         |           |
| Body       | IFTTT\_BODY    | JSON message body                    | `{"value1": "${{display_name}}", "value2": ${{items_available}}, "value3": "${{link}}"}` |                     |    YES    |
| Timeout    | IFTTT\_TIMEOUT | timeout for API requests             | 60                                                                                       |                     |           |
| Cron       | IFTTT\_CRON    | enable notification only on schedule | `* * * * *`                                                                              |                     |           |

### \[TELEGRAM] / Telegram Notifier

| config.ini       | environment                  | description                              | default                                                                                                                 | required if enabled | variables |
| ---------------- | ---------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled          | TELEGRAM                     | enable Telegram notifications            | `false`                                                                                                                 |                     |           |
| Token            | TELEGRAM\_TOKEN              | Telegram Bot token                       |                                                                                                                         |         YES         |           |
| ChatIDs          | TELEGRAM\_CHAT\_IDS          | comma-separated list of chat ids         |                                                                                                                         |                     |           |
| Body             | TELEGRAM\_BODY               | message body                             | `*${{display_name}}* \n*Available*: ${{items_available}}\n*Price*: ${{price}} ${{currency}}\n*Pickup*: ${{pickupdate}}` |                     |    YES    |
| DisableCommands  | TELEGRAM\_DISABLE\_COMMANDS  | disable bot commands                     | `false`                                                                                                                 |                     |           |
| OnlyReservations | TELEGRAM\_ONLY\_RESERVATIONS | only send notifications for reservations | `false`                                                                                                                 |                     |           |
| ReserveButton    | TELEGRAM\_RESERVE\_BUTTON    | show Reserve button on bag notifications | `true`                                                                                                                  |                     |           |
| Timeout          | TELEGRAM\_TIMEOUT            | timeout for telegram API requests        | 60                                                                                                                      |                     |           |
| Cron             | TELEGRAM\_CRON               | enable notification only on schedule     | `* * * * *`                                                                                                             |                     |           |

#### Note on Markdown V2

As of Version 1.17.0 the Telegram Notifier uses the Markdown V2 parser of the Telegram API.
This requires all special markdown characters, that should not be parsed as markdown commands,
to be escaped with a preceding `\`.
The special characters are `_`, `*`, `[`, `]`, `(`, `)`, `~`, `` ` ``, `>`, `#`, `+`, `-`, `=`, `|`, `{`, `}`, `.` and `!`.

### \[APPRISE] / Apprise Notifier

For details on the service URL configuration see <https://github.com/caronc/apprise>.

| config.ini | environment    | description                          | default                                                            | required if enabled | variables |
| ---------- | -------------- | ------------------------------------ | ------------------------------------------------------------------ | :-----------------: | :-------: |
| Enabled    | APPRISE        | enable Apprise notifications         | `false`                                                            |                     |           |
| URL        | APPRISE\_URL   | Service URL                          |                                                                    |         YES         |           |
| Title      | APPRISE\_TITLE | Notification title                   | `New Magic Bags`                                                   |                     |    YES    |
| Body       | APPRISE\_BODY  | Notification body                    | `${{display_name}} - new amount: ${{items_available}} - ${{link}}` |                     |    YES    |
| Cron       | APPRISE\_CRON  | enable notification only on schedule | `* * * * *`                                                        |                     |           |

### \[NTFY] / Ntfy Notifier

| config.ini | environment    | description                                              | default                                                                   | required if enabled | variables |
| ---------- | -------------- | -------------------------------------------------------- | ------------------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled    | NTFY           | enable Ntfy notifications                                | `false`                                                                   |                     |           |
| Server     | NTFY\_SERVER   | Ntfy server URL                                          | `https://ntfy.sh`                                                         |         YES         |           |
| Topic      | NTFY\_TOPIC    | Ntfy topic                                               |                                                                           |         YES         |           |
| Title      | NTFY\_TITLE    | Notification title                                       | `New TGTG items`                                                          |                     |    YES    |
| Message    | NTFY\_MESSAGE  | Notification message                                     | `${{display_name}} - New Amount: ${{items_available}} - ${{itelinkm_id}}` |                     |    YES    |
| Priority   | NTFY\_PRIORITY |                                                          | `default`                                                                 |                     |           |
| Tags       | NTFY\_TAGS     | comma-separated list of tags                             | `shopping,tgtg`                                                           |                     |    YES    |
| Click      | NTFY\_CLICK    | URL to open on click                                     | `${{link}}`                                                               |                     |    YES    |
| Username   | NTFY\_USERNAME | auth username                                            |                                                                           |                     |           |
| Password   | NTFY\_PASSWORD | auth password                                            |                                                                           |                     |           |
| Token      | NTFY\_TOKEN    | auth token, only used if username and password are empty |                                                                           |                     |           |
| Timeout    | NTFY\_TIMEOUT  | timeout for Ntfy requests                                | 60                                                                        |                     |           |
| Cron       | NTFY\_CRON     | enable notification only on schedule                     | `* * * * *`                                                               |                     |           |

### \[WEBHOOK] / Webhook Notifier

| config.ini | environment       | description                          | default      | required if enabled | variables |
| ---------- | ----------------- | ------------------------------------ | ------------ | :-----------------: | :-------: |
| Enabled    | WEBHOOK           | enable Webhook notifications         | `false`      |                     |           |
| URL        | WEBHOOK\_URL      | webhook endpoint                     |              |         YES         |           |
| Method     | WEBHOOK\_METHOD   | request method                       | `POST`       |                     |           |
| Body       | WEBHOOK\_BODY     | request body                         | `''`         |                     |    YES    |
| Type       | WEBHOOK\_TYPE     | request content type                 | `text/plain` |                     |           |
| Headers    | WEBHOOK\_HEADERS  | additional request headers as JSON   | `{}`         |                     |           |
| Username   | WEBHOOK\_USERNAME | basic authentication username        |              |                     |           |
| Password   | WEBHOOK\_PASSWORD | basic authentication password        |              |                     |           |
| Timeout    | WEBHOOK\_TIMEOUT  | request timeout                      | `60`         |                     |           |
| Cron       | WEBHOOK\_CRON     | enable notification only on schedule | `* * * * *`  |                     |           |

### \[DISCORD] / Discord Notifier

| config.ini      | environment                | description                          | default                                                                                                                | required if enabled | variables |
| --------------- | -------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | :-----------------: | :-------: |
| Enabled         | DISCORD                    | enable Discord notifications         | `false`                                                                                                                |                     |           |
| Prefix          | DISCORD\_PREFIX            | Prefix, that bot should react to     | `!`                                                                                                                    |                     |           |
| Token           | DISCORD\_TOKEN             | auth token                           |                                                                                                                        |         YES         |           |
| Channel         | DISCORD\_CHANNEL           | enable Discord notifications         |                                                                                                                        |                     |           |
| Body            | DISCORD\_BODY              | Notification body                    | `*${{display_name}}*\n*Available*: ${{items_available}}\n*Price*: ${{price}} ${{currency}}\n*Pickup*: ${{pickupdate}}` |                     |    YES    |
| DisableCommands | DISCORD\_DISABLE\_COMMANDS | disable bot commands                 | `false`                                                                                                                |                     |           |
| Cron            | DISCORD\_CRON              | enable notification only on schedule | `* * * * *`                                                                                                            |                     |           |

#### Setting up a Discord Bot

Register an application and associated bot user for use with TGTG scanner at <https://discord.com/developers/applications>.
For details on how to set up see
<https://realpython.com/how-to-make-a-discord-bot-python/#how-to-make-a-discord-bot-in-the-developer-portal>.
The bot will send notifications to a specific channel. To obtain the channel ID, see
<https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID>.
