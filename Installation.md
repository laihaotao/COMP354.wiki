# How to run the game?

## From bytecode

The easiest way to start the game is to double click the file named `COMP354-1.0-SNAPSHOT-jar-with-dependencies.jar`

Also, you can launch it in the command line:

```bash
// change your working directory to the root directory where contains the file first
java -jar COMP354-1.0-SNAPSHOT-jar-with-dependencies.jar
```

Of course, you are required to at least have a JRE environment on your machine as a precondition.

## From source code

If you would like the start the game from source code, the entry of the whole program is [`COMP354/src/main/java/entry/GameApp.java`](https://github.com/laihaotao/COMP354/blob/master/src/main/java/entry/GameApp.java). Just simply run the `main()` in that file will start the game.

# How to compile the code?

The whole project is using Maven to do the dependency management. So if you want to compile an executable jar file by yourself, you need to install Maven first. Here is a [link](https://maven.apache.org/download.cgi#Installation) to Maven installation guide.

After you installing Maven, you are able to use the following command to compile and package all dependencies to become an executable jar file which will appear in the `target/` directory:

```bash
mvn package
```

# How to play the game
