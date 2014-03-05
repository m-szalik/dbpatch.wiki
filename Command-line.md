This plugin can be executed as standard java program (java -jar [plugin-jar-file.jar](http://central.maven.org/maven2/org/jsoftware/dbpatch/))

![interactive mode screen shot](https://raw.github.com/m-szalik/dbpatch-maven-plugin/master/docs/dbpatch-interactive-screen.png)

By default it runs in interactive graphic mode, by adding goal command line argument you can invoke any _maven plugin goal_, second argument can be dbpatch configuration file.
```bash
java -jar dbpatch.jar interactive ./dbpatch.properties 
```
or 
```bash
java -cp "~/.m2/repository/mysql/mysql-connector-java/5.1.19/mysql-connector-java-5.1.19.jar:dbpatch.jar" org.jsoftware.DbPatch interactive ./dbpatch.properties
```

**Do not forget to add database driver to classpath.**