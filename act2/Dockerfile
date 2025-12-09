FROM php:8.2-apache

# Instal·lem extensions necessàries
RUN docker-php-ext-install mysqli pdo pdo_mysql

# Habilitem mod_rewrite si més endavant fas rutes amigables
RUN a2enmod rewrite

COPY llibres.conf /etc/apache2/sites-available/llibres.conf
RUN a2ensite llibres.conf

# Apache ja s'inicia automàticament

