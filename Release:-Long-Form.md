#Generate a release tag or release cadidate

This is based on using the application structure of [just-core-stub](https://github.com/CHGLongStone/just-core-stub/wiki) or something similar.

# Definitions


## vNUMBER
The complete release version/candidate number tag ie. "v0.9.5"/"RC_1.v0.9.5"

## WORKING_DIR
Where ever you merge your working branches from your developers 

## COMMIT_MESSAGE
Your commit message wrapping up merges from other developers etc. 

### TAG_DESCRIPTION
Your release notes, if you're not using a different strategy to maintain them.

## integration
How ever you manage your branching and merging for project branches "integration" is the name of your branch that you use to mange merges before production... ie. the recommendation of a degree of separation from master to keep it "pristine"

### master
`integration` and `master` are basically "stand ins" for any 2 layers of upstream propagation of a code base

## upstream
(with git) The primary/authoritative repository 

## local
(with git) The local copy of the primary/authoritative repository 

### Use the following shell commands to:

#### Change to your working directory
```
cd [WORKING_DIR]
```

#### Checkout the `integration` branch to prepare the release/candidate
```
git checkout integration
```

#### Ensure all of your files will be readable 
by apache (nginx, lighttpd etc. substitute your work environments required directory permission settings)
```
chmod -R 1755  APIS/ CONFIG/  HTTP_ASSETS/ SERVICES/
```

#### Add any new or modified files to source control 
recursively by our most active directories...
* run `git status` first to see the list of modified files.
```
git add APIS/ CONFIG/  HTTP_ASSETS/ SERVICES/
```

#### Add a commit message
After merging various branches etc.  
```
git commit -m "COMMIT_MESSAGE"
```


#### Pull any outstanding changes from `integration` "upstream"
```
git pull origin integration
```

#### Pull all updated changes to `integration` "upstream"
```
git push origin integration
```

#### Update the "local" repository
```
git fetch
```

#### Prepare to do the release/candidate
```
git checkout master
```

####  If required,  merge the `local` changes from the `master` branch
```
git merge origin/master
```

#### If required,  merge the `local` changes from the `integration` branch
```
git merge origin/integration
```

#### push all the merged changes "upstream to master"
```
git push origin master
```

#### Create a release tag
Ensure you have the correct vNUMBER and TAG_DESCRIPTION (see above)
```
git tag -a vNUMBER -m "TAG_DESCRIPTION"
```

#### Push changes "upstream"
```
git push origin vNUMBER
```


#### Change into working directory 
your server user $HOME/just-core-scripts directory or wherever you installed the [just-core-scripts](https://github.com/CHGLongStone/just-core-scripts) package
```
cd $HOME/just-core-scripts
```

#### 

```
./update_production.sh -tvNUMBER

````
