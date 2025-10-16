FROM php:8.2-fpm

# outils système
RUN apt-get update && apt-get install -y \
    git unzip libicu-dev libzip-dev libonig-dev libxml2-dev \
    zip \
    && docker-php-ext-install intl pdo pdo_mysql zip opcache

# Composer (on récupère depuis l'image officielle composer)
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Xdebug
RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

WORKDIR /var/www/html
