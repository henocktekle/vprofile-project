FROM nginx:latest

LABEL "project"="vProfile"
LABEL "version"="2.0"
LABEL "description"="MySQL database for vProfile project"
LABEL "maintainer"="htekle"

RUN rm -rf /etc/nginx/conf.d/default.conf
COPY ./nginvproapp.conf /etc/nginx/conf.d/nginvproapp.conf