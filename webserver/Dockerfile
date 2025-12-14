FROM php:8.2-fpm-alpine

RUN apk add --no-cache nginx && \
    docker-php-ext-install mysqli pdo pdo_mysql

RUN adduser -D appuser

COPY configfiles/default.conf /etc/nginx/http.d/default.conf

COPY webfiles/ /var/www/html/

RUN mkdir -p /run/nginx && \
    chown -R appuser:appuser /var/lib/nginx /var/log/nginx /run/nginx /var/www/html /etc/nginx/http.d/

USER appuser

EXPOSE 80
CMD ["sh", "-c", "php-fpm -D && nginx -g 'daemon off;'"]