FROM postgres:15-alpine
COPY init-database.sql /docker-entrypoint-initdb.d/init.sql

# set environment variables

ENV POSTGRES_DB=nimc_db
ENV POSTGRES_USER=nimc_user
ENV POSTGRES_PASSWORD=nimc_password

EXPOSE 5431

