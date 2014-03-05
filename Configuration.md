## Important convention
Dbpatch sorts patches by file name, so it's important to use some convention in file names.

**Recommend convention:**
Use file name pattern like this `XXXX-NAME.sql`.  
Where `XXXX` part is four digit number and `NAME` is a patch title.

## Two methods of configuration
There are two different methods how you can configure dbpatch plugin.
* [Option 1](#wiki-option-1-with-pomxml-only) - with pom.xml only
* [Option 2](#wiki-option-2-with-a-properties-file) with a properties file

If you are going to use this software without maven choose the 2nd option.  
Example [how to use it](./docs/configuration-example/option1) without maven.

## Option 1: With pom.xml only
 * Put all necessary configuration into your _pom.xml_ file.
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
Working [example](./docs/configuration-example/option1).

## Option 2: With a properties file
 * Put basic configuration template into your _pom.xml_ file.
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
 * Create _dbpatch.properties_ file. Described [below](#wiki-properties-file).  
Working [example](./docs/configuration-example/option2).

## Properties file
### Syntax
Each line contains `profileID`, `propertyName` and `propertyValue`
```profileID.propertyName = propertyValue```  
Lines starting with `#` are comments.

### Configuration example
```bash
# configuration for first profile (mydb) postgreSQL
mydb.driverClass=org.postgresql.Driver
mydb.jdbcUri=jdbc:postgresql://localhost/my_db1
mydb.username=db_username
mydb.password=db_secretpass
# directories to scan for database patches (coma separated)
mydb.patchDirs=dbpatches/main,dbpatches/testing
# directories to scan for rollback patches (coma separated)
mydb.rollbackDirs=rollbacks

# configuration for next profile (db2) Oracle
db2.driverClass=oracle.jdbc.driver.OracleDriver
db2.jdbcUri=jdbc:oracle:thin:@localhost:1521:testdb
db2.username=db_username
# Get password from system property or environment variable named "db_secretpass"
db2.password=${db_secretpass}
db2.patchDirs=dbpatches – coma separated directories with patches
db2.dialect=oracle
```

### Dialect 
There are some major differences between databases, some databases required different SQL syntax.
`Sybase` and `Oracle` users have to add property `dialect` and specify database dialect `sybase` or `oracle`.

### Roll back patches
If property **rollbackDirs** is omitted the value of **patchDirs** is used with file mask *.rollback. You can change mask for rollback files using configuration property **rollbackSuffix**.  
Example: `mydb.rollbackSuffix=*.undo`

### System properties and environment variables
You can use system properties `-DpropertyName=properyValue` and environment variables in configuration file by using `${key}`. Where `${key}` is replaced proper value. Example below:
```bash
db2.myProp=myValue${systemProp}
db2.key=ABC${myProp}
```
If `systemProp` is set by `-DsystemProp=SP` the results would be resolved as follows: `db2.key=ABCmyValueSP`
