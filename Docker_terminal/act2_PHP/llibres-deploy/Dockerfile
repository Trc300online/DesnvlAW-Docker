FROM php:8.2-apache

# Instal·lar extensions necessàries per PDO MySQL
RUN docker-php-ext-install pdo pdo_mysql

# Activar mod_rewrite (opcional però recomanat en PHP)
RUN a2enmod rewrite
