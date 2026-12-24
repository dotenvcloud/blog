---
title: "Introducing DotEnv: The Next Generation of Environment Variable Management"
slug: "introducing-dotenv-next-generation-environment-variable-management"
author: "DotEnv Team"
date: "2025-01-29"
category: "Announcements"
tags: ["launch", "product", "security", "devops"]
featured_image: "../images/dotenv-launch.jpg"
excerpt: "Today, we're excited to announce DotEnv - a revolutionary platform that transforms how teams manage environment variables and secrets across their entire infrastructure."
published: true
featured: true
---

# Introducing DotEnv: The Next Generation of Environment Variable Management

After months of development and feedback from hundreds of developers, we're thrilled to announce the official launch of DotEnv - a comprehensive platform designed to solve the critical challenges of environment variable and secret management in modern software development.

## The Problem We're Solving

Environment variables are the backbone of application configuration, yet they remain one of the most vulnerable aspects of software infrastructure. Recent studies show that:

- **83%** of data breaches involve exposed credentials
- **65%** of developers admit to committing secrets to repositories
- **$4.35 million** - average cost of a data breach in 2024

Traditional approaches to managing environment variables are fundamentally broken. Developers resort to insecure practices like sharing .env files via Slack, storing secrets in plain text, or using outdated rotation strategies that leave systems vulnerable.

## Enter DotEnv: Security Meets Simplicity

DotEnv reimagines environment variable management from the ground up. We've built a platform that makes security not just possible, but effortless.

### Key Features That Set Us Apart

#### 1. **Client-Side Encryption**
Every secret in DotEnv is encrypted with AES-256-GCM, and the CLI does the encrypting and decrypting on your machine, so secrets travel and rest as ciphertext. Choose client-managed encryption and the key never leaves your hands: not even we can read your secrets.

```bash
# Secrets are encrypted locally before they are uploaded
dotenv push my-app/production/web .env
```

#### 2. **Intelligent Access Control**
Fine-grained permissions ensure that team members only access the secrets they need. DotEnv provides:

- Organization roles and teams for your people
- A clear hierarchy of project, target and environment (for example `my-app/production/web`)
- API keys limited to exactly the permissions they need, with optional expiry dates
- An activity log that records changes and secret access across your organization

#### 3. **Seamless Integration**
DotEnv works with your existing workflow. Pull secrets into a `.env` file, or export them in the format your tooling expects:

```bash
# Write a .env file for local development
dotenv pull my-app/production/web --output .env

# Or print shell exports, JSON, YAML or Dockerfile ENV lines
dotenv export my-app/production/web --format shell
```

#### 4. **Version History and Key Rotation**
Every push records a backup version, so you can see what changed and roll back:

- Browse and diff previous versions of your secrets
- Restore any version without losing history
- Rotate encryption keys and API keys when needed

#### 5. **One Source of Truth**
Update a secret once, and every developer machine, CI job and server gets the new value on its next pull - from local development to production servers.

## Built for Modern Development Teams

### For Developers
- **Local Development**: Sync your environment with a single command
- **Version Control**: Track changes and roll back when needed
- **Hierarchical Inheritance**: Share defaults at the project level and override them per target and environment
- **Language Support**: A Go SDK today, with JavaScript/TypeScript and PHP SDKs on the way

### For DevOps Engineers
- **CI/CD Integration**: Run the CLI in any pipeline, with step-by-step guides for GitHub Actions, GitLab CI, Azure DevOps, Docker, Kubernetes and AWS
- **Multiple Output Formats**: `.env`, JSON, YAML, shell and Dockerfile
- **Scoped API Keys**: Give each pipeline its own read-only key

### For Security Teams
- **Activity Log**: Visibility into who changed or accessed which secrets
- **Two-Factor Authentication**: Protect every account with a second factor
- **Key Rotation**: Rotate encryption keys and re-encrypt history after an exposure
- **Least Privilege**: API keys can only perform the operations their permissions allow

## Getting Started is Simple

1. **Install the CLI**
   ```bash
   brew tap dotenvcloud/tap
   brew install dotenv-cli
   ```
   Binaries for macOS, Linux and Windows are also available on the [releases page](https://github.com/dotenvcloud/cli/releases).

2. **Log In**
   ```bash
   dotenv login
   ```

3. **Create Your Project**

   In the DotEnv dashboard, create a project with a target and an environment - for example `my-app` → `production` → `web`.

4. **Push Your Secrets**
   ```bash
   dotenv push my-app/production/web .env
   ```

5. **Share With Your Team**

   Invite teammates from your organization's members page in the DotEnv dashboard, and organize them into teams.

## Pricing That Scales With You

We believe security should be accessible to everyone. Start free and upgrade as your team grows - see the [pricing page](https://dotenv.cloud/pricing) for current plans.

## What's Next?

This launch is just the beginning. Follow the [roadmap](https://dotenv.cloud/roadmap) to see what we're building next.

## Join the Revolution

Environment variable management doesn't have to be a security nightmare. With DotEnv, you can focus on building great software while we handle the complexity of keeping your secrets safe.

[Get Started Free](https://dotenv.cloud/register) | [View Documentation](https://dotenv.cloud/documentation) | [GitHub](https://github.com/dotenvcloud)

---

*Have questions? [Get in touch](https://dotenv.cloud/contact).*
