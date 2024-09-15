## Install the dependencies
- Web server ([Caddy](https://caddyserver.com/) works wonders)
- PHP 8.2 or higher with the following PHP Extensions: Ctype, cURL, DOM, Fileinfo, Filter, Hash, Mbstring, OpenSSL, PCRE, PDO, Session, Tokenizer, XML
- [Composer](https://getcomposer.org/)
- MySQL 5.7 or higher

## Clone the repository
Clone the repository.

```
git clone https://github.com/ITBible/msp-tools.git msp-tools
```

## Point your web server
You can use [this example](https://github.com/ITBible/msp-tools/wiki/Nginx-Config) to get a jump start on configuration.

## Edit your .env
To make configuration simple to start we have a few variables that are stored in the .env file that you can edit to update the common settings. You will also need to make sure to edit the `DB_` variables.

`APP_LOGO_URL` defines the location of the header image via full url.

`PASTE_URL` this defines what subdomain paste lives on as this is separated from your normal url. (e.g. if your domain is hub.itbible.org your paste could be paste.itbible.org or paste.hub.itbible.org).

`PASTE_EXPIRE_HOURS` defines how many hours you want to keep pastes in your database.

`PASTE_REQUIRE_TICKET` allows you to turn off the requirement of the ticket number when the user submits a paste.

```
...
APP_URL=https://hub.itbible.org
APP_LOGO_URL=https://itbible-assets.nyc3.cdn.digitaloceanspaces.com/icons/mark.png
...
PASTE_URL="https://paste.hub.itbible.com"
PASTE_EXPIRE_HOURS=72
PASTE_REQUIRE_TICKET=false
...
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=msp_tools
DB_USERNAME=msp
DB_PASSWORD=password
...
```

## Run the installation
Once the repository has been cloned navigate to the project folder and then run the following commands.

```
cp .env.example .env
php artisan key:generate
composer install
php artisan migrate
npm run build
php artisan msp:create-user
```

