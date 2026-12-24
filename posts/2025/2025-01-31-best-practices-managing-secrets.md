---
title: "Best Practices for Managing Secrets in Production"
slug: "best-practices-managing-secrets-production"
author: "DotEnv Team"
date: "2025-01-31"
category: "Best Practices"
tags: ["production", "security", "devops", "secrets-management"]
featured_image: "../images/production-security.jpg"
excerpt: "Learn battle-tested strategies for managing secrets in production environments. From rotation policies to access controls, we cover everything you need to secure your infrastructure."
published: true
featured: false
---

# Best Practices for Managing Secrets in Production

Managing secrets in production is like handling nuclear launch codes - one mistake can be catastrophic. Yet many teams still treat production secrets with the same casualness as development configs. This guide provides battle-tested practices that will transform your secret management from a liability into a strength.

## The Production Secret Hierarchy

Not all secrets are created equal. Understanding their hierarchy is crucial:

```
CRITICAL (Immediate business impact)
├── Payment Gateway Keys (Stripe, PayPal)
├── Database Master Credentials
├── AWS Root Access Keys
└── Encryption Master Keys

HIGH (Significant operational impact)
├── API Keys for Core Services
├── OAuth Client Secrets
├── Service Account Credentials
└── SSL/TLS Private Keys

MEDIUM (Limited scope impact)
├── Third-party Integration Keys
├── Monitoring Service Tokens
├── Cache Credentials
└── Development Environment Secrets

LOW (Minimal impact)
├── Analytics Tokens
├── Public API Keys
└── Feature Flag Keys
└── Read-only Access Tokens
```

## Core Principles of Production Secret Management

### 1. **The Principle of Least Privilege**

Every system and person should have the minimum access required:

```yaml
# Role-based secret access
production_database:
  admin_role:
    - users: ["dba_team"]
    - permissions: ["read", "write", "rotate"]
    - secrets: ["master_password", "replication_key"]
  
  app_role:
    - users: ["application_servers"]
    - permissions: ["read"]
    - secrets: ["app_user_password"]
  
  readonly_role:
    - users: ["monitoring_systems"]
    - permissions: ["read"]
    - secrets: ["readonly_password"]
```

### 2. **The Principle of Separation**

Never mix production and non-production secrets:

```javascript
// ❌ BAD: Single configuration for all environments
const config = {
  dev: { db: "dev_password" },
  prod: { db: "prod_password" } // Production exposed in dev!
};

// ✅ GOOD: Completely separate secret stores
const config = getSecretsForEnvironment(process.env.NODE_ENV);
```

### 3. **The Principle of Rotation**

Static secrets are sitting ducks. Implement rotation schedules:

| Secret Type | Rotation Frequency | Method |
|------------|-------------------|---------|
| Database Passwords | 30 days | Automated with zero downtime |
| API Keys | 90 days | Rolling deployment |
| OAuth Secrets | 180 days | Coordinated rotation |
| Encryption Keys | 365 days | Key versioning |
| Service Tokens | 7 days | Automatic refresh |

## Implementing Secure Secret Storage

### Option 1: Hardware Security Modules (HSMs)

For maximum security, use HSMs:

```python
# Using AWS CloudHSM
import boto3
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding

hsm_client = boto3.client('cloudhsmv2')

def encrypt_secret(plaintext, key_handle):
    # Encryption happens in hardware
    return hsm_client.encrypt(
        KeyHandle=key_handle,
        Plaintext=plaintext,
        EncryptionAlgorithm='AES_256_GCM'
    )
```

### Option 2: Cloud Provider Secret Managers

Leverage platform-native solutions:

```javascript
// AWS Secrets Manager with automatic rotation
const AWS = require('aws-sdk');
const secretsManager = new AWS.SecretsManager();

async function getSecret(secretName) {
  try {
    const data = await secretsManager.getSecretValue({
      SecretId: secretName,
      VersionStage: "AWSCURRENT"
    }).promise();
    
    return JSON.parse(data.SecretString);
  } catch (error) {
    // Handle rotation in progress
    if (error.code === 'DecryptionFailureException') {
      // Try previous version during rotation
      return getSecretVersion(secretName, "AWSPREVIOUS");
    }
    throw error;
  }
}
```

### Option 3: Dedicated Secret Management Platforms

Use specialized tools like DotEnv:

```bash
# Pull production secrets into a .env file
dotenv pull my-app/production/web --output .env

# Load them into the environment and start your application
set -a; . ./.env; set +a
node server.js
```

