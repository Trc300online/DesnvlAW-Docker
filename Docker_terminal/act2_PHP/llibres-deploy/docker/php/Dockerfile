FROM php:8.1-apache

# instal·lem dependències per a pdo_mysql i mysqli
RUN apt-get update && apt-get install -y \
    default-mysql-client \
    unzip \
 && docker-php-ext-install mysqli pdo pdo_mysql \
 && a2enmod rewrite

# Permetre .htaccess (AllowOverride All) — fem un petit reemplaçament del conf per defecte
RUN sed -ri 's/AllowOverride None/AllowOverride All/g' /etc/apache2/apache2.conf

# copiar/crear un directori per a site (no cal fer COPY si muntem volum)
WORKDIR /var/www/html
