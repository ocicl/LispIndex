# Web: OpenAPI-REST

5 libraries

---

## apispec

**System Name:** `apispec`

**Purpose:** API specification and documentation generation library.

**Why Use It:**
- **OpenAPI/Swagger**: Generate OpenAPI/Swagger specifications from Common Lisp code
- **API Documentation**: Automatic API documentation generation
- **Schema Validation**: Define and validate API schemas
- **Interactive Docs**: Generate interactive API documentation

**Best For:** REST API development, API documentation, web services, API-first design.

**Note:** Helps maintain API specifications alongside implementation.

---


## cl-openapi-parser

**System Name:** `openapi-parser`

**Purpose:** Parser and validator for OpenAPI 3.0.1 and 3.1.0 specifications.

**Why Use It:**
- **OpenAPI 3.x**: Support for OpenAPI 3.0.1 and 3.1.0
- **Validation**: Parse and validate API specifications
- **YAML/JSON**: Handle both YAML and JSON formats
- **Error Reporting**: Detailed error messages with line numbers
- **Schema Objects**: Convert specs to Common Lisp objects

**Best For:** API development, OpenAPI tooling, API documentation validation.

**Note:** MIT License. Alpha quality, APIs subject to change.

**ocicl recipes:** [cl-openapi-parser](https://github.com/ocicl/cl-openapi-parser/blob/master/README.org)

**ocicl registry names:** `openapi-parser`

---


## cl-swagger-codegen

**System Name:** `cl-swagger`

**Purpose:** Client stub code generator for Swagger/OpenAPI specifications.

**Why Use It:**
- **Code Generation**: Generate CL client from Swagger/OpenAPI specs
- **REST APIs**: Automatic API client creation
- **Mustache Templates**: Template-based code generation
- **Drakma Integration**: Uses Drakma for HTTP communication
- **JSON Support**: Built-in JSON encoding/decoding

**Best For:** API client generation, REST API integration, microservices, web services.

**Note:** Fill the gap for Common Lisp in Swagger ecosystem. Uses cl-mustache, drakma, cl-json.

**ocicl recipes:** [cl-swagger-codegen](https://github.com/ocicl/cl-swagger-codegen/blob/master/README.org)

**ocicl registry names:** `cl-swagger`

---


## integral-rest

**System Name:** `integral-rest`

**Purpose:** REST APIs for Integral DAO tables.

**Why Use It:**
- **Auto REST API**: Generate REST endpoints from Integral tables
- **CRUD Endpoints**: Automatic CRUD over HTTP
- **Ningle Integration**: Web framework integration
- **JSON**: Jonathan-based JSON serialization
- **Conventions**: RESTful routing conventions
- **Quick APIs**: Rapidly expose database tables

**Best For:** REST API development, rapid prototyping, database-backed APIs.

**Note:** Licensed under MIT. Author: Rudolph-Miller. Builds on Integral ORM.

**ocicl recipes:** [integral-rest](https://github.com/ocicl/integral-rest/blob/master/README.org)

**ocicl registry names:** `integral-rest`

---


## openapi-generator

**System Name:** `openapi-generator`

**Purpose:** Parse OpenAPI specifications and generate Common Lisp API clients.

**Why Use It:**
- **API Client Generation**: Automatic client code generation
- **OpenAPI Parsing**: Parse OpenAPI 3.x specifications
- **CLOS Objects**: Convert specs to CLOS objects
- **Code Generation**: Generate functional API client code
- **Project Scaffolding**: Uses cl-project for project generation
- **JSON/YAML**: Parse both JSON and YAML specs
- **JSON Pointer**: Navigate specs with cl-json-pointer
- **MOP Integration**: Uses MOP for object manipulation

**Best For:** Automatically generating Common Lisp API clients from OpenAPI specifications for REST APIs.

**ocicl recipes:** [openapi-generator](https://github.com/ocicl/openapi-generator/blob/master/README.org)

**ocicl registry names:** `openapi-generator`

---
