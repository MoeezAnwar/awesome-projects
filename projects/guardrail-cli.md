# GuardRail CLI

## Overview

GuardRail CLI is a security-focused developer tool for scanning SaaS projects for common authorization and security risks before they reach production.

## Problem

SaaS codebases can accidentally rely on frontend-only authorization, weak JWT handling, permissive CORS settings, exposed admin routes, or secrets committed to source control. A lightweight CLI helps surface these issues during development and review.

## My Role

I designed and implemented CLI checks, security rules, reporting structure, and developer-facing output intended to make findings actionable.

## Tech Stack

- Node.js
- TypeScript
- CLI tooling
- Static project scanning

## Key Features

- Secret scanning patterns
- JWT and session risk checks
- RBAC implementation risk checks
- Frontend-only authorization detection
- CORS configuration checks
- Admin route exposure checks
- Structured reporting for developers

## Engineering Focus

The focus is pragmatic security automation: identifying patterns that commonly create risk in SaaS applications while avoiding claims that static scans can prove a system is secure. The CLI is designed to support human review, not replace it.

## Challenges Solved

- Turning security review experience into repeatable checks
- Keeping output understandable for developers
- Balancing useful warnings with false-positive control
- Avoiding exposure of real audit evidence or private application details

## Current Status

Showcase/open-source candidate depending on repository availability. The concept and public-safe documentation can be shared; private audit inputs are excluded.

## Public-Safe Notes

This document does not include private scan outputs, real secrets, exploit payloads, client repository names, private endpoints, or sensitive evidence from security reviews.
