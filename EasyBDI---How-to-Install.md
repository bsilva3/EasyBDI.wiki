### Requirements
To begin using EasyBDI, first, make sure Java 8 or 11 is installed. EasyBDI was developed using Java 8, but simple testing with Java 11 revealed no issues. Java 11 is required for later versions of Trino, but versions before 333 can be executed on Java 8.

### Running EasyBDI

To execute the EasyBDI Application, run the "EasyBDI.jar" and specify Trino/Presto directory and a directory to save projects:
```
    "java -jar EasyBDI.jar <path to Presto/Trino> <path to projects directory>
```
You must also initialize the Trino Coordinator manually before executing queries using EasyBDI.

### Installing Trino (AKA PrestoSQL)
Install Trino (formerly known as PrestoSQL) by following [these installation notes](https://trino.io/docs/current/installation/deployment.html). Note that a 64-bit Linux OS is required.

We recommend Trino version 330, as it was the last version we tested with, however, feel free to try later versions, but beware that support with recent versions may not be guaranteed and errors may occur if Trino suffers any significant changes.

### Preparing Trino to read files (optional)
Trino does not have an official and stable connector for files. [Trino-Flex](https://github.com/ebyhr/trino-flex) is the only connector for files, however, it is not production-ready and jars need to be generated. \
This repository already supplies these files in the "flex_jars" directory. Simply copy and past these files to the "plugin\flex" directory (you may need to manually create the "flex directory" in each Trino installations.