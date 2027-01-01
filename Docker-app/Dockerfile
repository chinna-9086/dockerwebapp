FROM tomcat:8-jre11

# Remove default Tomcat applications
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy WAR file and deploy it as ROOT application
COPY target/vprofile-v3.war /usr/local/tomcat/webapps/ROOT.war

# Start Tomcat in the foreground
CMD ["catalina.sh", "run"]
