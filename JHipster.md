https://www.jhipster.tech/

JHipster generates entire applications based on a given model defitions.  This scaffolds together required server-side technologies and generates a web application.

# Installation
1. Install Java and Node.js
1. Install JHipster `npm install -g generator-jhipster`

## For NodeJS Backend

https://github.com/jhipster/generator-jhipster-nodejs

_Issues with npm.  Try with yarn._

_Does not offer all JHipster features._


# Application Generation (Java)

https://start.jhipster.tech/generate-application

Very handy but offers fewer options than `jhipster`.
Using a [JDL file](https://www.jhipster.tech/jdl/getting-started) is the recommended approach.

# Enable CI-CD

Do not rely on 
https://start.jhipster.tech/ci-cd

Instead
`jhipster ci-cd`

Still need to apply Sonar integration details as per http://sonarcloud.io
* Add properties to pom.xml
* Update mvnw call in github action

# Entity Generation (JDL)

https://start.jhipster.tech/jdl-studio

Execute `jhipster jdl <file>`

* Cannot use reserved entity names:
  * Account
  * Identity
  * Transaction
  * User
  * `*Detail`
* Cannot use the following reserved field names:
  * id
  * value
  * `entityname + Id`
* **DTOs are created in the Service layer.** We do need to distinguish between JPA entities and service entities, but this results in dumb service entities. 
 They would still need to be mapped to web/rest specific entities.

# Audit

https://github.com/hipster-labs/generator-jhipster-entity-audit

_Could not use this JHipster generator to add audit fields/logs.  It looks like it is no longer maintained and not compatible with the latest version of JHipster._

# Micro Services Example
* https://medium.com/jhipster/create-full-microservice-stack-using-jhipster-domain-language-under-30-minutes-ecc6e7fc3f77

# Upgrade to Java 17

The current version (7.9.2) is configured for Java 11.  You need to make the following changes:
* pom.xml
  * Update Java version:
    * `<java.version>11</java.version>` ->  `<java.version>17</java.version>`
  * Update docker image:
    * `<jib-maven-plugin.image>eclipse-temurin:11-jre-focal</jib-maven-plugin.image>` to `<jib-maven-plugin.image>eclipse-temurin:17-jre-focal</jib-maven-plugin.image>`
* .devcontainer/Dockerfile
  * Update docker file variant:
    * `ARG VARIANT="11"` -> `ARG VARIANT="17"`
