# Eventetrics

## Overview

Eventetrics is an event management SaaS platform for organizers, agencies, and internal teams. It is designed around structured event operations, organization-based access, attendee workflows, and cloud-hosted backend services.

## Problem

Event teams need a central system to manage event setup, attendee records, operational workflows, and check-in activity without relying on scattered spreadsheets or one-off tools. The platform focuses on making event data easier to manage while keeping access scoped to the correct organization and role.

## My Role

I worked on the product architecture, full-stack implementation, backend workflows, authentication and authorization model, database design, and AWS deployment structure.

## Tech Stack

- Next.js
- TypeScript
- Node.js
- PostgreSQL
- AWS ECS Fargate
- AWS Application Load Balancer
- Amazon RDS
- Valkey/Redis
- Amazon S3
- Amazon CloudFront
- Amazon SQS
- Amazon EventBridge
- Clerk

## Key Features

- Organization-based project and event management
- Role-based access control for team members
- Event setup and operational workflows
- Attendee management flows
- QR/check-in logic for event entry operations
- Cloud-hosted application and backend services
- Storage and delivery patterns for event-related assets
- Asynchronous processing for background workflows

## Engineering Focus

The main engineering focus was building a SaaS foundation that separates tenant data, protects organization workflows, and keeps backend authorization authoritative. The system uses PostgreSQL for relational data modeling, Clerk for identity, backend checks for organization membership and role permissions, and AWS services for deployment, storage, networking, and async processing.

## Challenges Solved

- Designing organization-scoped access so users only interact with the correct event data
- Structuring event and attendee workflows without coupling UI state directly to backend permissions
- Planning cloud infrastructure around separate application, database, cache, storage, and queue concerns
- Keeping the architecture public-safe while still documenting the meaningful engineering decisions

## Current Status

Private commercial project. Source code and infrastructure details are not public.

## Public-Safe Notes

This document intentionally excludes source code, deployment identifiers, database schemas, internal endpoints, credentials, customer data, and private operational details.
