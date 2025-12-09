# Devin Environment Setup for Chef

This document provides canonical environment configuration for running Chef locally, including WorkOS sign-in. It is designed for Devin AI sessions but applies to any local development setup.

## Overview

Chef uses a split authentication configuration with WorkOS:

- **Frontend** (`app/root.tsx`): Uses `@workos-inc/authkit-react` with `VITE_WORKOS_CLIENT_ID` from environment variables
- **Convex Backend** (`convex/auth.config.ts`): Uses `WORKOS_CLIENT_ID` from Convex Dashboard environment variables

Both values must match for authentication to work correctly.

## Required Secrets

The following secrets should be configured in the Devin Secrets Dashboard:

| Secret Name                    | Environment Variable           | Purpose                                      |
| ------------------------------ | ------------------------------ | -------------------------------------------- |
| `ANTHROPIC_API_KEY`            | `ANTHROPIC_API_KEY`            | Anthropic Claude API access                  |
| `OPENAI_API_KEY`               | `OPENAI_API_KEY`               | OpenAI API access                            |
| `GOOGLE_GENERATIVE_AI_API_KEY` | `GOOGLE_GENERATIVE_AI_API_KEY` | Google AI API (for test-kitchen evaluations) |
| `GOOGLE_API_KEY`               | `GOOGLE_API_KEY`               | Google AI API (for main app)                 |
| `XAI_API_KEY`                  | `XAI_API_KEY`                  | xAI API access                               |
| `VITE_CONVEX_URL`              | `VITE_CONVEX_URL`              | Convex deployment URL                        |
| `CONVEX_DEPLOYMENT`            | `CONVEX_DEPLOYMENT`            | Convex deployment identifier                 |

Note: `GOOGLE_API_KEY` and `GOOGLE_GENERATIVE_AI_API_KEY` can use the same key value. The main app expects `GOOGLE_API_KEY` while test-kitchen evaluations expect `GOOGLE_GENERATIVE_AI_API_KEY`.

## Canonical Configuration Files

### `.envrc` Template

Create a `.envrc` file in the repository root with the following content:

```bash
# Chef Development Environment Variables
# This file is gitignored - do not commit

# WorkOS Authentication (Frontend)
# Source of truth: .env.development
export VITE_WORKOS_CLIENT_ID=client_01K0YV0SNPRYJ5AV4AS0VG7T1J
export VITE_WORKOS_REDIRECT_URI=http://127.0.0.1:5173
export VITE_WORKOS_API_HOSTNAME=apiauth.convex.dev

# Development flags
export DISABLE_USAGE_REPORTING=1
export DISABLE_BEDROCK=1

# AI Provider API Keys (from Devin Secrets Dashboard)
# These use conditional exports to avoid overriding with empty values
[ -n "${ANTHROPIC_API_KEY}" ] && export ANTHROPIC_API_KEY
[ -n "${OPENAI_API_KEY}" ] && export OPENAI_API_KEY
[ -n "${GOOGLE_GENERATIVE_AI_API_KEY}" ] && export GOOGLE_GENERATIVE_AI_API_KEY
[ -n "${GOOGLE_API_KEY}" ] && export GOOGLE_API_KEY
[ -n "${XAI_API_KEY}" ] && export XAI_API_KEY

# Convex deployment (from Devin Secrets Dashboard or .env.local)
[ -n "${VITE_CONVEX_URL}" ] && export VITE_CONVEX_URL
[ -n "${CONVEX_DEPLOYMENT}" ] && export CONVEX_DEPLOYMENT
```

After creating the file, run:

```bash
direnv allow
```

**Important**: Do NOT set `WORKOS_CLIENT_ID` in `.envrc`. This variable belongs only in the Convex Dashboard environment variables.

### `.env.local` Template

Create a `.env.local` file in the repository root with the following content:

```bash
# Chef Local Development Environment
# This file is gitignored - do not commit

# WorkOS Authentication (Frontend)
# These must match the values in .env.development
VITE_WORKOS_CLIENT_ID=client_01K0YV0SNPRYJ5AV4AS0VG7T1J
VITE_WORKOS_REDIRECT_URI=http://127.0.0.1:5173
VITE_WORKOS_API_HOSTNAME=apiauth.convex.dev

# Convex Configuration
VITE_CONVEX_URL=http://127.0.0.1:3210
VITE_CONVEX_SITE_URL=http://127.0.0.1:3210
CONVEX_DEPLOYMENT=anonymous:anonymous-devinchef

# WorkOS Backend (for npx convex env set)
# This is set in Convex Dashboard, not here, but documented for reference
# WORKOS_CLIENT_ID=client_01K0YV0SNPRYJ5AV4AS0VG7T1J
```

## WorkOS Sign-In Verification

To verify WorkOS sign-in is configured correctly, follow these steps:

### Step 1: Verify Frontend Configuration

Check that `.env.development`, `.envrc`, and `.env.local` all have the same `VITE_WORKOS_CLIENT_ID`:

```bash
cd ~/repos/chef

# Source of truth
grep VITE_WORKOS_CLIENT_ID .env.development

# Local overrides (should match or be absent)
grep -E "WORKOS|VITE_WORKOS" .envrc 2>/dev/null || echo ".envrc not found"
grep -E "WORKOS|VITE_WORKOS" .env.local 2>/dev/null || echo ".env.local not found"
```

Expected value: `client_01K0YV0SNPRYJ5AV4AS0VG7T1J`

### Step 2: Verify Convex Backend Configuration

