##Updating Bower
Follow these steps to update our bower component.

1) Make any changes needed to the SDK.

2) Bump up the version of the SDK in both the ```bower.json``` and ```package.json```.

3) Run ```gulp``` in your shell. 

This will run our default gulp task which will create a release build of the SDK, run jshint, and run out unit tests. Fix any errors you might get from jshint or broken tests.

4) Commit the changes to your local repository
```git commit -m ``` **your commit comment here```
