https://www.jhipster.tech/

# Installation
1. Install Java, Git and Node.js
1. Install JHipster `npm install -g generator-jhipster`

## For NodeJS Backend

https://github.com/jhipster/generator-jhipster-nodejs

_Issues with npm.  Try with yarn._

_Does not offer all JHipster features._

Using Node 14:

```
npm install -g generator-jhipster-nodejs
npm install -g yo
```


# Application Generation (Java)

https://start.jhipster.tech/generate-application

Very handy but offers fewer options than `jhipster`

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

* Cannot use the following reserved entity names:
  * Account
  * Identity
  * Transaction
  * User
  * `*Detail`
* Cannot use the following reserved field names:
  * id
  * value
  * `entityname + Id`

# Audit

https://github.com/hipster-labs/generator-jhipster-entity-audit

_Could not use this JHipster generator to add audit fields/logs.  It looks like it is no longer maintained and not compatible with the latest version of JHipster._

# Micro Services Example
* https://medium.com/jhipster/create-full-microservice-stack-using-jhipster-domain-language-under-30-minutes-ecc6e7fc3f77
