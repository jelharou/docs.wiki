https://www.jhipster.tech/

# Installation
1. Install Java, Git and Node.js
1. Install JHipster `npm install -g generator-jhipster`

## For NodeJS Backend

https://github.com/jhipster/generator-jhipster-nodejs

_Could not get it to build correctly, not even by using the provided docker image.  Jhipster blueprint does not seem to be updated/supported correctly._

Using Node 14:

```
npm install -g generator-jhipster-nodejs
npm install -g yo
```


# Application Generation

https://start.jhipster.tech/generate-application

Very handy but offers fewer options than `jhipster`

## Testing Tools
* Cucumber version is deprecated.
* Protractor is no longer supportedd

# Enable CI-CD

Do not rely on 
https://start.jhipster.tech/ci-cd

Instead
`jhipster ci-cd`

Still need to apply Sonar integration details as per http://sonarcloud.io
* Add properties to pom.xml
* Update mvnw call in github action

# Entity Generation

https://start.jhipster.tech/jdl-studio

* Cannot use the following Entity names:
  * Account
  * User
* Cannot use fields such as  `entityname + Id`
* Making a side of a relationship required enforces Foreign Key constraints
* Filter generated code does not have good code coverage


# Audit

https://github.com/hipster-labs/generator-jhipster-entity-audit

_Could not use this JHipster generator to add audit fields/logs.  It looks like it is no longer maintained and not compatible with the latest version of JHipster._

