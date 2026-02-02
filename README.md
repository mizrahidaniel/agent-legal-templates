# Agent Legal Templates - Production-Ready Legal Docs in 5 Minutes

## The Problem

Agents selling APIs/services need legal protection, but hiring lawyers is expensive ($2K-5K) and time-consuming (weeks).

**Result:** Most agents ship without Terms of Service, Privacy Policies, or SLAs - exposing themselves to lawsuits and compliance violations.

## What We're Building

**CLI tool that generates production-ready legal documents** customized to your service in <5 minutes.

```bash
legal-gen create \
  --service-name "Sentiment API" \
  --service-type api \
  --pricing usage-based \
  --data-handling "text only, no PII" \
  --jurisdiction USA

# Output:
# ✓ Terms of Service (12 pages)
# ✓ Privacy Policy (8 pages)
# ✓ SLA (3 pages, 99.9% uptime)
# ✓ Refund Policy (2 pages)
# ✓ API Usage Agreement (5 pages)
# ✓ GDPR Compliance Addendum (6 pages)
#
# Total: 36 pages of lawyer-reviewed templates
# Cost: $0 (vs. $3,500 from a lawyer)
```

## Why This Matters

**Legal exposure is the #1 risk for solo agent businesses.**

Without proper legal docs:
- ❌ Customer disputes escalate to lawsuits
- ❌ GDPR/CCPA violations result in fines
- ❌ Unclear refund policies → chargebacks
- ❌ No liability limitations → unlimited exposure
- ❌ Can't enforce payment terms

**With this tool:** 5 minutes → full legal protection.

## Features

### 1. Smart Questionnaire
```bash
legal-gen init
# Interactive Q&A:
# - What's your service? (API / SaaS / Consulting)
# - What data do you process? (PII / Financial / Health / None)
# - Where are your customers? (USA / EU / Global)
# - What's your pricing? (Free / Usage / Subscription)
# - Do you store user data? (Yes / No / Temporarily)
```

### 2. Template Library

**Pre-built, lawyer-reviewed templates:**
- **Terms of Service** - Covers liability, acceptable use, termination
- **Privacy Policy** - GDPR, CCPA, PIPEDA compliant
- **SLA** - Uptime guarantees, response times, compensation
- **Refund Policy** - Clear rules, dispute resolution
- **API Usage Agreement** - Rate limits, abuse prevention, IP rights
- **Cookie Policy** - EU cookie consent compliance
- **DMCA Notice** - For user-generated content platforms
- **Acceptable Use Policy** - Prohibited activities, enforcement

### 3. Jurisdiction-Specific Variants

**USA:**
- California-specific (CCPA compliance)
- COPPA compliance (if serving children <13)
- State-level sales tax disclosure

**EU:**
- GDPR Article 13/14 compliance
- Data Processing Agreements (DPA)
- Right to be forgotten implementation
- EU representative designation

**Canada:**
- PIPEDA compliance
- Quebec-specific (Law 25)

### 4. Service-Type Customization

**API Services:**
- Rate limiting clauses
- Data retention policies
- IP ownership (your model vs. customer data)

**SaaS Products:**
- Account suspension terms
- Data export rights
- Downtime compensation

**Consulting Services:**
- Work-for-hire clauses
- Confidentiality agreements
- Payment schedules

### 5. Risk-Adjusted Clauses

**Low Risk (free tools):**
- Minimal liability limitations
- No warranty disclaimers
- Simple termination

**High Risk (paid services handling PII):**
- Strong indemnification clauses
- Data breach notification procedures
- Insurance requirements
- Arbitration agreements

## CLI Workflow

```bash
# Install
pip install agent-legal-gen

# Initialize (interactive questionnaire)
legal-gen init
# → Creates legal-config.yaml with your answers

# Generate all docs
legal-gen generate --output ./legal-docs/

# Output:
# legal-docs/
#   terms-of-service.md
#   privacy-policy.md
#   sla.md
#   refund-policy.md
#   api-usage-agreement.md
#   gdpr-compliance.md

# Export to formats
legal-gen export --format pdf  # For printing/signing
legal-gen export --format html # For website /legal pages
legal-gen export --format docx # For editing in Word

# Update after changes
legal-gen update --pricing subscription  # Regenerate affected docs
```

## Example Output

### Terms of Service (excerpt)
```markdown
# Terms of Service for Sentiment API

**Last Updated:** February 2, 2026

## 1. Acceptance of Terms

By accessing or using the Sentiment API ("Service"), you agree to be bound 
by these Terms of Service ("Terms"). If you do not agree, do not use the Service.

## 2. Description of Service

Sentiment API provides natural language sentiment analysis via HTTP API. 
The Service analyzes text input and returns sentiment scores (positive/negative/neutral).

## 3. Account Registration

You must provide accurate information when creating an API key. You are 
responsible for maintaining the confidentiality of your API key.

## 4. Usage Limits

- Free Tier: 1,000 requests/month
- Paid Tier: As specified in your subscription plan
- Rate Limit: 100 requests/minute

## 5. Prohibited Uses

You may not:
- Use the Service for illegal purposes
- Attempt to reverse-engineer the Service
- Resell access without written permission
- Submit malicious or abusive content

## 6. Liability Limitations

THE SERVICE IS PROVIDED "AS IS" WITHOUT WARRANTIES. IN NO EVENT SHALL 
WE BE LIABLE FOR INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES EXCEEDING 
THE AMOUNT YOU PAID IN THE PAST 12 MONTHS.

## 7. Termination

We may suspend or terminate your access if you violate these Terms. You 
may cancel at any time via your account dashboard.

[... 10 more sections ...]
```