## Advanced Access Control Strategies

### Time-Based Access

Implement just-in-time access for sensitive operations:

```python
from datetime import datetime, timedelta
import jwt

def generate_temp_access_token(user_id, secret_name, duration_minutes=15):
    payload = {
        'user_id': user_id,
        'secret_name': secret_name,
        'exp': datetime.utcnow() + timedelta(minutes=duration_minutes),
        'permissions': ['read'],
        'ip_restriction': get_client_ip()
    }
    return jwt.encode(payload, SIGNING_KEY, algorithm='HS256')
```

### Geographic Restrictions

Limit secret access by location:

```javascript
const allowedRegions = ['us-east-1', 'eu-west-1'];

function validateAccessLocation(request) {
  const requestRegion = getAWSRegion(request.sourceIp);
  
  if (!allowedRegions.includes(requestRegion)) {
    logSecurityEvent({
      type: 'UNAUTHORIZED_REGION_ACCESS',
      region: requestRegion,
      secret: request.secretName
    });
    throw new UnauthorizedError('Access denied from this region');
  }
}
```

### Multi-Factor Authentication for Secrets

Require additional verification for critical secrets:

```go
func accessCriticalSecret(secretName string, user User) (string, error) {
    // Step 1: Verify regular authentication
    if !user.IsAuthenticated() {
        return "", ErrNotAuthenticated
    }
    
    // Step 2: Require MFA for critical secrets
    if isCriticalSecret(secretName) {
        mfaToken := promptMFAToken(user)
        if !verifyMFAToken(user, mfaToken) {
            logSecurityAlert("Failed MFA for critical secret", user, secretName)
            return "", ErrMFARequired
        }
    }
    
    // Step 3: Additional approval for ultra-critical secrets
    if isUltraCriticalSecret(secretName) {
        if !hasApproval(user, secretName) {
            requestApproval(user, secretName)
            return "", ErrApprovalPending
        }
    }
    
    return fetchSecret(secretName)
}
```

## Monitoring and Auditing

### Real-Time Access Monitoring

Track every secret access:

```python
import logging
from datetime import datetime

class SecretAccessLogger:
    def __init__(self, alerting_service):
        self.alerting_service = alerting_service
        
    def log_access(self, user, secret_name, action, success):
        event = {
            'timestamp': datetime.utcnow().isoformat(),
            'user': user.id,
            'user_role': user.role,
            'secret_name': secret_name,
            'action': action,  # read, write, rotate, delete
            'success': success,
            'source_ip': user.ip_address,
            'user_agent': user.user_agent,
            'session_id': user.session_id
        }
        
        # Log to secure audit trail
        logging.info(f"SECRET_ACCESS: {json.dumps(event)}")
        
        # Real-time alerting for suspicious activity
        if self._is_suspicious(event):
            self.alerting_service.trigger_alert(event)
    
    def _is_suspicious(self, event):
        # Multiple failed attempts
        if not event['success'] and self._count_recent_failures(event['user']) > 3:
            return True
            
        # Unusual access time
        if self._is_outside_business_hours(event['timestamp']):
            return True
            
        # Accessing secrets outside normal pattern
        if self._is_anomalous_access(event['user'], event['secret_name']):
            return True
            
        return False
```

### Automated Compliance Reporting

Generate audit reports automatically:

```sql
-- Secret access audit query
WITH secret_access_summary AS (
  SELECT 
    user_id,
    secret_name,
    COUNT(*) as access_count,
    COUNT(DISTINCT DATE(timestamp)) as unique_days,
    MAX(timestamp) as last_access,
    SUM(CASE WHEN success = false THEN 1 ELSE 0 END) as failed_attempts
  FROM secret_access_logs
  WHERE timestamp >= NOW() - INTERVAL '30 days'
  GROUP BY user_id, secret_name
)
SELECT 
  u.name as user_name,
  u.role,
  s.secret_name,
  s.access_count,
  s.unique_days,
  s.last_access,
  s.failed_attempts,
  CASE 
    WHEN s.access_count > 100 THEN 'HIGH'
    WHEN s.failed_attempts > 0 THEN 'REVIEW'
    ELSE 'NORMAL'
  END as risk_level
FROM secret_access_summary s
JOIN users u ON s.user_id = u.id
ORDER BY risk_level DESC, access_count DESC;
```

## Secret Rotation Strategies

### Zero-Downtime Database Password Rotation

