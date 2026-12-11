# https://hub.docker.com/_/php/tags?page=1&name=8.6
FROM php:8.6.0-fpm-alpine

LABEL maintainer="wunder.io"
LABEL org.label-schema.name="PHP-FPM for Silta environments" \
      org.label-schema.description="PHP-FPM and common plugins for Silta environments"

# Enable community repo (required for libmcrypt, yaml, and gnu-libiconv)
RUN echo "https://dl-cdn.alpinelinux.org/alpine/v$(cut -d. -f1-2 /etc/alpine-release)/community" \
    >> /etc/apk/repositories

# Upgrade base image packages to their latest patched versions
RUN apk upgrade --no-cache

RUN apk add --update --no-cache bash openssh-client rsync ssmtp tini \
    # Install MariaDB Connector/C
    mariadb-connector-c \
    # Install mariadb client
    mariadb-client \
    # Install GNU version of utilities
    findutils coreutils netcat-openbsd \
    # Install pv to show import progress
    pv \
    # libldap for ldap php extension
    libldap \
    libpng \
    libjpeg \
    libjpeg-turbo \
    gettext \
    libzip \
    libmcrypt \
    # Base image has vulnerable brotli-libs (CVE-2026-111497).
    "brotli-libs>=1.2.1-r0" \
    # Base image has old version of libxml2.
    libxml2 \
    libxslt \
    libgcrypt \
    libwebp \
    libavif \
    yaml \
    tzdata \
    # Base image has old version of openssl.
    openssl

# PHP modules and build dependencies
RUN apk add --no-cache \
        fcgi \
        imagemagick imagemagick-libs \
        graphicsmagick \
        libmemcached \
    && apk add --no-cache --virtual .phpize-deps $PHPIZE_DEPS \
        libtool \
        openldap-dev \
        zlib-dev \
        libzip-dev \
        # memcached
        libmemcached-dev \
        # for gd
        libpng-dev \
        jpeg-dev \
        libjpeg-turbo-dev \
        freetype-dev \
        # for gettext
        gettext-dev \
        # for mcrypt
        libmcrypt-dev \
        # for soap
        libxml2-dev \
        # for xsl
        libxslt-dev \
        libgcrypt-dev \
        # for webp
        libwebp-dev \
        # for avif
        libavif-dev \
        postgresql-dev \
        # for yaml
        yaml-dev \
        # for imagemagick
        imagemagick-dev \
        # https://github.com/php/php-src/issues/8681#issuecomment-1144062769
        # https://github.com/docker-library/php/issues/888
        linux-headers \
    # Build PECL extensions from GitHub sources (pecl.php.net downloads are unreliable)
    # None of these has a stable release that builds on PHP 8.6 yet (removed XtOffsetOf,
    # zval_dtor, INI_STR; changed php_verror()). phpredis is pinned to the 6.4.0 release
    # candidate, the rest to master commits with the fixes (Imagick/imagick#795,
    # php/pecl-file_formats-yaml#109, php-memcached-dev/php-memcached#580).
    # Switch back to stable release tags once they are out.
    && docker-php-source extract \
    && for ext in \
        apcu=https://github.com/krakjoe/apcu/archive/5f76aa6322da038885e4eeb2b59f9708a4266206.tar.gz \
        imagick=https://github.com/Imagick/imagick/archive/beb205e08dc3f716f10913e80bf99136fa33d036.tar.gz \
        redis=https://github.com/phpredis/phpredis/archive/refs/tags/6.4.0RC3.tar.gz \
        yaml=https://github.com/php/pecl-file_formats-yaml/archive/a77fb491dd4614290db8e56e87bd3b03b3e8fd01.tar.gz \
        memcached=https://github.com/php-memcached-dev/php-memcached/archive/0b52d3657140750fa0eddd20cdbfc6edc8fbdadd.tar.gz \
    ; do \
        mkdir -p "/usr/src/php/ext/${ext%%=*}" \
        && curl -fsSL "${ext#*=}" | tar -xz --strip-components=1 -C "/usr/src/php/ext/${ext%%=*}" \
        || exit 1; \
    done \
    && docker-php-ext-install -j$(nproc) apcu imagick redis yaml memcached \
    && docker-php-ext-install ldap \
    && docker-php-ext-configure gd --with-webp --with-jpeg --with-freetype --with-avif \
    && docker-php-ext-install -j$(nproc) bcmath gd gettext mysqli pdo_mysql soap sockets xsl zip \
    # https://github.com/php/php-src/issues/20557
    # https://github.com/php/php-src/pull/20558
    # && docker-php-ext-install -j$(nproc) opcache \
    && docker-php-source delete \
    && apk del .phpize-deps

# Use GNU Iconv
RUN apk add gnu-libiconv --update-cache --allow-untrusted
ENV LD_PRELOAD="/usr/lib/preloadable_libiconv.so php"

# Backwards-compatibility for projects using an older location.
RUN rm -rf /var/www/html \
	&& ln -s /app /var/www/html

# Add Smile-SA/gdpr-dump for sanitized reference data creation.
ENV SA_GDPR_DUMP_VERSION=5.0.7
RUN wget https://github.com/Smile-SA/gdpr-dump/releases/download/${SA_GDPR_DUMP_VERSION}/gdpr-dump.phar -O /usr/local/bin/gdpr-dump \
    && chmod +x /usr/local/bin/gdpr-dump \
    && gdpr-dump --version

# Clean up
RUN rm -rf /tmp/* /var/cache/apk/*

ENV TMPDIR=/tmp \
    TMP=/tmp \
    HOME=/silta \
    ENV=/silta/.bashrc \
    BASH_ENV=/silta/.bashrc

COPY config/ssmtp.conf /etc/ssmtp/ssmtp.conf

RUN set -ex; \
    # Create directory for shared files
    mkdir -p -m a+w /app/web/sites/default/files; \
    mkdir -p -m a+w /app/private; \
    mkdir -p -m a+w /app/reference-data; \
    chown -R www-data:www-data /app; \
    # Allow fpm to write in config
    chmod -R o+w /usr/local/etc; \
    chmod 766 /etc/ssmtp/ssmtp.conf

RUN mkdir /etc/drush

COPY config/ldap.conf /etc/openldap/ldap.conf
COPY config/www.fpm.conf /usr/local/etc/php-fpm.d/www.fpm.conf
COPY config/w-php-defaults.ini /usr/local/etc/php/conf.d/w-php-defaults.ini
COPY config/drush.yml /etc/drush/drush.yml
COPY config/mariadb-client.cnf /etc/my.cnf.d/mariadb-client.cnf
COPY silta /silta
COPY silta/entrypoints/10-env.sh /etc/profile.d/10-env.sh

# Replaces drush launcher with a static path
ENV PATH="$PATH:/app/vendor/drush/drush/"
RUN echo $PATH

WORKDIR /app/

ENTRYPOINT [ "/sbin/tini", "--", "/silta/entrypoint.sh" ]
CMD ["php-fpm", "-F", "-R"]
