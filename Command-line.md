This plugin can be executed as standard java program (java -jar [dbpatch-latest.jar](https://github.com/m-szalik/dbpatch/wiki/releases/dbpatch-latest.jar))

![interactive mode screen shot](https://github.com/m-szalik/dbpatch/wiki/resources/dbpatch-interactive-screen.png)

By default it runs in interactive graphic mode, by adding goal command line argument you can invoke any _maven plugin goal_, second argument can be dbpatch configuration file.
```bash
java -jar dbpatch.jar interactive ./dbpatch.properties 
```
or 
```bash
java -cp "~/.m2/repository/mysql/mysql-connector-java/5.1.19/mysql-connector-java-5.1.19.jar:dbpatch.jar" org.jsoftware.DbPatch interactive ./dbpatch.properties
```

**Do not forget to add database driver to classpath.**
