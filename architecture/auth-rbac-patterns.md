# Auth and RBAC Patterns

## Overview

These are reusable authorization patterns I use when building SaaS applications with organizations, teams, admin areas, and role-based access control. The goal is to keep identity, sessions, permissions, and data boundaries explicit.

## Identity Provider Is Not the Authorization Source

An identity provider answers who the user is. It should not be treated as the complete source of what the user can do inside a product. Application-specific permissions belong in the application backend and database model.

## Backend-Authoritative Sessions

The backend should validate sessions before serving protected data or performing privileged actions. Frontend state can improve user experience, but it should not be trusted as the final security boundary.

## Organization Membership Checks

For multi-tenant SaaS systems, backend routes should verify that the authenticated user belongs to the organization they are trying to access. Membership checks should happen before reading or modifying organization-scoped data.

## RBAC Permissions

Roles should map to explicit permissions instead of being scattered through UI conditionals. This keeps authorization easier to audit, test, and update as the product grows.

## Row-Level and Tenant Isolation Concepts

Tenant-aware queries should include organization or tenant context so data access stays scoped. Depending on the system, this can be enforced through backend query patterns, database constraints, row-level security, or a combination of controls.

## Secure API Boundaries

APIs should reject unauthorized access even when a user manually calls endpoints outside the intended UI. Admin routes, billing routes, export functions, and destructive actions need backend-side checks.

## Practical Review Questions

- Does the backend verify organization membership for protected routes?
- Are roles mapped to clear permissions?
- Can a user access another tenant's data by changing an ID?
- Are admin endpoints protected on the server side?
- Are JWT/session claims validated before use?
- Does the frontend hide controls only for UX, or is the backend also enforcing access?

## Public-Safe Notes

These patterns are intentionally general. They do not include private schemas, client-specific implementation details, exploit steps, internal endpoints, or confidential authorization logic.
