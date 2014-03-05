## Two methods
There are two different methods how you can configure dbpatch plugin.
* With a properties file
* With pom.xml only

If you are going to use this software without maven choose the first option.

## Option 1: With a properties file


## Option 2: With pom.xml only
```xml
<plugin>
     <groupId>org.jsoftware</groupId>
     <artifactId>dbpatch</artifactId>
     <version>3.3</version>
 <configuration>
     <conf>
          <!-- put all configuration properties from properties file here -->
          <driverClass>org.postgresql.Driver</driverClass>
          <jdbcUri>jdbc:postgresql://localhost/my_db</jdbcUri>
          <username>db_username</username>
          <password>db_password</password>
          <patchDirs>dbpatches/main,dbpatches/testing</patchDirs>
          <!-- other properties -->
     </conf>
 </configuration>
 <dependencies>
    <dependency> <!-- Jdbc driver required to make connection to your database -->
        <groupId>postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>8.4-701.jdbc4</version>
    </dependency>
 </dependencies>
 </plugin>
```