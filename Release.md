#Generate a release tag

This is based on using the application structure of [just-core-stub](https://github.com/CHGLongStone/just-core-stub/wiki) or something similar.


Use the following shell commands:

```
cd [WORKING_DIR]
chmod -R 1755  APIS/ CONFIG/  HTTP_ASSETS/ SERVICES/
git add APIS/ CONFIG/  HTTP_ASSETS/ SERVICES/
git commit -m "COMMIT_MESSAGE"
git pull origin integration
git push origin integration
git fetch
git checkout master
git merge origin/master
git merge origin/integration
git push origin master
git tag -a vNUMBER -m "TAG_DESCRIPTION"
git push origin vNUMBER
cd $HOME/just-core-scripts
./update_production.sh -tvNUMBER

````

### vNUMBER
The complete version number tag ie. "v0.9.5"

### WORKING_DIR
Where ever you want to generate your release candidate 

### COMMIT_MESSAGE
Your commit message wrapping up merges from other developers etc. 

###TAG_DESCRIPTION
Your release notes, if you're not using a different strategy
