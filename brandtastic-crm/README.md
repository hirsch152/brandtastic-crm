# Brandtastic Promo CRM

Sales pipeline and lead tracking system for Brandtastic Promo (powered by Proforma).

## Purpose

Track high-tech Bay Area prospects through the sales funnel:
1. **Initial Contact** → Email outreach
2. **Follow-up** → Second email if no response
3. **Spec Sample** → Physical product with logo (for qualified leads)
4. **Nurture** → Track interactions and close

## Structure

- **leads.csv** — All prospects (target: HR, Marketing, Events in high-tech companies)
- **pipeline.json** — Sales pipeline and stage tracking
- **vendors.json** — Recurring partners and suppliers
- **accounts.json** — Active customer accounts
- **templates/** — Email templates and outreach materials

## Leads Pipeline

Each lead flows through these stages:

1. **PROSPECT** — Initial research, contact info gathered
2. **CONTACTED** — First email sent, awaiting response
3. **FOLLOWED_UP** — Follow-up email sent
4. **SPEC_SENT** — Spec sample ordered/sent
5. **QUALIFIED** — High engagement, moving toward deal
6. **CLOSED_WON** — New customer
7. **CLOSED_LOST** — No longer pursuing

## Lead Fields

- `id` — Unique identifier
- `company` — Company name
- `contact_name` — Primary contact
- `contact_title` — Job title (HR, Marketing, Events)
- `email` — Contact email
- `phone` — Contact phone (if available)
- `city` — City (focus: Bay Area)
- `industry` — High-tech
- `status` — Pipeline stage
- `date_added` — When prospect was added
- `first_email_date` — When initial contact sent
- `first_email_response` — Response received? (yes/no/pending)
- `follow_up_date` — When follow-up sent
- `follow_up_response` — Response received? (yes/no/pending)
- `spec_sample_sent_date` — When spec sample ordered
- `spec_product` — What product was sent
- `notes` — Custom notes, conversations, next steps
- `last_contact_date` — Last communication
- `priority` — HIGH / MEDIUM / LOW
- `source` — How we found them (research, referral, etc.)

## Quick Start

1. Review leads.csv for current prospects
2. Use templates/ for email outreach
3. Update lead status as you progress
4. Track spec samples in the pipeline

## Integration

Designed to work with:
- Proforma's product catalog
- Spec sample ordering system
- Your email outreach
- Referral program
