1. Run Book - Operations Guide
This document includes:

System Architecture Overview: Components and key features
Application Startup: Prerequisites and startup procedures
Monitoring & Health Checks: Both application and database health endpoints
Cache Management: Both API response cache and SSR content cache
Common Operations: Product API and SSR fallback operations
Troubleshooting Guide: Common issues and their resolutions
Performance Monitoring: Key metrics to track
Maintenance Procedures: Daily, weekly, and monthly tasks
Emergency Procedures: Steps for critical situations

2. Integration Guide - Frontend Integration
This document addresses all the integration aspects you mentioned:
REST APIs & GraphQL

Complete endpoint documentation with examples
Clear URL structure and HTTP methods
Proper status codes (200, 404, 500)
JSON response formats

Authentication & Authorization

JWT token authentication patterns
Role-based access control recommendations
CORS configuration
Security headers implementation

Data Contract & Schema

Standardized data formats
JSON schemas and validation rules
Consistent field naming conventions
Error message structures

Error Handling

Robust error management strategies
Standardized error response format
Timeout handling and retry logic
Graceful degradation strategies

Communication Patterns

Synchronous calls for immediate responses
Cache-first strategy implementation
SSR integration patterns

Documentation & Testing

API documentation with examples
Test endpoints and sandbox environment
cURL examples for testing
Frontend integration examples (React, Vue, Angular)

Performance Considerations

Response caching strategies
Client-side and service worker caching
Data optimization techniques
Compression handling