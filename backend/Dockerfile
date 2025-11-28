FROM php:8.2-cli AS build
WORKDIR /app
COPY . .
FROM php:8.2-alpine
WORKDIR /var/www/html
RUN apk add --no-cache bash
RUN docker-php-ext-install pdo pdo_mysql
COPY --from=build /app .
ADD https://raw.githubusercontent.com/vishnubob/wait-for-it/master/wait-for-it.sh /wait-for-it.sh
RUN chmod +x /wait-for-it.sh
EXPOSE 8000

CMD ["php", "-S", "0.0.0.0:8000"]
