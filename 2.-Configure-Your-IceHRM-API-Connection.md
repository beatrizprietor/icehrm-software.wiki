
# Configure Your IceHRM API Connection

## Summary

Before sending requests to the IceHRM Recruitment API, you need to enable API access and identify the correct API Base URL for your installation.

This procedure explains how to prepare your IceHRM API connection for a cloud or self-hosted environment.

## Prerequisites

Before starting this procedure, make sure that:

- You have access to an IceHRM instance.
- You have a valid IceHRM user account.
- You know whether your IceHRM installation is cloud-hosted or self-hosted.
- You have administrator privileges or can contact your IceHRM administrator.
- Your IceHRM installation supports the Recruitment API.

## Steps

### 1. Identify your deployment environment

Determine which type of IceHRM installation your organisation uses:

- **Cloud:** Your IceHRM instance is hosted and managed by IceHRM.
- **Self-hosted:** Your IceHRM instance is hosted on infrastructure managed by your organisation or hosting provider.

Your deployment environment determines the address used to access the API.

If you are unsure which environment your organisation uses, contact your system administrator.

### 2. Enable REST API access

If you have administrator privileges:

1. Sign in to your IceHRM account.
2. Navigate to **System > Settings > API**.
3. Enable REST API access if it is not already enabled.

If you do not have administrator privileges, ask your IceHRM administrator to enable REST API access.

The API Access tab only displays an access token when REST API access is enabled.

### 3. Locate your API Base URL

1. Sign in to your IceHRM user account.
2. Open **Personal Details**.
3. Select the **API Access** tab.
4. Locate the **API Base URL** field.
5. Copy the displayed URL.

The API Base URL is the starting address used to construct your API requests.

> **Note:** IceHRM documentation describes different Base URL formats across its configuration guides. Use the URL displayed in your own IceHRM instance rather than constructing it manually.

### 4. Understand the structure of an API request URL

An API request URL consists of two main components:

- **Base URL:** The address of the API for your IceHRM instance.
- **Endpoint path:** The path identifying the resource you want to retrieve.

For example, the `/jobs` endpoint is used to retrieve active job postings.

The following diagram illustrates how these components form a complete API request URL.

![Diagram showing how an API Base URL and an endpoint path are combined to form a complete API request URL.](https://raw.githubusercontent.com/beatrizprietor/icehrm-software/main/assets/diagrams/api-url-structure.svg)

*Figure 1. Structure of an API request URL (illustrative example).*

When combining the Base URL and the endpoint path, make sure there is only one forward slash between them.

### 5. Prepare your connection details

Store your API Base URL in a configuration file or an API client environment variable.

For example, you can use the variable name `base_url` to reference the address in subsequent requests.

Before proceeding, check that:

- The URL corresponds to your IceHRM instance.
- REST API access is enabled.
- Your installation supports the required recruitment endpoints.
- The connection uses HTTPS when available.

Do not store access tokens or other credentials in publicly accessible repositories.

## Result

You have prepared your IceHRM API connection and identified the Base URL required to construct API requests.

Your connection details are ready for the authentication procedure.

At this stage, API connectivity has not yet been verified through an HTTP request.

## Example

Consider a developer preparing an integration between a corporate career website and a self-hosted IceHRM instance.

The developer obtains the following illustrative Base URL from the API Access tab:

`https://hr.example.com/api/v1`

To retrieve active job postings, the developer combines the Base URL with the `/jobs` endpoint path.

The resulting request URL is:

`https://hr.example.com/api/v1/jobs`

The developer can then store the Base URL as a reusable configuration variable:

`base_url = https://hr.example.com/api/v1`

This allows the same Base URL to be reused when accessing other recruitment endpoints.

> **Note:** The domain and complete request URL used in this example are illustrative. Use the Base URL provided by your own IceHRM instance.

## Related Topics

- [Understanding the IceHRM Recruitment API](Understanding-the-IceHRM-Recruitment-API)
- [Authenticate API Requests Using a Personal Access Token](Authenticate-API-Requests-Using-a-Personal-Access-Token)
- [Make Your First API Request with Postman](Make-Your-First-API-Request-with-Postman)
- [API Error Codes and Troubleshooting Reference](API-Error-Codes-and-Troubleshooting-Reference)

## Source Documentation

- [IceHRM API Documentation](https://icehrm.com/docs/api-docs/)
- [IceHRM Authentication API](https://icehrm.com/docs/api-docs/authentication/)
- [Using REST API](https://icehrm.com/docs/api-sso/)
