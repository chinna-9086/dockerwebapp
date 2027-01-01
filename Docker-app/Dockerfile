FROM tomcat:9.0-jdk11

RUN rm -rf /usr/local/tomcat/webapps/*

COPY target/vprofile-v3.war /usr/local/tomcat/webapps/ROOT.war

CMD ["catalina.sh", "run"]
