##Updating Bower
Follow these steps to update our bower component.

1) Make any changes needed to the SDK.

2) Bump up the version of the SDK in both the ```bower.json``` and ```package.json```.

3) Run ```gulp``` in your shell. 

This will run our default gulp task which will create a release build of the SDK, run jshint, and run out unit tests. Fix any errors you might get from jshint or broken tests.

4) Commit the changes to your local repository

```git commit -m your commit comment here```

5) Create a tag of your commit

```git tag -a version# -m bump```

6) Push your changes

```git push```

7) Push your tags

```git push --tags```

You should see a message saing a new tag was created. To verify your tag was created [Click Here](https://github.com/tablelist/tablelist.js/releases).
***

Now bower will be able to find the new version of our SDK with all of your changes. To use the latest version of the SDK in another project (web, or partners, etc...) just bump the package version number in ```bower.json``` and run ```bower update```


##Trouble Shooting