Check the Convex Dashboard environment variables:

```bash
# Set WORKOS_CLIENT_ID in Convex if not already set
npx convex env set WORKOS_CLIENT_ID client_01K0YV0SNPRYJ5AV4AS0VG7T1J
```

Alternatively, verify in the Convex Dashboard:

1. Go to the Convex Dashboard for your deployment
2. Navigate to **Settings > Environment Variables**
3. Verify `WORKOS_CLIENT_ID` equals `client_01K0YV0SNPRYJ5AV4AS0VG7T1J`
4. Navigate to **Settings > Authentication** and confirm:
   - `Application ID` equals your `WORKOS_CLIENT_ID`
   - The `Issuer` URL contains the same client ID
   - The `JWKS URL` contains the same client ID

### Step 3: Test Sign-In Flow

1. Start the development servers:

```bash
# Terminal 1: Start Convex backend
npx convex dev

# Terminal 2: Start frontend
pnpm run dev
```

2. Navigate to http://127.0.0.1:5173 (NOT localhost)
3. Click "Sign in"
4. Verify the WorkOS login page URL contains `client_id=client_01K0YV0SNPRYJ5AV4AS0VG7T1J`
5. Complete sign-in and verify no CORS errors occur

## Common Issues

### CORS Error on Sign-In

**Symptom**: "Response to preflight request doesn't pass access control check: Redirect is not allowed"

**Cause**: Mismatch between frontend `VITE_WORKOS_CLIENT_ID` and backend `WORKOS_CLIENT_ID`

**Fix**: Ensure both values are `client_01K0YV0SNPRYJ5AV4AS0VG7T1J`

### Wrong `client_id` in WorkOS URL

**Symptom**: WorkOS login page URL shows unexpected `client_id` parameter

**Cause**: `.envrc` or `.env.local` has incorrect `VITE_WORKOS_CLIENT_ID`

**Fix**: Update the value to match `.env.development`

### WebSocket Connection Refused (Port 3210)

**Symptom**: `ERR_CONNECTION_REFUSED` to port 3210

**Cause**: Convex backend not running

**Fix**: Start `npx convex dev` in a separate terminal

### GitHub API Rate Limit

**Symptom**: `npx convex dev` fails with rate limit error

**Fix**: Run `npx convex disable-local-deployments` to switch to cloud deployment

## Quick Setup Script

For convenience, here's a script to set up the environment:

```bash
#!/bin/bash
# setup-chef-env.sh - Run from the chef repository root

cd ~/repos/chef

# Create .envrc
cat > .envrc << 'EOF'
# Chef Development Environment Variables
export VITE_WORKOS_CLIENT_ID=client_01K0YV0SNPRYJ5AV4AS0VG7T1J
export VITE_WORKOS_REDIRECT_URI=http://127.0.0.1:5173
export VITE_WORKOS_API_HOSTNAME=apiauth.convex.dev
export DISABLE_USAGE_REPORTING=1
export DISABLE_BEDROCK=1

[ -n "${ANTHROPIC_API_KEY}" ] && export ANTHROPIC_API_KEY
[ -n "${OPENAI_API_KEY}" ] && export OPENAI_API_KEY
[ -n "${GOOGLE_GENERATIVE_AI_API_KEY}" ] && export GOOGLE_GENERATIVE_AI_API_KEY
[ -n "${GOOGLE_API_KEY}" ] && export GOOGLE_API_KEY
[ -n "${XAI_API_KEY}" ] && export XAI_API_KEY
[ -n "${VITE_CONVEX_URL}" ] && export VITE_CONVEX_URL
[ -n "${CONVEX_DEPLOYMENT}" ] && export CONVEX_DEPLOYMENT
EOF

# Create .env.local
cat > .env.local << 'EOF'
VITE_WORKOS_CLIENT_ID=client_01K0YV0SNPRYJ5AV4AS0VG7T1J
VITE_WORKOS_REDIRECT_URI=http://127.0.0.1:5173
VITE_WORKOS_API_HOSTNAME=apiauth.convex.dev
VITE_CONVEX_URL=http://127.0.0.1:3210
VITE_CONVEX_SITE_URL=http://127.0.0.1:3210
CONVEX_DEPLOYMENT=anonymous:anonymous-devinchef
EOF

# Allow direnv
direnv allow

# Set Convex backend env var
npx convex env set WORKOS_CLIENT_ID client_01K0YV0SNPRYJ5AV4AS0VG7T1J

echo "Environment setup complete!"
echo "Start servers with:"
echo "  Terminal 1: npx convex dev"
echo "  Terminal 2: pnpm run dev"
echo "  Then visit: http://127.0.0.1:5173"
```

## Forbidden Actions

- Do not commit `.envrc` or `.env.local` files (they are gitignored)
- Do not change the client ID in `.env.development` (this is the source of truth)
- Do not modify `convex/auth.config.ts` to hardcode client IDs
- Do not edit the Authentication Configuration panel fields directly in Convex Dashboard
- Do not set `WORKOS_CLIENT_ID` in `.envrc` (it belongs only in Convex env vars)

## Reference

- **WorkOS Client ID (canonical)**: `client_01K0YV0SNPRYJ5AV4AS0VG7T1J`
- **Redirect URI**: `http://127.0.0.1:5173` (must use `127.0.0.1`, not `localhost`)
- **API Hostname**: `apiauth.convex.dev`
- **Frontend port**: 5173
- **Convex backend port**: 3210
