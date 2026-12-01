# Sulekha AI Connect
### An Intelligent AI-Powered Service Marketplace Assistant

**Project Status:** Planning & Architecture Phase  
**Project Type:** Generative AI / AI Agent Application  
**Domain:** Service Marketplace, Customer Support & Automation

---

## 1. Project Overview

Sulekha AI Connect is an AI-powered assistant designed to enhance the existing Sulekha service marketplace.

The existing Sulekha platform connects customers with service providers such as plumbers, electricians, tutors, packers and movers. It already manages provider registrations, membership plans, service categories, customer requests and provider matching through a MySQL database.

The objective of this project is to build an intelligent AI layer on top of the existing platform without rebuilding or modifying its core database structure.

The AI assistant will help customers discover service providers, create service requests through conversations, assist logged-in providers with their activities, automate customer email responses and provide administrators with centralized control over the AI system.

## 2. Project Objectives

- Build an AI-powered customer support assistant.
- Provide intelligent service provider discovery based on category and location.
- Enable customers to create service requests through natural language conversations.
- Help service providers manage their profiles, requests and quotations.
- Develop a Knowledge Brain using website content, documents and custom information.
- Implement configurable AI rules and skills.
- Support multiple AI providers through configurable API integrations.
- Automate customer email responses with admin approval controls.
- Maintain conversation history through a ticket management system.
- Provide an administration dashboard for monitoring and managing AI activities.
- Implement data privacy, access control and security mechanisms.

## 3. Proposed Technology Stack

The following technologies are being considered during the planning phase. Final technology and implementation decisions will be documented after architecture review.

| Component | Proposed Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask / FastAPI (under evaluation) |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Main Database | MySQL |
| AI Integration | Gemini, OpenAI, Claude, OpenRouter |
| Knowledge Retrieval | RAG Architecture |
| Embedding Storage | MySQL Vector / PostgreSQL with pgvector (under evaluation) |
| Document Processing | PDF and Word document extraction |
| Email Integration | Gmail API / IMAP and SMTP |
| Version Control | Git and GitHub |
| Deployment | Render / Vercel (under evaluation) |

**Note:** No specific AI model, embedding model or final database architecture has been selected yet. These decisions will be made during the architecture and planning stage based on compatibility, cost, performance and project requirements.

## 4. System Architecture – Planning

The proposed application will consist of the following major components:

1. **Frontend Layer:** Interfaces for customers, service providers and administrators.
2. **Backend Layer:** Handles application logic, authentication, database operations and API communication.
3. **AI Integration Layer:** Connects with supported AI providers and manages model selection and fallback.
4. **Knowledge Brain:** Collects, processes and retrieves information from website pages and uploaded documents.
5. **Database Layer:** Stores existing Sulekha business data and newly introduced AI application data.
6. **Automation Layer:** Executes approved actions such as creating service requests, updating provider profiles and sending quotations.
7. **Email Integration:** Processes customer emails and manages AI-generated responses.
8. **Administration Layer:** Controls AI configurations, knowledge, rules, skills, tickets and analytics.

The detailed architecture and component interactions will be finalized after completing the database design and technical planning.

## 5. Database Design – Planning

The application will use the existing five Sulekha tables without modifying their columns.

### 5.1 Existing Sulekha Tables

| Table | Purpose |
|---|---|
| providers | Stores service provider and business information |
| categories | Stores available service categories |
| membership_plans | Stores membership plans and provider priority |
| service_requests | Stores customer service requests |
| request_matches | Stores provider matching and request status information |

### 5.2 Proposed New Application Tables

The following tables are proposed for implementing the AI functionalities. Their complete column definitions, data types, primary keys, foreign keys and relationships will be documented in the architecture submission.

