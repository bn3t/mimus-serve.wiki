# Mimus Serve

## Introduction

Minus Serve is basically a clone of Wiremock but with many added features.

## Documentation

[Command Line Usage](cli)

### Features

#### Request Matching

- Request Matching: url, urlPattern, urlPath, urlPathPattern
- Request Matching: headers
- Request Matching: cookies
- Request Matching: matching attributes on: equality, case insensitive, contains, matches (regex), doesNotMatch, JSON Path, Absence
- Request Matching: presence

[Request Matching](request-matching)

#### Response Templating

- Stubbing: status, statusMessage, body, bodyFileName, Stub priority, headers ([Basic Stubbing](stubbing))
- Specify mappings as YAML files ([YAML mapping syntax](yaml-mapping))
- Stateful Behaviour: Scenario support ([Stateful Behavior](scenarios))
- Proxying ([Proxying](proxying))
- Simulating faults: Global fixed stub delays ([Simulating Faults](simulating-faults))
- Simulating faults: Per-stub fixed delays ([Simulating Faults](simulating-faults))

[Response Templating](response-templating)

### Advanced Features

- Templating with JSONata
- Dataset support ([Datasets](datasets))
- Dataset modification with processing ([Datasets](datasets))

### Roadmap

These are some features of WireMock not yet implemented in this server.

- Request Matching: Multipart/form-data
- Request Matching: Binary equality
- Request Matching: JSON equality
- Request Matching: XML equality
- Request Matching: XPATH
- Request Matching: Basic Authentication
- Request Matching: Dates and times
- Request Matching: Logical AND and OR
- Stubbing: Per-stub random delays
