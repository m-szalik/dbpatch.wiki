# Maven dbpatch plugin
This plugin allows you to version database changes (sql patches) with maven. It can automaticly apply patches as well as execute roll-backs scripts.

## Key features
* Manage SQL patches
* Display which patch should by applied
* Apply patches manually or automatically

## Plugin goals:
 * dbpatch:help – help screen
 * dbpatch:help-parse – [parse SQL file](FAQ#wiki-my-patch-that-contains-stored-procedures-or-functions-is-miss-interpreted)
 * dbpatch:list – [display list of patches](FAQ#wiki-what-does-the-symbol-next-to-patch-name-mean)
 * dbpatch:patch – patch database
 * dbpatch:rollback-list – check if there is a rollback file for each patch
 * dbpatch:rollback – [rollback patch or multiple patches](FAQ#wiki-how-to-rollback-changes)
 * dbpatch:interactive – [interactive mode](Command-line) ([GUI](https://raw.github.com/m-szalik/dbpatch-maven-plugin/master/docs/dbpatch-interactive-screen.png))

## Questions and problems
In case of problems or questions contact me by [creating an issue](https://github.com/m-szalik/dbpatch-maven-plugin/issues/new) on GitHub.