| Table | Purpose |
|---|---|
| admin_users | Administrator authentication and access |
| knowledge_sources | Website pages, sitemaps and uploaded documents |
| knowledge_chunks | Processed knowledge content for AI retrieval |
| ai_rules | Administrator-defined AI behavior rules |
| ai_skills | Reusable instructions for common tasks |
| ai_keys | Encrypted AI provider credentials and configurations |
| ai_usage_logs | AI usage, token consumption, cost and response time |
| tickets | Customer and provider support conversations |
| ticket_messages | Individual messages associated with tickets |
| email_logs | Incoming and outgoing email records |
| email_drafts | AI-generated email responses awaiting approval |
| ai_lessons | Corrected answers and administrator feedback |
| profile_change_logs | Provider profile update history |
| chat_sessions | Chat session and user association |

### 5.3 Database Relationships

The proposed relationships include:

- One category can have multiple service providers.
- One membership plan can be assigned to multiple providers.
- One service request can have multiple provider matches.
- One provider can receive multiple service requests.
- One ticket can contain multiple messages.
- One knowledge source can contain multiple knowledge chunks.
- One administrator can manage multiple rules, skills and knowledge sources.

The complete entity relationship diagram (ERD) will be prepared during the database architecture phase.

## 6. Major Application Modules

### A. Knowledge Brain

The Knowledge Brain will provide information to the AI assistant using:

- Service provider pages.
- Website pages and sitemaps.
- Customer support documentation.
- Blog articles.
- How-to guides.
- Uploaded PDF and Word documents.
- Administrator-provided custom text.

Planned functionalities:

- Add and remove knowledge sources.
- Include or exclude individual pages and sitemaps.
- Extract and process website content.
- Generate embeddings for semantic retrieval.
- Synchronize updated website information.
- Display knowledge sources and last-updated timestamps.

### B. AI Rules and Skills

Administrators will be able to define how the AI assistant should behave.

**Rules:**
- Prevent disclosure of confidential information.
- Restrict access to unauthorized provider data.
- Follow customer privacy requirements.
- Control which actions the AI can perform.

**Skills:**
- Explain how providers can update their service areas.
- Guide customers through service request creation.
- Explain provider request management.
- Guide providers through quotation submission.

Rules and skills will support activation, deactivation and version history.

### C. Multiple AI Provider Integration

The application is planned to support:

- Google Gemini
- OpenAI
- Anthropic Claude
- OpenRouter

Planned capabilities:

- Administrator-managed API credentials.
- Encrypted API key storage.
- Configurable provider and model selection.
- API key testing.
- Configurable fallback sequence.
- AI request and usage logging.
- Token and cost monitoring.

Specific model selections will remain open until the architecture and testing phases.

### D. Customer Chat Assistant

The customer assistant will:

- Answer questions using website and provider information.
- Provide relevant source references.
- Identify customer service requirements.
- Ask for a pincode when required.
- Recommend real providers based on category, pincode and membership priority.
- Display available starting prices.
- Collect service request information through conversation.
- Show a request summary before submission.
- Save requests only after customer confirmation.
- Execute the provider matching process.
- Generate a request identification number.

### E. Provider Chat Assistant

The provider assistant will be available to authenticated providers.

Planned capabilities:

- Access only the logged-in provider's information.
- Answer questions about provider requests.
- Display pending, accepted and full requests.
- Explain common provider activities.
- Update business descriptions and services.
- Update starting prices and service pincodes.
- Preview profile changes before confirmation.
- Maintain old and new profile values.
- Submit quotations for accepted requests after confirmation.
- Notify customers about submitted quotations through email.

### F. Email Assistant

The email assistant will connect to a designated email inbox.

Planned functionalities:

- Retrieve incoming customer emails.
- Generate responses using the Knowledge Brain.
- Automatically send eligible safe responses.
- Keep uncertain or sensitive responses for administrator approval.
- Maintain original email threads and subjects.
- Prevent duplicate responses.
- Store incoming and outgoing email records.

### G. Ticket Management

A centralized ticket management system will track conversations across chat and email.

Each ticket will include:

- Unique ticket ID.
- Communication channel.
- User type.
- Associated provider or service request, when applicable.
- Conversation messages.
- Ticket status.

Planned statuses:

- Open
- Answered
- Needs Human
- Closed

### H. Administration Console

The administrator dashboard will provide centralized management.

Planned features:

