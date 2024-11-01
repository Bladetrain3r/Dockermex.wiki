# API Documentation
Overview
This API is designed to manage and interact with Odamex services, including uploading WAD files, listing configurations, and creating custom service configurations based on provided files. The API enables secure and efficient handling of game resources and configuration data, and it provides the endpoints necessary to manage and deploy game instances dynamically.

## Table of Contents
- [Specifications for the API Document Endpoint](https://github.com/Bladetrain3r/Dockermex/wiki/_new#specifications-for-the-api-document-endpoint)
- [Current Endpoints Overview](https://github.com/Bladetrain3r/Dockermex/wiki/_new#current-endpoints-overview)

## Specifications for the API Document Endpoint
The /api-docs endpoint provides a comprehensive documentation of all available API endpoints, including request methods, parameters, example responses, and any other necessary details. It returns a JSON document that serves as a reference for developers and integrators to interact with the API.

- Endpoint: /api-docs
- Method: GET

- Response Format: The response is a JSON object structured with the following fields:

- title: The title or name of the API.
- version: Current version of the API.
- endpoints: An array containing details of each available endpoint, including:
- path: The URL path of the endpoint.
- method: HTTP method used by the endpoint (e.g., GET, POST).
- description: A brief description of the endpoint's purpose.
- parameters: An object defining any required or optional parameters for the endpoint, including:
- name: Name of the parameter.
- type: Data type (e.g., string, boolean).
- required: Whether the parameter is required (true or false).
- description: A brief explanation of the parameter's purpose.
- exampleRequest: An example request format for interacting with the endpoint.
- exampleResponse: A sample response object showing what the endpoint returns.

```json
{
  "title": "Odamex API",
  "version": "1.0",
  "endpoints": [
    {
      "path": "/submit-wad",
      "method": "POST",
      "description": "Uploads a .wad file and saves it to the appropriate directory.",
      "parameters": [
        {
          "name": "wadfile",
          "type": "file",
          "required": true,
          "description": "The .wad file to upload."
        },
        {
          "name": "hash",
          "type": "string",
          "required": true,
          "description": "SHA-256 hash of the file for integrity verification."
        },
        {
          "name": "iwad",
          "type": "boolean",
          "required": false,
          "description": "Indicates if the file is an IWAD (default is false)."
        }
      ],
      "exampleRequest": {
        "method": "POST",
        "url": "/submit-wad",
        "form-data": {
          "wadfile": "[file]",
          "hash": "abcd1234...",
          "iwad": "true"
        }
      },
      "exampleResponse": {
        "message": "File uploaded successfully",
        "filename": "example.wad",
        "hash": "abcd1234..."
      }
    }
  ]
}
```