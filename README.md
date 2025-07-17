# Spotbugs example

This repository is a single module example to test the generation of spotbugs reports to be ingested during sonar analysis.

## Generate the report

The spotbugs report can be generated using the following command

Download a copy of [spotbugs](https://spotbugs.readthedocs.io/en/latest/installing.html) and install it locally.

Compile the code and run the report generation

```shell
./gradlew build
# Generate a subset of files relevant to the project to analyze
find ./build/classes -type f -iname "*.class" > build/files-to-analyze.txt
# Run spotbugs
java -jar ${SPOTBUGS_HOME}/lib/spotbugs.jar -textui -xml:withMessages=spotbugs-report.xml -sourcepath src/main/java -analyzeFromFile build/files-to-analyze.txt 
```

## Analyze and ingest the process

```shell
./gradlew sonar -Dsonar.java.spotbugs.reportPaths=spotbugs-report.xml \
# The rest of my configuration
```