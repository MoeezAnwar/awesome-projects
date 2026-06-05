# Eventetrics Architecture

## Overview

Eventetrics uses a SaaS architecture built around a Next.js application, backend services, PostgreSQL data storage, identity integration, and AWS-managed infrastructure. This document describes the public-safe high-level structure only.

## Frontend

The frontend is built with Next.js and TypeScript. It handles user workflows for organization management, event setup, attendee operations, and check-in-related interfaces. UI routes are treated as presentation and workflow surfaces, not as the source of authorization truth.

## Backend

Backend logic owns workflow validation, organization scoping, permission checks, data access, and integration with async services. API boundaries are designed so privileged actions require backend-side authorization before data is read or modified.

## Database

PostgreSQL is used for relational data such as organizations, members, roles, events, attendees, and workflow state. Tenant-aware data access is a core design concern.

## Auth

Clerk provides identity and authentication. Application authorization is handled separately through backend checks for organization membership, role permissions, and event-level access.

## Cloud Infrastructure

The AWS architecture includes ECS Fargate for containerized services, an Application Load Balancer for routing, Amazon RDS for PostgreSQL, Valkey/Redis for cache/session-adjacent workloads, S3 for object storage, and CloudFront for content delivery.

## Queue/Async Processing

SQS and EventBridge are used for asynchronous workflows where background processing is more appropriate than blocking request/response paths.

## Storage

S3 stores public-safe or permission-controlled assets associated with application workflows. CloudFront can be used for optimized delivery where appropriate.

## Security Considerations

- Backend-authoritative authorization
- Organization and tenant isolation
- Least-privilege access patterns
- Secret management outside source control
- Private infrastructure configuration
- Separation between identity provider data and application permissions

## What Is Intentionally Omitted

This document excludes repository code, infrastructure identifiers, account IDs, environment names, private URLs, database schemas, secrets, deployment scripts, customer data, and internal operational details.
