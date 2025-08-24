FROM php:8.3-fpm

# Install required system dependencies and PHP extensions
RUN apt-get update && apt-get install -y \
    git unzip libicu-dev libzip-dev zip libpq-dev curl \
    && docker-php-ext-install intl pdo pdo_pgsql zip opcache

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- \
    --install-dir=/usr/bin --filename=composer

# Set working directory
WORKDIR /var/www/html

# Install Symfony 7.2 skeleton directly into container
RUN composer create-project symfony/skeleton:"7.2.*" /var/www/html \
    && composer require symfony/webapp-pack \
    && composer require symfony/orm-pack \
    && composer require symfony/maker-bundle --dev \
    && composer require symfony/twig-bundle

# Expose PHP-FPM port
EXPOSE 9000

