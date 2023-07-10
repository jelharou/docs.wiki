https://www.jhipster.tech/

JHipster generates entire applications based on a given model definitions.  This scaffolds together required server-side technologies and generates a web application.

# Installation
1. Install Java and Node.js
1. Install JHipster `npm install -g generator-jhipster`

_If you are on jhipster 7.9.3 and you have some npm or node incompatibilities you should install the maintenance version since it has fixes for that:_

`npm install -g jhipster/generator-jhipster#v7.x_maintenance`


# Application Generation (Java)

https://start.jhipster.tech/generate-application

Very handy but offers fewer options than `jhipster`.
Using a [JDL file](https://www.jhipster.tech/jdl/getting-started) is the recommended approach.

# Enable CI-CD

Do not rely on 
https://start.jhipster.tech/ci-cd

Instead
`jhipster ci-cd`

# Entity Generation (JDL)

https://start.jhipster.tech/jdl-studio

Execute `jhipster jdl <file>`

I recommend including these flags:
* `--skip-jhipster-dependencies` to reuse you existing copy of jhipster and not the lastes published one
* `--monorepository` for microservices to be part of a single monorepository
* `--workspaces` for microservices to share npm modules and scripts at the top level

Cannot use Java or SQL reserved entity names:
  * Account
  * Identity
  * Transaction
  * User
  * `*Detail`
  * Order

Cannot use the following reserved field names:
  * id
  * value
  * `entityname + Id`

# Audit

https://github.com/hipster-labs/generator-jhipster-entity-audit

_Issues using this blueprint may be addressed by the latest unpublished version:_

`npm install -g jhipster/generator-jhipster-entity-audit#main`


# Micro Services Example
* https://medium.com/jhipster/create-full-microservice-stack-using-jhipster-domain-language-under-30-minutes-ecc6e7fc3f77
