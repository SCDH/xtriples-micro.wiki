# CI/CD Pipelines

After [configuring the tooling environment to get a release of
`xtriples-micro`](Installation-of-a-Release), it can be used in CI/CD
pipeline.

### gitlab

Here's how the CI/CD pipelines at SCDH Münster look like.

#### Setup and Tooling

This is the beginning of a `.gitlab-ci.yml`. It defines some variables
first, telling which container image to use for getting Java etc. The
Tooling environment is set up only once per pipeline run in the
`tooling` job, and the artifacts (tools) in `$TOOLING/target` are
stored as an artifact for the subsequent jobs in the pipeline.

```yaml
variables:
  JAVA_DOCKER_IMAGE: eclipse-temurin:17-alpine
  MAVEN_OPTS: >-
    -Dhttps.protocols=TLSv1.2
    -Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository
    -Dorg.slf4j.simpleLogger.showDateTime=true
    -Djava.awt.headless=true
  MAVEN_CLI_OPTS: >-
    --batch-mode
    --errors
    --fail-at-end
    --show-version
    --no-transfer-progress
    -DinstallAtEnd=true
    -DdeployAtEnd=true
  TOOLING: resources
  ANT_CMD: $TOOLING/target/bin/ant.sh

cache:
  paths:
    - $CI_PROJECT_DIR/.m2/repository

stages:
  - setup
  - test
  - build
  - deploy

# Set up tooling and store target folder as artifact for subsequent
# jobs.
tooling:
  stage: setup
  image: $JAVA_DOCKER_IMAGE
  script:
    - cd $TOOLING
    - ./mvnw $MAVEN_CLI_OPTS clean package
    - ls -l target/bin
  artifacts:
    paths:
      - $TOOLING/target
    expire_in: 1 week
```

#### Validation

There's only one job `.gitlab-ci.yml`, that is run on every push:
validation of the TEI-XML source files. This job generates a human
readable validation report and lists of the non-well-formed and
invalid files in the repository. These lists are important for all
optional downstream jobs, which are only run on valid files.

This validation is encapsulated in its own generic project which is
installed as a dependency just like `xtriples-micro`. It will be made
available soon as [TEI Validation
Reports](https://github.com/scdh/tei-validation-reports).

Notice, that the tooling setup is available in this job, since it
declares that it `needs` the artifacts from `tooling`!

```yaml
# Use the maven dependency
# de.uni-muenster.scdh.tei:tei-validation-reports for validation
# against the ODD and for generating a validation report. The
# project-specific properties are defined in resources/ci-validation.properties
validate:
  stage: test
  image: $JAVA_DOCKER_IMAGE
  needs:
    - tooling
  script:
    - $ANT_CMD -propertyfile $TOOLING/ci-validation.properties -f $TOOLING/target/dependencies/tei-validation-reports/build.xml info
    - $ANT_CMD -propertyfile $TOOLING/ci-validation.properties -f $TOOLING/target/dependencies/tei-validation-reports/build.xml validate || $ANT_CMD -propertyfile $TOOLING/ci-validation.properties -f $TOOLING/target/dependencies/tei-validation-reports/build.xml report
    - $ANT_CMD -propertyfile $TOOLING/ci-validation.properties -f $TOOLING/target/dependencies/tei-validation-reports/build.xml report
    - $ANT_CMD -propertyfile $TOOLING/ci-validation.properties -f $TOOLING/target/dependencies/tei-validation-reports/build.xml bad-files
    - ls -l validation-report
  artifacts:
    paths:
      - validation-report/report.html
      - validation-report/non-wellformed.txt
      - validation-report/bad-files.txt
    expire_in: 1 week
```

#### Build

And there's only one other job in the pipeline definition in
`.gitlab-ci.yml`: build. It is only triggered manually and then calls
sub-pipelines from the `.gitlab/ci/` directory.

```yaml
build:
  stage: build
  trigger:
    include: .gitlab/ci/build.yaml
    strategy: depend
  variables:
    INITIAL_PIPELINE_ID: $CI_PIPELINE_ID
  when: manual
```
