ARG PHP_VERSION=8.4

FROM php:${PHP_VERSION}-alpine

ARG PHP_VERSION

COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

###########################################################################
# 使用者設定
###########################################################################
ARG PUID=1000
ENV PUID=${PUID}
ARG PGID=1000
ENV PGID=${PGID}

RUN addgroup -g ${PGID} laradock && \
    adduser -D -G laradock -u ${PUID} laradock

###########################################################################
# PHP 擴展
###########################################################################
RUN install-php-extensions \
        bcmath \
        curl \
        gd \
        igbinary \
        imagick \
        imap \
        mbstring \
        memcached \
        opcache \
        pcntl \
        pdo_mysql \
        redis \
        soap \
        sqlite3 \
        xmlrpc \
        xml \
        zip \
        opentelemetry \
        rdkafka \
        pdo_pgsql \
        pgsql \
        mongodb
        

###########################################################################
# ext-mongodb
# PHP8.5 安裝最新版
# PHP8.4 安裝 2.1.1
# PHP8.1~8.3 安裝 1.21.5
###########################################################################
# RUN if [ "${PHP_VERSION}" = "8.5" ]; then \
#         install-php-extensions mongodb; \
#     elif [ "${PHP_VERSION}" = "8.4" ]; then \
#         install-php-extensions mongodb-2.1.1; \
#     else \
#         install-php-extensions mongodb-1.21.5; \
#     fi

###########################################################################
# 系統依賴（supervisor 等）
###########################################################################
RUN apk --update add \
        supervisor \
    && rm -rf /var/cache/apk/*

###########################################################################
# Supervisor 設定
###########################################################################
COPY supervisord.conf /etc/supervisord.conf

###########################################################################
# 時區
###########################################################################
ARG TZ=UTC
ENV TZ=${TZ}

RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

###########################################################################
# Final
###########################################################################
RUN mkdir -p /var/www

WORKDIR /etc/supervisor/conf.d/

ENTRYPOINT ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisord.conf"]
