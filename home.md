# Mimus Serve

## Introduction

Minus Serve is basically a clone of Wiremock but with many added features.

From Wiremock it supports:

- Request Matching: url, urlPattern, urlPath, urlPathPattern
- Request Matching: headers
- Request Matching: cookies
- Request Matching: matching attributes on: equality, case insensitive, contains, matches (regex), doesNotMatch, JSON Path, Absence
- Stubbing: status, statusMessage, body, bodyFileName
- Stubbing: Stub priority
- Stubbing: headers
- Simulating faults: Per-stub fixed delays
- Stateful Behaviour: Scenario support
- Stateful Behaviour: Resetting scenarios
- Proxying

Not currently supported:

- Request Matching: Binary equality
- Request Matching: JSON equality
- Request Matching: XML equality
- Request Matching: XPATH
- Request Matching: Multipart/form-data
- Request Matching: Basic Authentication
- Request Matching: Dates and times
- Request Matching: Logical AND and OR
- Stubbing: Global fixed stub delays
- Stubbing: Per-stub random delays

Added features:

- Request Matching: presence
- Templating with JSONata
- Specify mappings as YAML files
- Dataset support
- Dataset modification with processing

## Documentation

[Command Line Usage](cli)

[Basic Stubbing](stubbing)

[Request Matching](request-matching)

[YAML mapping syntax](yaml-mapping)

[Stateful Behavior](scenarios)

[Proxying](proxying)

[Datasets](datasets)

[Simulating Faults](simulating-faults)