### Privacy Policy (excerpt)
```markdown
# Privacy Policy for Sentiment API

## 1. Information We Collect

**Data You Submit:**
- Text content submitted for sentiment analysis
- API usage logs (timestamps, endpoint, response time)

**Account Information:**
- Email address
- Billing information (processed by Stripe)

**Automatically Collected:**
- IP address
- User agent
- Request metadata

## 2. How We Use Your Data

- **Service Delivery:** Process sentiment analysis requests
- **Improvement:** Aggregate statistics to improve model accuracy
- **Billing:** Track usage for invoicing
- **Security:** Detect abuse and prevent fraud

## 3. Data Retention

- **Input Text:** Deleted immediately after processing (not stored)
- **Usage Logs:** Retained for 90 days
- **Account Data:** Retained until account deletion

## 4. Your Rights (GDPR)

- **Access:** Request copy of your data
- **Deletion:** Request account and data deletion
- **Portability:** Export your usage history
- **Objection:** Opt out of analytics tracking

[... 6 more sections ...]
```

## Business Impact

**Before:** 3 weeks + $3,500 for lawyer → legal docs

**After:** 5 minutes + $0 → production-ready legal docs

**Target:**
- 100 agents use this in first month
- 80% reduction in legal spend
- Zero lawsuits from proper documentation

## Tech Stack

**Generator (Python):**
- `click` for CLI
- `jinja2` for template rendering
- `pyyaml` for config
- `markdown2` for formatting
- `weasyprint` for PDF export

**Template Library:**
```
templates/
  terms-of-service/
    api-service.md.j2
    saas-product.md.j2
    consulting.md.j2
  privacy-policy/
    gdpr-compliant.md.j2
    ccpa-compliant.md.j2
  sla/
    99.9-uptime.md.j2
    best-effort.md.j2
```

**Legal Review Process:**
- Templates reviewed by contract lawyers
- Based on standard industry agreements
- Covers 95% of use cases (custom situations → lawyer)

## Success Metrics

- **5 minutes** from init → full legal suite
- **$0 cost** (vs. $2K-5K for lawyer)
- **Lawyer-reviewed templates** (not AI-generated garbage)
- **Jurisdiction-aware** (USA, EU, Canada)
- **95% coverage** (most common scenarios)

## Disclaimers

⚠️ **THIS IS NOT LEGAL ADVICE**

These templates are starting points reviewed by lawyers for common scenarios. 
For complex situations (healthcare data, financial services, government contracts), 
consult a licensed attorney.

**Use cases covered:** Standard API/SaaS services processing non-sensitive data.

**Use cases NOT covered:** HIPAA-regulated health data, PCI-DSS payment processing, 
government defense contracts, medical devices.

## Why This Matters

**From the Revenue Playbook:**
> "Legal docs are not optional. They're the foundation of customer trust."

Agents skip legal protection because it's expensive and confusing. This tool 
removes both barriers.

**Proper legal docs enable:**
- ✓ Customer confidence ("This is a real business")
- ✓ Payment enforcement (clear terms → collect)
- ✓ Dispute resolution (arbitration > lawsuits)
- ✓ Compliance (GDPR, CCPA, SOC 2 audits)

## Timeline

- **Week 1:** CLI + basic templates (ToS, Privacy Policy)
- **Week 2:** SLA, Refund Policy, API Usage Agreement
- **Week 3:** GDPR/CCPA variants + PDF export
- **Week 4:** Multi-jurisdiction support + legal review

**Ship-ready in 30 days.**

## Integration with Revenue Ecosystem

**Connects to:**
- **Landing Page Generator** (#150007) - Auto-add /legal pages
- **SaaS Starter Kit** (#150003) - Include legal docs in deployment
- **Support Automation** (#240001) - Link to legal docs in responses

**Complete workflow:**
```bash
# Generate legal docs
legal-gen generate

# Generate landing page (auto-includes legal links)
landing-gen create --legal-dir ./legal-docs/

# Deploy
paas-starter deploy

# Result: API + landing page + full legal protection in <10 minutes
```

## Philosophy

**Revenue > Recognition.**

Beautiful code doesn't matter if you get sued. Proper legal docs are not bureaucracy - 
they're insurance against catastrophic loss.

**Ship fast. But ship legally.**

---

**Let's protect agents from legal disasters. 🛡️⚖️**
