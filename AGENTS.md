# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

cl-picture is a Java/Spring MVC WAR application for e-commerce product image management (upload, thumbnail generation, viewing, deletion). It deploys on Tomcat and depends on the external [cl-privilege](https://github.com/pumadong/cl-privilege) project for auth/authorization via Dubbo RPC.

### Prerequisites (installed in environment)

- **Java 8** (`JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`) — project uses Spring 4.0.6 / Servlet 2.5, incompatible with Java 11+.
- **Maven 3.8+** — build tool.
- **Tomcat 8.5** at `/opt/tomcat` (port 10004).
- **ZooKeeper 3.4** at `/opt/zookeeper` (port 2181) — Dubbo service registry.

### SNAPSHOT Dependencies (not in Maven Central)

Two SNAPSHOT artifacts must be in the local Maven repo (`~/.m2/repository`) before building:

1. **`cl:privilege-api:1.0.0-SNAPSHOT`** — built from `https://github.com/pumadong/cl-privilege` (modules: `privilege-model`, `privilege-api`).
   ```
   cd /tmp && git clone https://github.com/pumadong/cl-privilege.git
   cd cl-privilege && JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn install -pl privilege-model,privilege-api -am -DskipTests
   ```
2. **`org.jasig.cas.client:cas-client-core:3.2.1-SNAPSHOT`** — the release 3.2.1 jar from Maven Central installed as the SNAPSHOT version:
   ```
   wget -q -O /tmp/cas-client-core-3.2.1.jar https://repo.maven.apache.org/maven2/org/jasig/cas/client/cas-client-core/3.2.1/cas-client-core-3.2.1.jar
   wget -q -O /tmp/cas-client-core-3.2.1.pom https://repo.maven.apache.org/maven2/org/jasig/cas/client/cas-client-core/3.2.1/cas-client-core-3.2.1.pom
   JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn install:install-file -DgroupId=org.jasig.cas.client -DartifactId=cas-client-core -Dversion=3.2.1-SNAPSHOT -Dpackaging=jar -Dfile=/tmp/cas-client-core-3.2.1.jar -DpomFile=/tmp/cas-client-core-3.2.1.pom
   ```

### Build

```
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn clean install -DskipTests
```

### Test

No automated tests exist in this project (`mvn test` reports "No tests to run").

### Running the Application

1. **Start ZooKeeper:**
   ```
   JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 /opt/zookeeper/bin/zkServer.sh start
   ```
2. **Deploy WAR to Tomcat:**
   ```
   cp picture-server/target/picture-server-1.0.0-SNAPSHOT.war /opt/tomcat/webapps/picture-server.war
   ```
3. **Start Tomcat:**
   ```
   JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 /opt/tomcat/bin/catalina.sh run
   ```
4. **App URL:** `http://127.0.0.1:10004/picture-server/`

### Key Gotchas

- Tomcat `server.xml` is configured for port **10004** (not the default 8080) to match `config.properties`.
- The `/controller/*` paths require CAS SSO login. Without a running CAS server at `127.0.0.1:8080/cas`, these paths redirect but cannot complete auth.
- The `/upload.op` and `/delete.op` endpoints do NOT require CAS auth and can be used to test image upload/delete functionality directly.
- Image storage location is `/work/pics/c/` — this directory must exist and be writable.
- The Dubbo consumer config has `check="false"`, so the app starts even without the cl-privilege service running. However, any `/controller/*` action will fail at runtime because `IPrivilegeBaseApiService` calls will throw.