- Knowledge source management.
- AI rules and skills management.
- AI provider and API key configuration.
- Ticket monitoring.
- AI response review.
- Draft approval, editing and rejection.
- Good/Bad answer feedback.
- Correct-answer lesson management.
- Previous and corrected answer comparison.
- AI usage and cost analytics.
- Customer request and quotation statistics.

### I. Security and Privacy

Security will be an important part of the application.

Planned measures:

- Role-based authentication and authorization.
- Provider-specific data access restrictions.
- Customer privacy protection.
- API key encryption.
- Environment-based secret management.
- Sensitive information masking in application logs.
- Confirmation before important database modifications.
- Prompt-injection protection.
- Automated security and functionality tests.

## 7. Provider Matching Logic

The application will implement the existing Sulekha provider matching rules.

When a customer submits a new service request:

1. Identify the requested service category.
2. Identify the customer's pincode.
3. Retrieve active providers matching both conditions.
4. Sort providers by membership plan priority.
5. Create a matching record for each eligible provider.
6. Initially assign the match status as pending.
7. Update notification status when provider notifications are sent.
8. Allow providers to accept or decline requests.
9. Enforce the maximum of three accepted providers per request.

The matching logic will be implemented using Python and MySQL.

## 8. Proposed AI Workflow

The planned AI interaction follows this general workflow:

1. A customer or provider submits a natural language message.
2. The backend identifies the user and their permissions.
3. The AI processes the message and identifies the intent.
4. The Knowledge Brain retrieves relevant information when required.
5. The AI determines whether an approved backend tool is required.
6. The backend validates the requested operation.
7. Important database changes are previewed to the user.
8. The application executes the action only after the required confirmation.
9. The response and conversation history are saved.
10. Relevant ticket and usage information is updated.

## 9. Development and Delivery Plan

Development will be divided into two stages.

### Stage 1 – Core AI Application

Planned scope:

- Part 0: Existing Sulekha database and sample website.
- Part A: Knowledge Brain.
- Part B: AI rules and skills.
- Part C: Multiple AI provider integration.
- Part D: Customer chat and service request creation.
- Part G: Ticket management.

### Stage 2 – Advanced Features and Final Integration

Planned scope:

- Part E: Provider chat.
- Part F: Email assistant.
- Part H: Administration console and analytics.
- Part I: Security and safety.
- Complete integration, testing and deployment.

The exact delivery dates will be documented separately in the self-commitment plan after reviewing the architecture and development effort.

## 10. Testing Strategy

The application will include tests for:

- Provider matching based on category and pincode.
- Membership priority sorting.
- Maximum accepted provider limit.
- Provider data isolation.
- Customer privacy protection.
- Service request confirmation.
- Profile update confirmation.
- Quotation confirmation.
- AI fallback handling.
- Ticket creation and message storage.
- Prompt-injection resistance.
- Email duplicate prevention.

## 11. Version Control and Development Practices

GitHub will be used to maintain the project source code and development history.

Development practices:

- Push completed work to GitHub daily.
- Use separate modules for different functionalities.
- Maintain environment variables outside source control.
- Never commit API keys, passwords or confidential information.
- Document database and architecture decisions.
- Test each module before integration.
- Maintain an updated README as the project progresses.

## 12. Current Project Status

| Component | Status |
|---|---|
| Project requirements analysis | In Progress |
| Technology selection | Planning |
| Database architecture | Planning |
| Entity relationship design | Pending |
| AI provider selection | Planning |
| Embedding storage selection | Planning |
| Backend architecture | Planning |
| Implementation | Not Started |
| Testing | Not Started |
| Deployment | Not Started |

## 13. Future Development

The application will initially focus on implementing the mandatory project requirements.

Additional improvements and advanced AI capabilities may be considered after completing the core functionality and receiving project review feedback.

---

**Project Name:** Sulekha AI Connect  
**Repository:** `sulekha-ai-connect`  
**Project Phase:** Planning and Architecture

*This README represents the initial project plan. Technical choices, detailed database schemas and implementation decisions will be updated as the architecture is reviewed and development progresses.*
