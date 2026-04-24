# Privacy Policy for SmartSegments MCP

**Last Updated Date**: April 21, 2026

## Introduction
This Privacy Policy clarifies how SmartSegments ("we", "us") collects, utilizes, and protects your information when you connect our Model Context Protocol (MCP) server to AI Assistants via Google OAuth.

## Information We Collect

### 1. Google Account Data
When you authorize the SmartSegments MCP through Google OAuth, we temporarily process:
- Your Google Email Address
- Your Google Identity (`sub` OpenID claim)
- An ephemeral Google OAuth Access Token

### 2. BigQuery Data Streams
Our service acts as a pass-through proxy. When an Artificial Intelligence tool requests data on your behalf, we transmit the query securely to Google Cloud BigQuery. We do not copy, log, or persist the raw records (e.g. ticket sales, individual profiles, metric rows) retrieved from our BigQuery environment on any of our intermediary servers.

## How We Use Your Information

1. **Authorization Verification**: Your identity footprint (`sub`) is used to mathematically constrain your data access, matching your Google Cloud roles strictly to ensure multi-tenant container isolation.
2. **Billing and Cost Protection**: We track metrics like "Total Bytes Billed" per user session to mathematically stop excessively costly queries (AI Hallucinations).
3. **Impersonation Execution**: The Access Token is used momentarily and exclusively to pass your precise identity along to BigQuery so all auditing trails reflect your real identity.

## Information Sharing
We **do not** sell, lease, or distribute your identity or underlying queries to any third-party marketing services. Your Data limits and identity are exchanged strictly between the connected AI Platform (e.g. Anthropic) and our internal Google Cloud Platform. 

## Data Retention and Logs
We discard your Access Token dynamically when the session concludes (or your pod spins down). We maintain aggregate usage metrics linked to your Account ID inside Google Cloud Firestore solely to provide auditing and error tracking. 

## Contact Us
If you have questions about this Privacy Policy, your Google permissions, or wish to revoke access, please disconnect our App from your Google Account settings, or contact us via this Repository's Issue Tracker.
