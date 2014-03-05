# Maven dbpatch plugin
This plugin allows you to version database changes (sql patches) with maven. It can automaticly apply patches as well as execute roll-backs scripts.

## Key features
* Manage SQL patches
* Display which patch should by applied
* Apply patches manually or automatically

## Plugin goals:
 * dbpatch:help – help screen
 * dbpatch:help-parse – parse SQL file
 * dbpatch:list – display list of patches
 * dbpatch:patch – patch database
 * dbpatch:rollback-list – check if there is a rollback file for each patch
 * dbpatch:rollback – rollback patch or multiple patches
 * dbpatch:interactive – interactive mode (![GUI](https://raw.github.com/m-szalik/dbpatch-maven-plugin/master/docs/dbpatch-interactive-screen.png))