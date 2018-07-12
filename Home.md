Welcome to the TabletopDevTools wiki!

Hopefully this will be a fully fleshed-out wiki someday... but for now I just have some helpful commands.

To build, from the TabletopDevTools directory:
`mvn clean install // Build`
`mvn clean install -DskipTests // Build but skip tests (builds faster)`

To run the game simulator.
1. Edit your playtesting settings in the TabletopTestPlatform file. 
2. From the command line in the PlayBook directory:
`mvn exec:java -Dexec.mainClass="com.schroetech.playbook.gamesession.TabletopTestPlatform"`