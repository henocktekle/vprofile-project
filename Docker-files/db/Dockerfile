
FROM mysql:8.0.33

LABEL "project"="vProfile"
LABEL "version"="2.0"
LABEL "description"="MySQL database for vProfile project"
LABEL "maintainer"="htekle"

COPY ./db_backup.sql /docker-entrypoint-initdb.d/
EXPOSE 3306
CMD ["mysqld"]
VOLUME /var/lib/mysql
