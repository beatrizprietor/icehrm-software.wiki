
# Understanding the IceHRM Recruitment API

## Summary

The IceHRM Recruitment API enables external applications to access recruitment data stored in IceHRM.

It allows developers to retrieve job postings, candidate records, interview information, and candidate notes without manually accessing the IceHRM web interface.

This topic explains the purpose of the Recruitment API, how it works, and how it can support recruitment-related integrations.

## Detailed Overview

### What is the IceHRM Recruitment API?

IceHRM is a human resources management system (HRMS) that supports HR processes such as employee management, recruitment, attendance, and leave management.

The Recruitment API is part of the IceHRM REST API. It provides a way for external applications to access recruitment information through HTTP requests.

Instead of manually transferring information between systems, developers can use the API to retrieve recruitment data and integrate it into other applications.

### How does the Recruitment API work?

The Recruitment API follows a client-server communication model.

An external application acts as the client and sends an HTTP request to the IceHRM API. The request identifies the resource the application wants to access and includes authentication information.

The API processes the request and returns an HTTP response. When the request is successful, the response provides the requested data in JSON format.

The following diagram illustrates the communication between an external application and the IceHRM Recruitment API.

![Diagram showing an external application sending an authenticated HTTP GET request to the IceHRM Recruitment API and receiving an HTTP response containing a status code and JSON data.](https://raw.githubusercontent.com/beatrizprietor/icehrm-software/main/assets/diagrams/api-communication-diagram.svg)

*Figure 1. Communication between an external application and the IceHRM Recruitment API (illustrative example).*

The communication involves four main elements:

- **Client:** The external application requesting recruitment data.
- **HTTP request:** The message sent to the API to retrieve information.
- **Authentication:** An access token used to authenticate the request.
- **HTTP response:** The message returned by the API, containing a status code and, when applicable, the requested data.

### Recruitment resources

The Recruitment API provides access to four main categories of recruitment information.

| Resource | Description |
| --- | --- |
| Jobs | Active job postings and individual job details. |
| Candidates | Individual candidate records. |
| Notes | Information recorded against a candidate. |
| Interviews | Scheduled or completed candidate interviews. |

Notes and interviews are associated with individual candidate records.

![Diagram showing jobs and candidates as recruitment resources, with notes and interviews associated with candidate records.](https://raw.githubusercontent.com/beatrizprietor/icehrm-software/main/assets/diagrams/recruitment-resource-diagram.svg)

*Figure 2. Recruitment resources available through the IceHRM Recruitment API.*

### Common use cases

The Recruitment API can support several integration scenarios:

- **Career websites:** Display active job postings retrieved from IceHRM.
- **Recruitment dashboards:** Present recruitment information in an external reporting application.
- **Candidate management integrations:** Retrieve candidate records and associated information for authorised internal applications.
- **Interview monitoring:** Display scheduled and completed interviews associated with a candidate.

These scenarios illustrate potential uses of the API rather than built-in IceHRM integrations.

### API capabilities and limitations

The currently documented Recruitment API operations use the HTTP GET method to retrieve existing information.

The published Recruitment API reference does not describe operations for creating, updating, or deleting job postings, candidate records, interviews, or notes.

Access to recruitment information requires authentication. Applications handling candidate information must also implement appropriate access controls and data protection measures.

## Example

Consider a company that manages its job postings in IceHRM and wants to display active vacancies on its corporate career website.

Without an API integration, the recruitment team may need to update job postings separately in IceHRM and on the career website.

With an API integration, a server-side component of the career website can request active job postings from IceHRM and use the returned information to display vacancies.

When the website retrieves updated data, changes made in IceHRM can be reflected on the career website without requiring the recruitment team to manually duplicate the information.

This example illustrates how the Recruitment API can reduce repetitive data entry and support consistency between applications.

## Related Topics

- [Configure Your IceHRM API Connection](Configure-Your-IceHRM-API-Connection)
- [Authenticate API Requests Using a Personal Access Token](Authenticate-API-Requests-Using-a-Personal-Access-Token)
- [Retrieve Active Job Postings](Retrieve-Active-Job-Postings)
- [Recruitment API Endpoint Reference](Recruitment-API-Endpoint-Reference)

## Source Documentation

- [IceHRM API Documentation](https://icehrm.com/docs/api-docs/)
- [IceHRM Recruitment API](https://icehrm.com/docs/api-docs/recruitment/)
