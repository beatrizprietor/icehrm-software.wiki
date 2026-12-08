<h1><span>Understanding the IceHRM Recruitment API</span></h1><h2><span>Summary</span></h2><p><span>The IceHRM Recruitment API enables external applications to access recruitment data stored in IceHRM.</span></p><p><span>It allows developers to retrieve job postings, candidate records, interview information, and candidate notes without manually accessing the IceHRM web interface.</span></p><p><span>This topic explains the purpose of the Recruitment API, how it works, and how it can support recruitment-related integrations.</span></p><h2><span>Detailed Overview</span></h2><h3><span>What is the IceHRM Recruitment API?</span></h3><p><span>IceHRM is a human resources management system (HRMS) that supports HR processes such as employee management, recruitment, attendance, and leave management.</span></p><p><span>The Recruitment API is part of the IceHRM REST API. It provides a way for external applications to access recruitment information through HTTP requests.</span></p><p><span>Instead of manually transferring information between systems, developers can use the API to retrieve recruitment data and integrate it into other applications.</span></p><h3><span>How does the Recruitment API work?</span></h3><p><span>The Recruitment API follows a client-server communication model.</span></p><p><span>An external application acts as the client and sends an HTTP request to the IceHRM API. The request identifies the resource the application wants to access and includes authentication information.</span></p><p><span>The API processes the request and returns an HTTP response. When the request is successful, the response provides the requested data in JSON format.</span></p><p><span>The following diagram illustrates the communication between an external application and the IceHRM Recruitment API.</span></p><p><strong><span>[INSERT FIGURE 1 – API communication diagram]</span></strong></p><p><em><span>Figure 1. Communication between an external application and the IceHRM Recruitment API.</span></em></p><p><span>The communication involves four main elements:</span></p><ul><li><p><strong><span>Client:</span></strong><span> The external application requesting recruitment data.</span></p></li><li><p><strong><span>HTTP request:</span></strong><span> The message sent to the API to retrieve information.</span></p></li><li><p><strong><span>Authentication:</span></strong><span> An access token used to authenticate the request.</span></p></li><li><p><strong><span>HTTP response:</span></strong><span> The message returned by the API, containing a status code and, when applicable, the requested data.</span></p></li></ul><h3><span>Recruitment resources</span></h3><p><span>The Recruitment API provides access to four main categories of recruitment information.</span></p>
Resource | Description
-- | --
Jobs | Active job postings and individual job details.
Candidates | Individual candidate records.
Notes | Information recorded against a candidate.
Interviews | Scheduled or completed candidate interviews.

