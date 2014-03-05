## Important convention
Dbpatch sorts patches by file name, so it's important to use some convention in file names.

**Recommend convention:**
Use file name pattern like this `patchXXXX-NAME.sql`.  
Where `XXXX` part is four digit number and `NAME` is a patch title.

## Two methods of configuration
There are two different methods how you can configure dbpatch plugin.
* With pom.xml only
* With a properties file

If you are going to use this software without maven choose the 2nd option.

## Option 1: With pom.xml only
Put all necessary configuration into your _pom.xml_ file.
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

## Option 2: With a properties file
 1. Put basic configuration tamplete into your _pom.xml_ file.
```xml
<plugin>
     <groupId>org.jsoftware</groupId>
     <artifactId>dbpatch</artifactId>
     <version>3.3</version>
 <configuration>
     <configFile>dbpatch.properties</configFile> <!-- path to configuration file by default classpath:dbpatch.properties -->
     <selectedConfiguration>mydbconf</selectedConfiguration> <!-- database configuration, see dbpatch.properties file -->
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
 1. Create _dbpatch.properties_ file. 

## Properties file syntax



