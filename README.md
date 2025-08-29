# HRC Project (Spring Boot WAR for Tomcat)

## Build
```bash
mvn clean package
```

This produces `target/hrcproject-0.0.1-SNAPSHOT.war`.

## Deploy to Tomcat
Copy the WAR to your Tomcat `webapps/` directory. Tomcat will expand it to context path `/hrcproject-0.0.1-SNAPSHOT`.

Example URL:
```
http://<EC2-Public-IP>:9090/hrcproject-0.0.1-SNAPSHOT/
```

### Make it root (optional)
Rename the WAR to `ROOT.war`, remove any existing `webapps/ROOT` directory, then redeploy to access at:
```
http://<EC2-Public-IP>:9090/
```
