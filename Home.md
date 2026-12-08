# IceHRM Recruitment API Documentation

Welcome to the IceHRM Recruitment API documentation.

This documentation helps developers configure API access, authenticate requests, retrieve recruitment data, and troubleshoot common API issues.

## About This Documentation

This project extends the existing IceHRM Recruitment API documentation with structured concepts, practical instructions, technical references, diagrams, and illustrative request and response examples.

## Target Audience

This documentation is intended for:

- Junior developers working with REST APIs.
- HR technology integration specialists.
- Technical HR administrators responsible for recruitment system integrations.

Readers should have a basic understanding of HTTP requests, REST APIs, and JSON.

## Documentation Overview

### Overview

Learn what the Recruitment API is, how it works, and which resources it provides.

- [Understanding the IceHRM Recruitment API](1.-Understanding-the-IceHRM-Recruitment-API)

### Getting Started

Configure your API connection, set up authentication, and prepare your first HTTP request.

- [Configure Your IceHRM API Connection](2.-Configure-Your-IceHRM-API-Connection)
- [Authenticate API Requests Using a Personal Access Token](3.-Authenticate-API-Requests-Using-a-Personal-Access-Token)
- [Prepare Your First API Request](4.-Prepare-Your-First-API-Request)

### Recruitment Operations

Learn how to retrieve job postings, candidate information, interviews, and recruitment notes.

- [Retrieve Active Job Postings](5.-Retrieve-Active-Job-Postings)
- [Retrieve Job Posting Details](6.-Retrieve-Job-Posting-Details)
- [Retrieve Candidate Information](7.-Retrieve-Candidate-Information)
- [Retrieve Candidate Interviews and Notes](8.-Retrieve-Candidate-Interviews-and-Notes)

### Reference

Find endpoint specifications, HTTP status codes, and troubleshooting guidance.

- [Recruitment API Endpoint Reference](9.-Recruitment-API-Endpoint-Reference)
- [API Error Codes and Troubleshooting Reference](10.-API-Error-Codes-and-Troubleshooting-Reference)

## Where to Start

| If you want to... | Start here |
| --- | --- |
| Understand the Recruitment API | [API Overview](1.-Understanding-the-IceHRM-Recruitment-API) |
| Configure API access | [API Connection](2.-Configure-Your-IceHRM-API-Connection) |
| Authenticate a request | [Authentication](3.-Authenticate-API-Requests-Using-a-Personal-Access-Token) |
| Prepare your first request | [First API Request](4.-Prepare-Your-First-API-Request) |
| Retrieve active job postings | [Active Job Postings](5.-Retrieve-Active-Job-Postings) |
| Find an endpoint specification | [Endpoint Reference](9.-Recruitment-API-Endpoint-Reference) |
| Resolve an API error | [Troubleshooting Reference](10.-API-Error-Codes-and-Troubleshooting-Reference) |

## Documentation Scope and Limitations

This documentation focuses on the five read-only recruitment operations described in the official IceHRM API reference.

Request URLs, resource identifiers, and resource-specific JSON examples are illustrative. They have not been validated against a live IceHRM instance.

This is an independent academic documentation project and is not an official IceHRM publication.

## Official Resources

- [IceHRM Website](https://icehrm.com/)
- [IceHRM API Documentation](https://icehrm.com/docs/api-docs/)
- [IceHRM Recruitment API](https://icehrm.com/docs/api-docs/recruitment/)

## Interactive API Documentation

Explore the IceHRM Recruitment API specification
using Swagger UI.

The specification documents two read-only endpoints:

- `GET /jobs` — Retrieve active job postings.
- `GET /job/{id}` — Retrieve job posting details.

It includes authentication, path parameters, HTTP
response codes, reusable schemas, and JSON examples.

- [Explore the API in Swagger UI](https://petstore.swagger.io/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbeatrizprietor%2Ficehrm-software%2Fmain%2Fswagger%2Fopenapi.yaml)
- [View the OpenAPI specification (YAML)](https://github.com/beatrizprietor/icehrm-software/blob/main/swagger/openapi.yaml)

The API server, response schemas, and examples are
illustrative and intended for educational purposes.

## Project Information

**Author:** Beatriz Prieto Rodrigues

**Academic programme:** Master's in Technical Communication and Localization (TCLoc), University of Strasbourg

**Project:** Individual Technical Documentation Project

[View the GitHub project repository](https://github.com/beatrizprietor/icehrm-software)