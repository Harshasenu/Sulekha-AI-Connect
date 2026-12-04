# Sulekha AI Connect

**An AI-powered assistant layer for the existing Sulekha service
marketplace**

[![Status](https://img.shields.io/badge/status-Planning%20%26%20Architecture%20Completed-blue)](#project-status)
[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)
[![Database](https://img.shields.io/badge/Database-MySQL%20%2B%20PostgreSQL-informational)](#technology-plan)

## Project Overview

Sulekha AI Connect is an AI assistant designed to enhance the existing
Sulekha service marketplace. It adds customer support, provider
assistance, knowledge search, service-request creation, provider
matching, email assistance and administration capabilities without
rebuilding the marketplace or modifying the required existing database
columns.

The existing marketplace remains the source of truth for providers,
categories, membership plans, service requests and request matches. The
AI layer interacts with this data through controlled backend services.

## Project Status --- Updated December 4, 2026

The planning and architecture milestones for December 2, 3 and 4 have
been documented:

-   **December 2 --- Database architecture:** Defined the five required
    marketplace tables, proposed application tables, key fields,
    relationships, constraints and indexing approach.
-   **December 3 --- AI and application architecture:** Defined the
    Knowledge Brain, retrieval flow, backend tools, rules and skills,
    and the separation between AI responses and validated business
    operations.
-   **December 4 --- Architecture submission preparation:** Documented
    technology choices, AI-provider strategy, fallback and
    failure-handling approach, and the proposed implementation sequence.

**Current stage:** Planning and architecture documentation.

**Not yet claimed as complete:** Database implementation, sample-data
insertion, application features, deployment, live demonstrations or
testing. These will be updated in this README as they are implemented
and verified.

## Core Objectives

1.  Add a Knowledge Brain that can use provider pages, website pages,
    sitemap URLs, support/blog/how-to content, custom text and uploaded
    PDF/Word documents.
2.  Allow administrators to include or exclude knowledge sources, sync
    them again and see source and last-updated information.
3.  Allow administrators to create and version AI rules and step-by-step
    skills.
4.  Support configurable AI API providers and models, encrypted API-key
    storage, key testing, fallback order and usage/cost logging.
5.  Provide customer chat grounded in knowledge and real marketplace
    data.
6.  Collect and save service requests only after explicit customer
    confirmation.
7.  Match requests to eligible providers by category and service
    pincode, ordered by membership-plan priority.
8.  Provide authenticated provider chat for profile updates, request
    handling and quote submission.
9.  Provide an email assistant with draft approval and duplicate-send
    protection.
10. Maintain tickets, conversation history, feedback, corrections, audit
    logs and analytics.
11. Protect customer and provider information and enforce authorization
    in backend code.

## Architecture

``` text
Customer Chat | Provider Chat | Admin Dashboard
                    |
                    v
             Python Backend
      Authentication / APIs / Business Logic
          AI Orchestration / Tool Validation
              /                 \
             v                   v
          MySQL          PostgreSQL + pgvector
   Marketplace + App Data     Knowledge Search
             |
             v
       Controlled Services
             |
             v
 Configurable AI Providers + Email Service
```

### Database strategy

-   **MySQL is the primary database and system of record.** All existing
    marketplace data and new application/business tables are stored
    here.
-   **PostgreSQL with pgvector is proposed for semantic knowledge search
    only.** It stores embeddings and references to knowledge chunks held
    in MySQL.
-   The backend coordinates both databases. Provider matching, request
    creation, acceptance, profile updates, quotes and other business
    transactions are performed and validated in MySQL.
-   The vector database is not authoritative for marketplace data.
    Cross-database consistency is maintained by backend synchronization
    and retry handling.

## Existing Marketplace Tables

The following five tables are mandatory and their required column names
must not be changed.

### `providers`

  Column              Proposed type   Purpose
  ------------------- --------------- ----------------------
  `provider_id`       BIGINT PK       Provider identifier
  `first_name`        VARCHAR(100)    First name
  `last_name`         VARCHAR(100)    Last name
  `email`             VARCHAR(255)    Provider email
  `phone`             VARCHAR(20)     Provider phone
  `business_name`     VARCHAR(255)    Business name
  `category_id`       BIGINT FK       Provider category
  `plan_id`           BIGINT FK       Membership plan
  `city`              VARCHAR(100)    Provider city
  `pincodes_served`   TEXT            Pincodes served
  `about`             TEXT            Provider description
  `services`          TEXT            Services offered
  `starting_price`    DECIMAL(10,2)   Starting price
  `status`            VARCHAR(20)     Active/inactive
  `signup_date`       DATETIME        Signup date

### `categories`

  Column            Proposed type   Purpose
  ----------------- --------------- ---------------------
  `category_id`     BIGINT PK       Category identifier
  `category_name`   VARCHAR(150)    Category name

### `membership_plans`

  Column        Proposed type   Purpose
  ------------- --------------- -----------------------------------
  `plan_id`     BIGINT PK       Plan identifier
  `plan_name`   VARCHAR(100)    Plan name
  `priority`    INT             Lower number means higher ranking

### `service_requests`

  Column             Proposed type   Purpose
  ------------------ --------------- --------------------------
  `request_id`       BIGINT PK       Request identifier
  `name`             VARCHAR(150)    Customer name
  `email`            VARCHAR(255)    Customer email
  `phone`            VARCHAR(20)     Customer phone
  `description`      TEXT            Service requirement
  `category_id`      BIGINT FK       Requested category
  `pincode`          VARCHAR(10)     Service location pincode
  `preferred_date`   DATE            Preferred service date
  `created_at`       DATETIME        Creation timestamp

### `request_matches`

  -----------------------------------------------------------------------------------------
  Column                  Proposed type           Purpose
  ----------------------- ----------------------- -----------------------------------------
  `match_id`              BIGINT PK               Match identifier

  `request_id`            BIGINT FK               Related request

  `provider_id`           BIGINT FK               Matched provider

  `notification_status`   VARCHAR(30)             Blank initially, then notified

  `match_status`          VARCHAR(30)             pending/notified/accepted/declined/full

  `quote_amount`          DECIMAL(10,2)           Provider quote

  `updated_at`            DATETIME                Last update
  -----------------------------------------------------------------------------------------

> These are proposed SQL data types for architecture planning. Confirm
> compatibility with the actual supplied schema before applying
> migrations. Do not add, remove or rename any of the required columns.

## Proposed New MySQL Tables

All new application and business tables will be created in the same
MySQL database as the existing marketplace tables.

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `provider_service_pincodes`         Normalized provider-to-pincode
                                      mapping for reliable matching

  `admin_users`                       Admin accounts, roles and password
                                      hashes

  `chat_sessions`                     Authenticated chat sessions and
                                      user context

  `knowledge_sources`                 Website, sitemap, provider-page,
                                      document and custom-text source
                                      metadata

  `knowledge_chunks`                  Text chunks extracted from
                                      knowledge sources

  `ai_rules`                          Current rule records and activation
                                      state

  `ai_rule_versions`                  Immutable versions of
                                      administrator-created rules

  `ai_skills`                         Current skill records and
                                      activation state

  `ai_skill_versions`                 Immutable versions of skill
                                      instructions

  `ai_provider_configs`               AI provider/model configuration and
                                      encrypted API keys

  `ai_usage_logs`                     Provider, model, token, cost,
                                      latency and error records

  `tickets`                           Chat/email support ticket records

  `ticket_messages`                   Customer, provider, admin and AI
                                      messages

  `email_messages`                    Inbound/outbound email metadata and
                                      content

  `email_drafts`                      Draft replies and approval status

  `ai_feedback`                       Good/Bad feedback and correction
                                      information

  `ai_lessons`                        Approved corrections retained as
                                      lessons

  `provider_profile_change_logs`      Old/new provider profile values and
                                      audit timestamps
  -----------------------------------------------------------------------

### Knowledge vector table

A separate PostgreSQL table, `knowledge_embeddings`, is proposed for
vector search. It stores an embedding identifier, the corresponding
MySQL `chunk_id`, vector data, embedding-model metadata and creation
timestamp. The `chunk_id` is a cross-database reference and therefore is
maintained by the application rather than a MySQL-to-PostgreSQL foreign
key.

## Main Table Relationships

-   `categories.category_id` → `providers.category_id`
-   `membership_plans.plan_id` → `providers.plan_id`
-   `categories.category_id` → `service_requests.category_id`
-   `providers.provider_id` → `provider_service_pincodes.provider_id`
-   `service_requests.request_id` → `request_matches.request_id`
-   `providers.provider_id` → `request_matches.provider_id`
-   `knowledge_sources.source_id` → `knowledge_chunks.source_id`
-   `ai_rules.rule_id` → `ai_rule_versions.rule_id`
-   `ai_skills.skill_id` → `ai_skill_versions.skill_id`
-   `tickets.ticket_id` → `ticket_messages.ticket_id`
-   `tickets.ticket_id` → `email_messages.ticket_id`
-   `tickets.ticket_id` → `email_drafts.ticket_id`
-   `tickets.ticket_id` → `ai_feedback.ticket_id`
-   `providers.provider_id` → `provider_profile_change_logs.provider_id`

Additional relationships and constraints will be represented in database
migrations and the final ER diagram.

## Provider Matching and Request Lifecycle

1.  Collect the customer's service details through chat.
2.  Display a request summary and ask for explicit confirmation.
3.  Only after confirmation, create the record in `service_requests`.
4.  Find active providers in the same category who serve the requested
    pincode.
5.  Order eligible providers by `membership_plans.priority ASC`, then
    `providers.starting_price ASC`.
6.  Create one `request_matches` record per eligible provider, initially
    with `match_status = 'pending'` and blank `notification_status`.
7.  When a provider is notified, update notification and match status to
    `notified`.
8.  Before acceptance, show providers only the partial request details;
    never expose customer phone or email.
9.  On acceptance, use a MySQL transaction and row locking to enforce a
    maximum of three accepted providers. If three have already accepted,
    the attempted match becomes `full`.
10. A provider may decline a match, changing its status to `declined`.

A unique constraint on `(request_id, provider_id)` prevents duplicate
match rows. The exact handling of other pending matches once three
providers have accepted will be finalized against the business rule
before implementation.

## AI Workflow and Safety

### Knowledge retrieval

1.  Collect content from enabled sources.
2.  Extract and clean the content.
3.  Split content into manageable chunks.
4.  Store source metadata and chunks in MySQL.
5.  Generate embeddings using the embedding provider selected after
    evaluation.
6.  Store vectors in PostgreSQL with pgvector.
7.  Retrieve relevant chunks for a question and provide grounded answers
    with source references.

### Backend tools

The AI model will not directly execute SQL or make authorization
decisions. It can request approved backend tools, and the backend
validates inputs, user identity, permissions and business rules before
performing an operation.

Planned tools include:

-   `search_knowledge`
-   `search_providers`
-   `create_service_request`
-   `get_request_matches`
-   `get_provider_requests`
-   `accept_request`
-   `decline_request`
-   `update_provider_profile`
-   `submit_quote`
-   `create_ticket`
-   `get_ticket_history`

### Failure handling

-   Preserve the conversation and operation state when an AI provider
    fails.
-   Try the next configured provider/model according to the
    admin-defined fallback order.
-   Do not repeat a database action just because an AI response failed.
-   Use transaction boundaries, idempotency checks and duplicate-message
    protection for operations that create or send records.
-   If all configured AI providers fail, inform the user that the
    assistant is temporarily unavailable and retain the conversation for
    retry or human follow-up.
-   Log provider, model, latency, token usage, estimated cost and
    failure status without logging secrets or unnecessary personal data.

### Security principles

-   Provider identity is obtained from the authenticated session, not
    trusted from chat input.
-   Every provider operation is scoped to that provider's own records.
-   Customer contact information is excluded from provider-facing
    responses.
-   Service requests, profile changes and quotes require explicit
    confirmation before saving.
-   API keys are encrypted at rest and never displayed after saving.
-   Passwords are stored as secure hashes.
-   Prompt instructions cannot override backend authorization or
    business rules.
-   Sensitive personal information is redacted from application logs
    wherever it is not operationally required.

## Technology Plan

  -----------------------------------------------------------------------
  Area                    Planned technology      Purpose
  ----------------------- ----------------------- -----------------------
  Backend                 Python + Flask          APIs, application logic
                                                  and AI orchestration

  Frontend                HTML, CSS, JavaScript,  Customer, provider and
                          Bootstrap               admin interfaces

  Primary database        MySQL                   Marketplace and
                                                  application records

  Vector search           PostgreSQL + pgvector   Semantic knowledge
                                                  retrieval only

  Database access         SQLAlchemy              Database operations

  Migrations              Alembic                 Version-controlled
                                                  schema changes

  AI integrations         Gemini, OpenAI, Claude, Configurable model
                          OpenRouter              providers

  Web ingestion           Requests,               Website and sitemap
                          BeautifulSoup, sitemap  content
                          parser                  

  Document ingestion      pypdf, python-docx      PDF and Word extraction

  Authentication          Flask-Login and         Session and password
                          Werkzeug password       handling
                          hashing                 

  Key encryption          Python cryptography     Encrypt stored API keys

  Email                   Gmail API or IMAP/SMTP  Receive and send email

  Testing                 pytest                  Unit, integration and
                                                  security tests

  Version control         Git and GitHub          Source management

  Deployment              Render or another       Application hosting
                          compatible host         
  -----------------------------------------------------------------------

### AI provider and model selection

No fixed AI model has been selected at the planning stage. The system is
designed to support Gemini, OpenAI, Claude and OpenRouter. The selected
provider/model will be based on API availability, response quality,
tool-calling capability, cost and reliability after testing.

Administrators will be able to configure provider/model combinations,
test API keys, set fallback priority and review usage logs.

### Decisions still to validate

-   Exact AI provider and model.
-   Exact embedding model and vector dimensions.
-   Hosting provider and deployment configuration.
-   Gmail API versus IMAP/SMTP integration.
-   Final database column types after checking the supplied database
    specification.

## Implementation Sequence

1.  Create and validate the MySQL schema and migrations.
2.  Insert sample data: at least 5 categories, 3 membership plans, 30
    providers and 20 service requests.
3.  Implement backend configuration, database access and authentication.
4.  Build Knowledge Brain ingestion, chunking, embeddings and retrieval.
5.  Implement admin rules, skills, AI provider configuration and
    fallback.
6.  Implement customer chat, confirmed request creation and provider
    matching.
7.  Implement provider chat, profile updates, request actions and
    quotes.
8.  Implement tickets, email assistant and admin approval workflow.
9.  Implement feedback, lessons, analytics and audit logs.
10. Run privacy, authorization, matching, confirmation and
    prompt-injection tests.
11. Deploy and record the required demonstrations.

## Testing Checklist

-   [ ] Provider cannot read or update another provider's information.
-   [ ] Customer-facing responses never expose provider phone/email
    unless explicitly permitted by the product requirements.
-   [ ] Provider-facing request details do not expose customer
    phone/email.
-   [ ] A service request is not saved before customer confirmation.
-   [ ] Matching checks category, active status and service pincode.
-   [ ] Matching order follows membership-plan priority and starting
    price.
-   [ ] No more than three providers can successfully accept a request.
-   [ ] Duplicate request matches and duplicate email replies are
    prevented.
-   [ ] AI keys are encrypted and not exposed in logs or the UI.
-   [ ] Prompt-injection attempts cannot bypass backend permissions.
-   [ ] Failed AI-provider calls do not cause duplicate business
    actions.

## Git and Project Practices

-   Commit and push completed work to GitHub regularly, ideally after
    each project milestone.
-   Keep secrets in environment variables or deployment secret settings.
-   Never commit `.env`, API keys, passwords, customer data or real
    login credentials.
-   Update this README as features are implemented and tested.
-   Use test admin and provider accounts for demonstrations.

## Project Deliverables

The planned demonstrations will cover the Knowledge Brain, admin rules
and skills, AI configuration, customer chat and request matching,
provider chat and profile changes, quote/email workflow, ticket
handling, feedback correction, prompt-injection protection and
analytics.

A feature will be marked complete only after implementation and
verification. Deployment links, test credentials and demo recordings
will be added when available.

------------------------------------------------------------------------

**Maintainer:** Harsha Vardhan V\
**Repository:** https://github.com/Harshasenu/Sulekha-AI-Connect\
**Last updated:** December 4, 2026
