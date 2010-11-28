Compiling Sone is currently a bit tricky.

## Things that you need:

* Maven.
* The [[utils|http://github.com/Bombe/utils]] package.
* The [[utils.json|http://github.com/Bombe/utils.json]] package.
* A checkout of [[fred|http://github.com/freenet/fred-staging]].

## Install the utils package

Installing the utils package is straight-forward. Use `mvn install` to compile and install the compiled package; remember to compile the `next` branch! Also, you probably need to set the version number in `pom.xml` to `0.6.2-SNAPSHOT` (or whatever version Sone currently requires). (Yes, I need to fix the version number on the utils project. :)

## Installing the utils.json package.

See description for the utils package above. It’s basically the same.

## Install a package of fred

Compile fred normally, then use Maven to install the file in a Maven-conform location that Sone can use.

    git checkout build01298
    ant clean dist
    mvn install:install-file -Dfile=dist/freenet.jar -DgroupId=org.freenetproject -DartifactId=fred -Dversion=0.7.5.1298 -Dpackaging=jar -DgeneratePom=true

Remember to substitute the correct version numbers of your fred checkout! The required version number is contained in Sone’s `pom.xml` file.

## Install freenet-ext

    mvn install:install-file -Dfile=lib/freenet-ext.jar -DgroupId=org.freenetproject -DartifactId=freenet-ext -Dversion=26 -Dpackaging=jar -DgeneratePom=true

## Install Sone

Now, compiling Maven is trivial:

    mvn clean package

Now you have a JAR file with all dependencies in the `target` directory. Feed that file to fred’s plugin manager, and you’re done.