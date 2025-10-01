
## Overview

The backend architecture is built using Python with Flask as the primary web framework, providing a RESTful API interface for frontend communication. The system integrates with GitLab's REST API to retrieve project member information and serves this data through structured API endpoints.

## Technology Stack

### Core Framework

The backend leverages Flask, a lightweight WSGI web application framework that provides the routing infrastructure for our API endpoints. Flask's simplicity and flexibility make it well-suited for creating RESTful services with minimal overhead.

### Database Layer

Flask-SQLAlchemy serves as the Object-Relational Mapping (ORM) layer, providing database abstraction and model management capabilities. The system uses PostgreSQL as the primary database, accessed through the psycopg2 adapter, which offers robust performance and reliability for production workloads.

### External API Integration

The python-gitlab library handles communication with GitLab's REST API, enabling programmatic access to project repository information, including member details and project metadata. This integration allows real-time retrieval of team information without manual data entry or maintenance.

### Cross-Origin Resource Sharing

Flask-CORS is implemented to handle cross-origin requests, enabling secure communication between the frontend and backend when deployed across different domains or ports during development and production scenarios.

### Production Deployment

Gunicorn serves as the WSGI HTTP server for production deployment, providing process management, load balancing, and improved performance characteristics compared to Flask's built-in development server.

## API Architecture

### Endpoint Structure

The API follows RESTful conventions with endpoints structured under the `/api/*` namespace. The primary endpoint `/api/about` specifically handles GitLab integration requests, serving as the bridge between the frontend and GitLab's repository data. This is currently the only example on the website that actually calls a RESTful API ([GitLab REST API](https://docs.gitlab.com/api/rest/))

### Data Flow

When a request is made to `/api/about/`, the backend initiates a connection to GitLab's REST API using the configured authentication credentials. The system retrieves member information from the specified project repository, processes the data into a standardized format, and returns the structured response to the frontend client. 

> [!note]
>
> More data flows will be added as we refine this project

### Error Handling

The system implements comprehensive error handling for GitLab API failures, network timeouts, and authentication issues, ensuring graceful degradation and meaningful error responses to frontend clients.

## Security Considerations

The backend implements secure practices for API key management and external service authentication. GitLab API tokens are stored securely and transmitted over HTTPS connections. CORS policies are configured to restrict access to authorized frontend domains only.

## Performance Optimization (In Theory for Later)

Database queries are optimized through SQLAlchemy's query optimization features, while GitLab API responses are processed efficiently to minimize latency. The system is designed to handle concurrent requests through Gunicorn's multi-worker architecture.

## Scalability

The modular architecture allows for horizontal scaling through additional Gunicorn workers and database connection pooling. The stateless API design ensures compatibility with load balancing and distributed deployment strategies.

## Development and Maintenance

The codebase follows Python best practices with clear separation of concerns between routing logic, data processing, and external API integration. Dependencies are managed through the requirements.txt file, ensuring consistent deployment environments across development, staging, and production systems.

# TL;DR

Our backend is essentially a middleman service built with Python that handles data requests from our website. When someone visits our site and needs information about project team members, our backend automatically connects to GitLab (where our code is stored) and fetches that information in real-time.

Think of it like a restaurant server: the frontend (what users see) is like a customer placing an order, the backend is the server that takes that order to the kitchen, and GitLab is the kitchen that has all the ingredients (data). The server brings the prepared meal (formatted data) back to the customer.

We use a database to store any information we need to keep track of, and we have several tools that help us handle web requests, talk to GitLab's servers, and make sure everything runs smoothly when lots of people are using our site at the same time. The whole system is designed to be reliable and fast, so users get the information they need without delays or errors.