<p><span>Notes and interviews are associated with individual candidate records.</span></p><p><strong><span>[INSERT FIGURE 2 – Recruitment resource relationship diagram]</span></strong></p><p><em><span>Figure 2. Recruitment resources available through the IceHRM Recruitment API.</span></em></p><h3><span>Common use cases</span></h3><p><span>The Recruitment API can support several integration scenarios:</span></p><ul><li><p><strong><span>Career websites:</span></strong><span> Display active job postings retrieved from IceHRM.</span></p></li><li><p><strong><span>Recruitment dashboards:</span></strong><span> Present recruitment information in an external reporting application.</span></p></li><li><p><strong><span>Candidate management integrations:</span></strong><span> Retrieve candidate records and associated information for authorised internal applications.</span></p></li><li><p><strong><span>Interview monitoring:</span></strong><span> Display scheduled and completed interviews associated with a candidate.</span></p></li></ul><p><span>These scenarios illustrate potential uses of the API rather than built-in IceHRM integrations.</span></p><h3><span>API capabilities and limitations</span></h3><p><span>The currently documented Recruitment API operations use the HTTP GET method to retrieve existing information.</span></p><p><span>The published Recruitment API reference does not describe operations for creating, updating, or deleting job postings, candidate records, interviews, or notes.</span></p><p><span>Access to recruitment information requires authentication. Applications handling candidate information must also implement appropriate access controls and data protection measures.</span></p><h2><span>Example</span></h2><p><span>Consider a company that manages its job postings in IceHRM and wants to display active vacancies on its corporate career website.</span></p><p><span>Without an API integration, the recruitment team may need to update job postings separately in IceHRM and on the career website.</span></p><p><span>With an API integration, a server-side component of the career website can request active job postings from IceHRM and use the returned information to display vacancies.</span></p><p><span>When the website retrieves updated data, changes made in IceHRM can be reflected on the career website without requiring the recruitment team to manually duplicate the information.</span></p><p><span>This example illustrates how the Recruitment API can reduce repetitive data entry and support consistency between applications.</span></p><h2><span>Related Topics</span></h2><ul><li><p><a href="Configure-Your-IceHRM-API-Connection"><span>Configure Your IceHRM API Connection</span></a></p></li><li><p><a href="Authenticate-API-Requests-Using-a-Personal-Access-Token"><span>Authenticate API Requests Using a Personal Access Token</span></a></p></li><li><p><a href="Retrieve-Active-Job-Postings"><span>Retrieve Active Job Postings</span></a></p></li><li><p><a href="Recruitment-API-Endpoint-Reference"><span>Recruitment API Endpoint Reference</span></a></p></li></ul><h2><span>Source Documentation</span></h2><ul><li><p><a href="https://icehrm.com/docs/api-docs/"><span>IceHRM API Documentation</span></a></p></li><li><p><a href="https://icehrm.com/docs/api-docs/recruitment/"><span>IceHRM Recruitment API</span></a></p></li></ul># Understanding the IceHRM Recruitment API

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

**[INSERT FIGURE 1 – API communication diagram]**

*Figure 1. Communication between an external application and the IceHRM Recruitment API.*

The communication involves four main elements:

- **Client:** The external application requesting recruitment data.
- **HTTP request:** The message sent to the API to retrieve information.
- **Authentication:** An access token used to authenticate the request.
- **HTTP response:** The message returned by the API, containing a status code and, when applicable, the requested data.

### Recruitment resources

The Recruitment API provides access to four main categories of recruitment information.

| Resource | Description |
|---|---|
| Jobs | Active job postings and individual job details. |
| Candidates | Individual candidate records. |
| Notes | Information recorded against a candidate. |
| Interviews | Scheduled or completed candidate interviews. |

Notes and interviews are associated with individual candidate records.

**[INSERT FIGURE 2 – Recruitment resource relationship diagram]**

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

- [[Configure Your IceHRM API Connection](https://github.com/beatrizprietor/icehrm-software/wiki/Understanding-the-IceHRM-Recruitment-API/Configure-Your-IceHRM-API-Connection)](Configure-Your-IceHRM-API-Connection)
- [[Authenticate API Requests Using a Personal Access Token](https://github.com/beatrizprietor/icehrm-software/wiki/Understanding-the-IceHRM-Recruitment-API/Authenticate-API-Requests-Using-a-Personal-Access-Token)](Authenticate-API-Requests-Using-a-Personal-Access-Token)
- [[Retrieve Active Job Postings](https://github.com/beatrizprietor/icehrm-software/wiki/Understanding-the-IceHRM-Recruitment-API/Retrieve-Active-Job-Postings)](Retrieve-Active-Job-Postings)
- [[Recruitment API Endpoint Reference](https://github.com/beatrizprietor/icehrm-software/wiki/Understanding-the-IceHRM-Recruitment-API/Recruitment-API-Endpoint-Reference)](Recruitment-API-Endpoint-Reference)

## Source Documentation

- [[IceHRM API Documentation](https://icehrm.com/docs/api-docs/)](https://icehrm.com/docs/api-docs/)
- [[IceHRM Recruitment API](https://icehrm.com/docs/api-docs/recruitment/)](https://icehrm.com/docs/api-docs/recruitment/)