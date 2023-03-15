# Mimus Serve

## Introduction

Minus Serve is a clone of Wiremock, but with added features.

## Documentation

[Command Line Usage](cli)

### Features

#### Request Matching

- URL, URL pattern, URL path, and URL path pattern matching
- Header matching
- Cookie matching
- Matching attributes based on equality, case-insensitivity, contains, regex match, absence, and JSON Path
- Presence matching

[Request Matching](request-matching)

#### Response Templating

- Stubbing with options for status, status message, body, body file name, priority, and headers. ([Basic Stubbing](stubbing))
- Mapping specifications in YAML files. ([YAML Mapping Syntax](yaml-mapping))
- Stateful behavior with scenario support. ([Stateful Behavior](scenarios))
- Proxying. ([Proxying](proxying))
- Global fixed stub delays and per-stub fixed delays for simulating faults. ([Simulating Faults](simulating-faults))

[Response Templating](response-templating)

### Advanced Features

- Templating with JSONata
- Dataset support with processing. ([Datasets](datasets))

### Roadmap

Features from WireMock not yet implemented in Minus Serve:

- Multipart/form-data request matching
- Binary equality request matching
- JSON equality request matching
- XML equality request matching
- XPATH request matching
- Basic authentication request matching
- Date and time request matching
- Logical AND and OR request matching
- Per-stub random delays in stubbing.