```python
async def rotate_database_password():
    # Step 1: Create new credentials
    new_password = generate_secure_password()
    
    # Step 2: Add new user with new password
    await db.execute(f"""
        CREATE USER '{APP_USER}_new' 
        IDENTIFIED BY '{new_password}'
    """)
    
    # Step 3: Grant same permissions
    await db.execute(f"""
        GRANT ALL PRIVILEGES ON myapp.* 
        TO '{APP_USER}_new'@'%'
    """)
    
    # Step 4: Update secret in secret manager
    await secret_manager.create_version(
        secret_name='db_password',
        secret_value=new_password,
        version_stage='AWSPENDING'
    )
    
    # Step 5: Deploy application with connection pool refresh
    await deploy_with_rolling_update()
    
    # Step 6: Verify new connections use new password
    await verify_connections_using_new_password()
    
    # Step 7: Promote new version
    await secret_manager.update_version_stage(
        secret_name='db_password',
        version_stage='AWSCURRENT',
        move_to_version='AWSPENDING'
    )
    
    # Step 8: Remove old user after grace period
    await schedule_cleanup(f"DROP USER '{APP_USER}'@'%'", delay_hours=24)
```

### API Key Rotation with Dual-Key Support

```javascript
class APIKeyRotation {
  async rotateKey(serviceName) {
    // Support two active keys during rotation
    const oldKey = await this.getActiveKey(serviceName);
    const newKey = await this.generateNewKey();
    
    // Step 1: Add new key to service
    await this.addKeyToService(serviceName, newKey, 'secondary');
    
    // Step 2: Update all clients to use new key
    await this.updateClients(serviceName, newKey);
    
    // Step 3: Monitor old key usage
    const gracePeriod = 7 * 24 * 60 * 60 * 1000; // 7 days
    await this.monitorKeyUsage(oldKey, gracePeriod);
    
    // Step 4: Deactivate old key
    await this.deactivateKey(serviceName, oldKey);
    
    // Step 5: Archive for compliance
    await this.archiveKey(oldKey, {
      deactivatedAt: new Date(),
      reason: 'scheduled_rotation',
      replacedBy: newKey.id
    });
  }
}
```

## Emergency Procedures

### Secret Compromise Response Plan

When a secret is compromised:

```bash
#!/bin/bash
# emergency-secret-rotation.sh
set -euo pipefail

SECRET_PATH=$1   # e.g. my-app/production/web
ENV_FILE=$2      # the full .env for that path, with the new value

echo "🚨 EMERGENCY SECRET ROTATION INITIATED"
echo "Path: $SECRET_PATH"

# Step 1: Revoke the compromised credential at its provider
# (database, payment gateway, cloud console) and issue a new one.

# Step 2: Record the current version history before changing anything
dotenv secret versions "$SECRET_PATH"

# Step 3: Push the file containing the new value
dotenv push "$SECRET_PATH" "$ENV_FILE" --force

# Step 4: Redeploy so every system pulls the new value
./deploy.sh

# Step 5: Notify security team
./notify-security-team.sh "$SECRET_PATH"
```

If the exposed credential was a DotEnv API key, rotate it with `dotenv apikeys rotate <key-id>`, which invalidates the old token immediately. If a server-managed encryption key was exposed, rotate it with `dotenv key rotate my-app --history-policy=re_encrypt` so backup versions move onto the new key as well; client-managed keys are rotated from the DotEnv dashboard. Every change is recorded in your organization's activity log in the DotEnv dashboard.

## Production Checklist

Before going to production, ensure:

- [ ] All secrets are encrypted at rest and in transit
- [ ] Rotation policies are implemented and tested
- [ ] Access controls follow least privilege principle
- [ ] Audit logging captures all secret operations
- [ ] Emergency response procedures are documented
- [ ] Regular security drills are scheduled
- [ ] Compliance requirements are met
- [ ] Backup and recovery procedures are tested
- [ ] Multi-factor authentication is required for critical secrets
- [ ] Monitoring alerts are configured and tested

## Conclusion

Production secret management is not a one-time setup but an ongoing practice. By implementing these best practices, you create a robust security posture that protects your most sensitive data while maintaining operational efficiency.

Remember: the best secret is one that rotates automatically, is accessed minimally, and is monitored constantly.

[Implement Production-Ready Secret Management with DotEnv](https://dotenv.cloud/register) | [Read Our Security Overview](https://dotenv.cloud/security)

---

*Have questions about running DotEnv in production? [Get in touch](https://dotenv.cloud/contact).*