To begin using EasyBDI, first, make sure Java 11 is installed. EasyBDI was developed using Java 8, but later versions of Trino require java 11

Afterward, install Trino (formerly known as PrestoSQL) using [these installation notes](https://trino.io/docs/current/installation/deployment.html). Note that a 64-bit Linux OS is required for Trino.

We recommend Trino version 330, as it was the last version we tested with, however, feel free to try later versions, but beware that support with recent versions may not be guaranteed and errors may occur if Trino suffers any significant changes.


Note that later versions of Trino require java 11, but EasyBDI was developed using java 8.


To execute the EasyBDI Application, run the .jar in the x directory with "java -jar x.jar" command. You must also initialize the Trino Coordinator manually before executing queries using EasyBDI.