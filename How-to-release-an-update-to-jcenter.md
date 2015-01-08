* run `./gradlew clean build generateRelease`
* gradle will output path of the zip file
* login to Bintray, go to repository (ask @destil for permissions)
* add new version, upload the ZIP file, check 'Explode this archive'
* click Publish and it will be in jcenter immediately!
* test it out, create tag on github, change documentation, tweet about it
