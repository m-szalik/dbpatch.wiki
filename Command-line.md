This plugin can be executed as standard java program (java -jar [plugin-jar-file.jar](http://central.maven.org/maven2/org/jsoftware/dbpatch/))

![interactive mode screen shot](https://raw.github.com/m-szalik/dbpatch-maven-plugin/master/docs/dbpatch-interactive-screen.png)

By default it runs in interactive graphic mode, by adding goal command line argument you can invoke any _maven plugin goal_, second argument can be dbpatch configuration file.
```bash
java -jar dbpatch.jar interactive ./dbpatch.properties 
```


**Do not forget to add database driver to classpath.**