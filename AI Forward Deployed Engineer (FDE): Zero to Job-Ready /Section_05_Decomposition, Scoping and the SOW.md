
# AI Forward-Deployed Engineer (FDE) – Complete Study Material
## Videos 18–24 | Detailed Notes, Exam Preparation & Practice Questions

---

# VIDEO 18: PROBLEM DECOMPOSITION – THE 5-STEP FRAMEWORK

## 1. Introduction to Problem Decomposition

**Problem Decomposition** is the process of breaking down a large, vague, and complex business problem into smaller, clearly defined, actionable tasks that can be designed, developed, tested, and delivered.

When working with enterprise clients, stakeholders rarely provide a complete technical specification.

Instead, they usually describe a broad business requirement without explaining exactly how it should be implemented.

For example:

"We want AI to improve our customer support."

This statement does not explain:
- Who will use the AI solution?
- What specific problems should it solve?
- What data will it require?
- How should the system work?
- What happens when something fails?

The FDE's responsibility is to convert this ambiguity into a structured engineering plan.

### Why is Problem Decomposition Important?

1. Prevents building the wrong solution.
2. Establishes clear project boundaries.
3. Helps identify required data and integrations.
4. Provides a clear architectural direction.
5. Identifies potential risks before development begins.
6. Makes complex projects easier to estimate and deliver.

**Golden Rule:** Never start coding a complex enterprise solution before breaking down and understanding the problem.

## 2. The Five-Step Problem Decomposition Framework

The five-step framework provides a repeatable approach for converting an undefined business requirement into an actionable technical solution.

The five steps are:

1. Clarify.
2. Scope.
3. Model the Data.
4. Design.
5. Risks.

### Step 1: Clarify

Before designing the solution, understand two things:

- Who is the user?
- What is their actual goal?

The objective is to understand exactly who will use the system and what business outcome they expect.

**QuickCart Example:**

QuickCart has 120 customer support agents.

Their primary objective is to deliver faster and more accurate answers to customers.

The FDE must first establish:
- Who will interact with the AI solution?
- What problems are they trying to solve?
- What outcome should the solution deliver?

Without clarification, the engineering team may build features that do not address the actual business problem.

### Step 2: Scope

**Scoping** means defining exactly what is included and excluded from the first version of the solution.

The objective is to prevent scope creep and keep development manageable.

**QuickCart Example:**

For Version 1, the AI solution will handle only two types of customer queries:

1. Where is my order?
2. Basic return-related questions.

The following functionality will not be included:

- Refund processing.
- Payment changes.
- Other complex customer support queries.

This creates a clear boundary between what the team will deliver now and what can be implemented in future releases.

**Why is this important?**

Without clear boundaries, customers may continuously request additional functionality, increasing development time and complexity.

### Step 3: Model the Data

After defining the scope, identify the data required by the application.

Ask three important questions:

1. What exact data needs to be stored or retrieved?
2. Where does the data come from?
3. How are the different data entities connected?

**QuickCart Example:**

The AI needs to process a customer support ticket and retrieve the relevant information.

The complete data flow is:

1. Receive the incoming customer ticket.
2. Extract the Order ID from the ticket.
3. Use the Order ID to retrieve the complete order record from the database.
4. Fetch the latest courier tracking status.
5. Retrieve the applicable return policy.
6. Provide the collected information to the AI model.

The AI uses this information to generate an accurate, context-aware response.

### QuickCart Data Relationship

| Data Entity | Information Required | Source |
|---|---|---|
| Customer Ticket | Customer query and Order ID | Support System |
| Order Record | Order details and customer information | Order Database |
| Courier Status | Current delivery status | Courier API |
| Return Policy | Applicable return conditions | Policy Documents |

**Important:** Properly identifying data sources and relationships early prevents architectural problems during implementation.

### Step 4: Design

Once the data flow is understood, define the technical architecture.

The objective is to establish how the different system components communicate with each other.

Typical components include:

- Frontend applications.
- Backend services.
- APIs.
- Databases.
- AI models.
- Message queues.
- External integrations.

**QuickCart Example:**

The proposed solution follows this process:

1. A customer support ticket enters the system.
2. The AI application reads the incoming ticket.
3. The backend extracts the Order ID.
4. The application calls the order database.
5. The application calls the courier API.
6. The relevant return policy is retrieved when required.
7. The AI model generates a response.
8. A draft is displayed to the human support agent.
9. The agent verifies the response and sends it to the customer.

**Important Design Decision:**

The AI does not independently send responses to customers in Version 1.

It generates drafts that human agents review before sending.

This is a human-in-the-loop approach.

### Step 5: Risks

The final step is identifying potential failure scenarios before the system goes live.

Even a well-designed architecture can fail because of:

- External API outages.
- Database connectivity problems.
- Incorrect or missing data.
- Authentication failures.
- AI-generated incorrect responses.
- Network interruptions.

**QuickCart Example: Courier API Failure**

Suppose the courier API becomes unavailable.

The AI application should not crash or invent a delivery status.

Instead:

1. Detect the courier API failure.
2. Retrieve the last known courier status from the database, if available.
3. Clearly indicate that the information may be outdated.
4. Flag the ticket for human review.
5. Allow the support agent to handle the customer query manually.

This approach makes the application more reliable in real-world production environments.

## 3. Complete Five-Step Framework Summary

| Step | Key Question | QuickCart Example |
|---|---|---|
| Clarify | Who is the user and what is the goal? | 120 support agents need faster answers |
| Scope | What is included and excluded? | Order tracking and basic returns only |
| Model Data | What data is needed and where? | Ticket, order, courier and policy data |
| Design | How will the system work? | AI retrieves information and drafts replies |
| Risks | What could go wrong? | Courier API failure and fallback handling |

## 4. Key Takeaways

- Break large business problems into smaller actionable components.
- Clarify the user and business objective before development.
- Define Version 1 boundaries to prevent scope creep.
- Understand data sources and relationships before designing architecture.
- Design the complete system interaction flow.
- Identify failure scenarios and fallback mechanisms early.
- Build for real-world conditions, not just the ideal scenario.

---

# VIDEO 19: POC VS PILOT VS PRODUCTION

## 1. Introduction to POC, Pilot and Production

An AI solution typically progresses through three important implementation stages:

1. POC – Proof of Concept.
2. Pilot – Real-world testing with a limited user group.
3. Production – Full-scale deployment.

These stages are not interchangeable.

Each stage answers a different question and validates a different level of readiness.

The objective is to gradually move from technical experimentation to a reliable business solution.

## 2. Stage 1: POC – Proof of Concept

A **Proof of Concept (POC)** demonstrates whether a proposed technical idea can work.

The main objective is to validate technical feasibility.

### What does a POC prove?

It answers:

"Can this solution technically work on sample data?"

At this stage:
- Sample or historical data is used.
- Production integrations are generally not required.
- Complex real-world edge cases are not fully handled.
- Internal engineering teams evaluate the solution.
- The focus is on proving the core concept.

**QuickCart Example:**

The engineering team takes 50 historical customer support tickets and tests whether the AI model can understand and generate appropriate responses.

No live customer interactions are required.

### POC Characteristics

| Parameter | Description |
|---|---|
| Purpose | Validate technical feasibility |
| Data | Sample or historical data |
| Users | Internal FDE / Engineering Team |
| Production Integration | Usually not required |
| Typical Duration | 1–2 weeks |
| Main Question | Can it work? |

**Important:** A successful POC does not mean the solution is ready for actual customers.

## 3. Stage 2: Pilot

A **Pilot** is a limited real-world implementation that validates whether the solution works with actual business data and real users.

The objective is to evaluate practical effectiveness before a full-scale rollout.

### What does a Pilot prove?

It answers:

"Does this solution work reliably with real data and actual users?"

At this stage:
- Real business data is used.
- Selected users interact with the system.
- Live integrations are introduced.
- Performance and accuracy are measured.
- User feedback is collected.
- Operational issues are identified.

**QuickCart Example:**

QuickCart selects 10% of incoming customer support tickets for the pilot.

The AI processes these tickets in a real operating environment, and support agents evaluate the generated responses.

### Pilot Characteristics

| Parameter | Description |
|---|---|
| Purpose | Validate real-world effectiveness |
| Data | Real business data |
| Users | Small group of target users |
| Production Integration | Required where applicable |
| Typical Duration | 4–8 weeks |
| Main Question | Does it work in practice? |

## 4. Stage 3: Production

**Production** is the full-scale deployment of a solution into the organization's actual operating environment.

The objective is to ensure that the system works reliably, securely, and consistently at scale.

### What does Production prove?

It answers:

"Can this solution operate reliably and safely at full scale?"

At this stage:
- The complete intended user base gets access.
- Real business operations depend on the system.
- Monitoring is continuously performed.
- Security and reliability are essential.
- Maintenance and regular improvements continue.

**QuickCart Example:**

After a successful pilot, QuickCart deploys the AI solution to process its entire daily workload of 8,000 support tickets.

### Production Characteristics

| Parameter | Description |
|---|---|
| Purpose | Full-scale operational deployment |
| Data | Live production data |
| Users | Entire intended user base |
| Production Integration | Fully operational |
| Typical Duration | Ongoing |
| Main Question | Does it work reliably at scale? |

## 5. POC vs Pilot vs Production – Complete Comparison

| Dimension | POC | Pilot | Production |
|---|---|---|---|
| Primary Objective | Technical feasibility | Real-world validation | Full-scale operation |
| What It Proves | It can work | It works with real users | It works reliably at scale |
| Data | Sample data | Real data | Live production data |
| Users | Internal team | Limited user group | Entire user base |
| Typical Duration | 1–2 weeks | 4–8 weeks | Ongoing |
| Example | 50 historical tickets | 10% of live tickets | 8,000 tickets/day |

## 6. Understanding the Pilot Forever Problem

**Pilot Forever** is a situation where an AI project remains stuck in the pilot stage and never progresses to full production.

The solution may work technically, but the organization fails to establish the conditions necessary for a production rollout.

### Four Reasons Why Pilots Get Stuck

#### 1. No Agreed Success Metrics

If the customer and engineering team do not agree on success metrics beforehand, nobody knows when the pilot should be considered successful.

For example:

- What accuracy is acceptable?
- How much time should be saved?
- What level of customer satisfaction is expected?
- What percentage of tickets should AI resolve?

Without measurable criteria, the pilot can continue indefinitely.

#### 2. No Production Plan or Budget

The team builds a working prototype, but nobody plans:

- Production infrastructure.
- Deployment costs.
- Ongoing operational expenses.
- Monitoring requirements.
- Maintenance resources.

As a result, the pilot cannot move forward.

#### 3. Security Review Happens Too Late

If security and compliance teams are involved only at the end, they may identify issues that prevent production deployment.

Examples:
- Unauthorized data access.
- Sensitive information exposure.
- Data retention problems.
- Inadequate security controls.

#### 4. No Internal Owner After the FDE Leaves

The FDE may complete the engagement and move to another customer project.

If nobody within the customer organization owns the solution, there is no one to maintain it.

This creates operational dependency on the original engineering team.

## 7. How to Prevent Pilot Forever

An FDE should follow four practices.

### 1. Agree on Go-Live Criteria Before Starting

Define measurable success criteria before the pilot begins.

Examples:
- Minimum 95% answer accuracy.
- Customer satisfaction of at least 4.0/5.
- Successful integration with required systems.
- Acceptable response latency.

### 2. Plan Production from Day One

Do not treat the pilot as an isolated experiment.

Plan the following during project kickoff:
- Production architecture.
- Infrastructure requirements.
- Budget.
- Deployment timeline.
- Monitoring and maintenance.

### 3. Start Security Reviews Early

Involve InfoSec, IT and compliance teams from the beginning.

This helps identify restrictions before they become production blockers.

### 4. Assign an Internal Owner

Identify the customer-side team or champion responsible for maintaining the solution after the FDE engagement ends.

Provide:
- Technical documentation.
- Operational runbooks.
- Training.
- Knowledge transfer.
- Handover sessions.

## 8. Key Takeaways

- POC validates whether an idea can work.
- Pilot validates whether it works with real data and users.
- Production validates whether it operates reliably at scale.
- POC typically takes 1–2 weeks.
- Pilot typically takes 4–8 weeks.
- Production is an ongoing operational stage.
- Define go-live criteria before starting the pilot.
- Plan production architecture and budget from day one.
- Involve security teams early.
- Always assign an internal owner for handover.

---

# VIDEO 20: BUILD VS BUY VS CONFIGURE

## 1. Introduction to Build vs Buy vs Configure

**Build vs Buy vs Configure** is a decision-making framework used to determine the best way to implement a technical requirement.

An FDE must decide whether to:

1. Use an existing solution.
2. Customize an existing solution.
3. Develop a completely custom solution.

The biggest mistake engineers make is assuming that every requirement needs custom code.

However, the FDE's responsibility is to deliver business value quickly, safely, and reliably.

**Golden Rule:** Do not build something from scratch if an existing product or configurable solution already solves the problem effectively.

## 2. The Three Implementation Approaches

### Option 1: Buy – Use As-Is

Buying means using an existing product or platform feature without developing custom functionality.

You leverage capabilities that are already available.

**Advantages:**
- Fastest implementation.
- Minimal development effort.
- Lower initial engineering complexity.
- Existing product maintenance is generally handled by the vendor.

**Disadvantages:**
- Limited flexibility.
- Restricted customization.
- Dependency on vendor capabilities.
- Licensing or subscription costs may apply.

**QuickCart Example:**

QuickCart needs automatic tagging of incoming support tickets.

Instead of developing a classification engine from scratch, the company purchases an existing ticket-tagging solution.

This saves engineering time.

### Option 2: Configure – Customize an Existing Solution

Configuration means adapting an existing product or platform to meet specific business requirements.

This can include:
- Adding business-specific data.
- Configuring prompts.
- Defining business rules.
- Adjusting workflows.
- Setting permissions.
- Configuring integrations.

**Advantages:**
- Faster than custom development.
- More flexible than using a product as-is.
- Requires less maintenance than a fully custom solution in many cases.
- Supports common business-specific requirements.

**Disadvantages:**
- Customization is limited by the platform.
- Complex requirements may not be supported.
- Platform upgrades can affect configurations.

**QuickCart Example:**

QuickCart wants AI-generated responses to follow its own product knowledge and customer support policies.

The company configures an existing AI platform using:
- Product knowledge.
- Return policy documents.
- Custom prompts.
- Business-specific instructions.

This avoids building an entire AI platform from scratch.

### Option 3: Build – Develop Custom Code

Building means developing a custom solution when existing products and configurable platforms cannot satisfy the requirement.

**Advantages:**
- Maximum flexibility.
- Complete control over business logic.
- Supports unique requirements.
- Can provide a competitive advantage.

**Disadvantages:**
- Takes more development time.
- Requires testing and deployment effort.
- Creates long-term maintenance responsibilities.
- Can introduce technical debt.
- Requires dedicated engineering ownership.

**QuickCart Example:**

QuickCart requires a custom integration with its courier partners.

The integration involves unique business logic that existing products cannot handle.

Therefore, the engineering team develops a custom integration using code.

## 3. QuickCart: Build vs Buy vs Configure Summary

| Business Requirement | Approach | Reason |
|---|---|---|
| Automatic ticket tagging | Buy | Existing product already solves the problem |
| AI answers using company policies | Configure | Requires custom data, prompts and rules |
| Custom courier integration | Build | Requires unique business logic |

**Important:** Real-world enterprise solutions usually combine all three approaches.

## 4. Four Questions to Decide Between Build, Buy and Configure

### Question 1: Is This a Common Problem?

Ask whether many other companies need the same functionality.

If it is a common requirement, an existing product may already solve it.

**Example:**

Ticket categorization is a common requirement across customer support organizations.

Therefore, purchasing an existing solution may be more practical than building one.

**Recommendation:** Prefer Buy or Configure.

### Question 2: Is It a Competitive Advantage?

Determine whether the requirement makes the customer unique in the market.

If the functionality represents the company's core competitive advantage, custom development may be justified.

**Example:**

A company's unique pricing algorithm or specialized business workflow may require custom development.

**Recommendation:** Consider Build when it provides meaningful differentiation.

### Question 3: Who Will Maintain It?

Custom development creates ongoing responsibilities.

Ask:
- Who will fix bugs?
- Who will handle upgrades?
- Who will monitor the application?
- Who will maintain integrations?
- Who will support the system after the FDE leaves?

If nobody owns the custom solution, it can quickly become technical debt.

**Recommendation:** Do not build custom functionality without a long-term ownership and maintenance plan.

### Question 4: How Fast Is It Needed?

Consider the required delivery timeline.

- Buying an existing product can provide value quickly.
- Configuring a platform is also relatively fast.
- Building a custom solution generally takes longer.

**Recommendation:** Choose the simplest approach that satisfies the business requirement within the required timeline.

## 5. Complete Decision-Making Comparison

| Factor | Buy | Configure | Build |
|---|---|---|---|
| Development Time | Very Low | Low to Medium | High |
| Flexibility | Low | Medium | High |
| Customization | Limited | Moderate | Maximum |
| Maintenance | Mostly Vendor | Shared / Platform Dependent | Internal Engineering Team |
| Initial Effort | Low | Medium | High |
| Best For | Common requirements | Business-specific configurations | Unique requirements |

## 6. Key Takeaways

- Not every business requirement needs custom code.
- Buy when an existing solution already satisfies the requirement.
- Configure when an existing platform can be adapted.
- Build when the requirement is unique or strategically important.
- Evaluate whether the problem is common.
- Determine whether the feature provides competitive advantage.
- Identify who will maintain custom code.
- Consider delivery speed before making the decision.
- Always optimize for business value, reliability and maintainability.

---

# VIDEO 21: WRITING THE SOW AND ACCEPTANCE CRITERIA

## 1. Introduction to Statement of Work (SOW)

A **Statement of Work (SOW)** is a formal project document that defines the work to be performed, project boundaries, deliverables, timelines, assumptions, and acceptance criteria.

It creates a clear agreement between the service provider and the customer.

In an AI implementation project, an FDE must translate business discussions into specific, measurable commitments.

The objective is to ensure that both parties understand:

- What will be built.
- What will be delivered.
- How long the work will take.
- What dependencies exist.
- What is excluded.
- How successful delivery will be measured.

**Golden Rule:** If the scope and deliverables are not clearly documented, disagreements are likely during project execution.

## 2. Six Essential Components of an SOW

### 1. Scope

Scope defines exactly what work will be performed.

It must clearly identify:
- Features included.
- Supported use cases.
- Target users.
- Business regions.
- Functional boundaries.

**QuickCart Example:**

The project will support:
- Where-is-my-order queries.
- Basic return-related queries.
- West region customers only.

This is more precise than saying "Build an AI customer support solution."

### 2. Deliverables

Deliverables are the actual items or outputs the customer will receive at the end of the engagement.

**QuickCart Example:**

The project deliverables include:

1. Working AI support assistant.
2. Evaluation report showing system performance.
3. Operational runbook for ongoing maintenance.
4. Live training session for the customer team.

Each deliverable should be clearly identifiable and verifiable.

### 3. Timeline

The timeline defines the project duration and important milestones.

It should specify:
- Start date.
- End date.
- Project phases.
- Review meetings.
- Delivery milestones.

**QuickCart Example:**

An 8-week pilot with progress reviews every two weeks.

This establishes a clear project schedule and review cadence.

### 4. Assumptions

Assumptions describe the conditions and dependencies required for successful delivery.

These may include:
- Customer-provided data.
- Database access.
- API credentials.
- Infrastructure availability.
- Security approvals.
- Stakeholder availability.

**QuickCart Example:**

Read-only database access must be provided by the customer by Week 2.

If the customer delays access, the project timeline may need to be revised.

Documenting assumptions protects both parties from misunderstandings about external dependencies.

### 5. Out of Scope

Out of Scope identifies functionality and activities that are explicitly excluded from the current project.

This is essential for preventing scope creep.

**QuickCart Example:**

The following are excluded:
- Refund processing.
- Voice calls.
- Support for other geographical regions.

These features may be considered in future phases but are not included in the current engagement.

### 6. Acceptance Criteria

Acceptance Criteria define the objective conditions that must be satisfied for the customer to formally accept the delivered solution.

They answer:

"How will the customer verify that the agreed work is complete?"

Acceptance criteria must be measurable and testable.

## 3. Vague vs Clear Acceptance Criteria

One of the most common mistakes in project documentation is writing vague acceptance criteria.

Vague statements create different interpretations between customers, developers and testers.

### Example 1: System Quality

**Vague:** The bot works well.

Problem: Nobody knows exactly what "works well" means.

**Clear:** At least 95% of answers must be correct across 300 agreed test tickets.

### Example 2: Customer Satisfaction

**Vague:** Customers are happy.

Problem: Happiness is subjective and difficult to verify.

**Clear:** Customer satisfaction must reach at least 4.0/5 during the pilot.

### Example 3: Response Speed

**Vague:** The system should be fast.

Problem: Different people may have different expectations of acceptable response time.

**Clear:** The AI response draft must be generated in under 5 seconds under the agreed test conditions.

## 4. Acceptance Criteria Comparison

| Area | Vague Criteria | Clear Acceptance Criteria |
|---|---|---|
| Accuracy | Bot works well | 95%+ accuracy on 300 test tickets |
| Satisfaction | Customers are happy | CSAT of at least 4.0/5 |
| Speed | System is fast | Draft generated in under 5 seconds |

## 5. Why Acceptance Criteria Matter

Clear acceptance criteria:
- Remove ambiguity.
- Help developers understand expected outcomes.
- Help testers design validation scenarios.
- Prevent disagreements during sign-off.
- Establish objective project completion conditions.
- Provide a basis for evaluating deliverables.

**Important:** Acceptance criteria should be agreed upon before development begins, not invented at the time of project closure.

## 6. QuickCart SOW Summary

| SOW Component | QuickCart Example |
|---|---|
| Scope | Order tracking and basic returns in West region |
| Deliverables | AI assistant, evaluation report, runbook and training |
| Timeline | 8-week pilot, reviews every 2 weeks |
| Assumptions | Read-only database access by Week 2 |
| Out of Scope | Refunds, voice calls and other regions |
| Acceptance Criteria | 95%+ accuracy, CSAT 4.0/5 and draft under 5 seconds |

## 7. Key Takeaways

- SOW is a formal agreement defining project commitments.
- Clearly document the scope.
- List concrete deliverables.
- Specify the timeline and review cadence.
- Document customer dependencies and assumptions.
- Explicitly identify excluded functionality.
- Define measurable acceptance criteria.
- Avoid vague statements such as "works well" or "fast."
- Obtain agreement on acceptance criteria before development begins.

---

# VIDEO 22: WRITING A PRD

## 1. Introduction to Product Requirements Document (PRD)

A **Product Requirements Document (PRD)** explains what is being built, why it is being built, who will use it, and what functionality the solution must provide.

It acts as a common reference for:
- Product managers.
- Software engineers.
- AI engineers.
- Designers.
- Business stakeholders.
- Customer teams.

The objective is to ensure that everyone involved understands the product requirements before development begins.

**Golden Rule:** A PRD explains what the product should do and why, not every low-level implementation detail.

## 2. Five Essential Components of a PRD

### 1. Problem

Clearly define the business problem the product is intended to solve.

The problem statement should be specific and measurable wherever possible.

**QuickCart Example:**

Support agents spend approximately 12 minutes handling each customer ticket, with most of the time spent searching for order status and relevant information.

This identifies:
- The operational problem.
- The existing handling time.
- The primary source of wasted effort.

### 2. Users

Identify who will use the product and in what order.

The PRD must clearly distinguish between current users and future users.

**QuickCart Example:**

Version 1:
- Support agents are the primary users.

Future versions:
- Customers may interact directly with the AI assistant through chat.

This approach prevents the initial release from becoming unnecessarily complex.

### 3. Requirements

Requirements define the exact activities and functionality the system must support.

**QuickCart Example:**

The AI assistant must:

1. Read incoming customer support tickets.
2. Extract the relevant Order ID.
3. Retrieve order details.
4. Check live courier status.
5. Retrieve the relevant return policy.
6. Generate a clear response.
7. Provide the draft to a human support agent for review.

These requirements provide an actionable functional specification for the engineering team.

### 4. Success Metrics

Success metrics define how the product's effectiveness will be evaluated.

They must be measurable and aligned with business objectives.

**QuickCart Example:**

The agreed targets are:

- 40% of tickets automated end-to-end.
- Average handling time reduced from 12 minutes to 4 minutes.
- At least 95% response accuracy.

These metrics establish clear expectations for product performance.

### 5. Non-Goals

Non-Goals define what the product will not attempt to accomplish in the current release.

They help prevent unnecessary feature expansion.

**QuickCart Example:**

Version 1 will not support:
- Refund processing.
- Payment changes.
- Direct customer-facing chat automation.

These capabilities may be considered in future versions.

## 3. QuickCart PRD Summary

| PRD Component | QuickCart Example |
|---|---|
| Problem | 12 minutes per ticket, mostly spent searching for order status |
| Users | Support agents first, customers later through chat |
| Requirements | Read ticket, find order, check courier, retrieve policy and draft reply |
| Success Metrics | 40% automation, 4-minute handling time, 95%+ accuracy |
| Non-Goals | No refunds or payment changes in Version 1 |

## 4. SOW vs PRD – Important Comparison

One of the most important distinctions in enterprise projects is understanding the difference between a Statement of Work and a Product Requirements Document.

Both documents are important, but they serve different purposes.

### SOW – Statement of Work

The SOW is a formal business agreement between the customer and service provider.

It focuses on:
- Project scope.
- Deliverables.
- Timeline.
- Cost.
- Assumptions.
- Exclusions.
- Acceptance criteria.
- Formal sign-off.

**Primary Audience:**
- Project Managers.
- Account Leads.
- Business Stakeholders.
- Legal Teams.

### PRD – Product Requirements Document

The PRD is a product and engineering reference document.

It focuses on:
- Business problem.
- Target users.
- Product functionality.
- Functional requirements.
- Success metrics.
- Non-goals.

**Primary Audience:**
- Software Engineers.
- Product Managers.
- Product Designers.
- AI Engineering Teams.

## 5. SOW vs PRD – Complete Comparison

| Dimension | SOW | PRD |
|---|---|---|
| Full Form | Statement of Work | Product Requirements Document |
| Primary Purpose | Define contractual project commitments | Define product requirements |
| Main Focus | What work will be delivered | What product will be built and why |
| Scope | Project scope | Product functionality |
| Timeline | Clearly specified | May reference delivery milestones |
| Cost | Commonly included | Usually not its primary focus |
| Deliverables | Explicitly documented | Describes required product capabilities |
| Acceptance | Formal acceptance criteria | Product and feature validation |
| Audience | Business, project and legal teams | Product and engineering teams |
| Nature | Formal business agreement | Product specification |

### Easy Way to Remember

**SOW = What we promise to deliver, under which conditions, and when.**

**PRD = What we are building, who needs it, and how it should work.**

## 6. How SOW and PRD Work Together

In an actual enterprise project:

1. Stakeholders discuss the business problem.
2. The team prepares the SOW to define project commitments.
3. The product and engineering teams prepare the PRD.
4. Engineers use the PRD to understand functional requirements.
5. Project managers track deliverables against the SOW.
6. The customer evaluates completion using agreed acceptance criteria.

The SOW establishes the business commitment, while the PRD guides product development.

## 7. Key Takeaways

- PRD explains what is being built and why.
- Clearly identify the business problem.
- Define the target users.
- Document functional requirements.
- Establish measurable success metrics.
- Define non-goals to prevent scope creep.
- SOW is a formal business agreement.
- PRD is a product and engineering specification.
- SOW and PRD complement each other but are not interchangeable.

---

# VIDEO 23: VIDEO CONTENT NOT PROVIDED

The supplied training material jumps from Video 22 to Video 24.

Therefore, Video 23 notes cannot be prepared accurately without its transcript.

---

# VIDEO 24: ARCHITECTURAL DECISION RECORDS (ADRs)

## 1. Introduction to Architectural Decision Records

An **Architectural Decision Record (ADR)** is a short document that captures an important technical or architectural decision, the context behind it, the alternatives considered, and the consequences of the chosen approach.

During an enterprise AI project, engineers make several significant technical decisions.

Examples:
- Which vector database should be used?
- Which AI framework should be selected?
- Should the application use a managed cloud service?
- Which integration architecture is appropriate?
- Should a service be built internally or purchased?

These decisions can have long-term consequences.

An ADR ensures that future developers understand not only what decision was made but also why it was made.

**Golden Rule:** Document important architectural decisions so future engineers do not have to guess why the system was designed in a particular way.

## 2. What Does an ADR Contain?

The QuickCart example uses five important elements:

1. Title and ID.
2. Status.
3. Context.
4. Decision and alternatives.
5. Consequences.

### QuickCart ADR Example

**ADR ID:** ADR-003

**Title:** Vector Database for Policies

**Status:** Accepted – 12 March

### Context

QuickCart needs search capabilities across 400 policy PDFs.

The documents must remain securely within QuickCart's cloud environment.

The engineering team needs an architecture that supports document retrieval while minimizing operational complexity.

### Decision

Use the cloud provider's managed vector search service.

### Alternatives Considered

A self-hosted vector database was evaluated but rejected because it would introduce additional infrastructure and maintenance responsibilities.

### Consequences

**Advantages:**
- Reduced operational overhead.
- Easier maintenance.
- Managed infrastructure.

**Disadvantages:**
- Recurring monthly cloud costs.
- Dependency on the cloud provider's managed service.

This ADR captures the technical reasoning behind the decision.

## 3. Four Core Elements of an ADR

### 1. Context

Context explains the problem, requirements, and constraints that led to the architectural decision.

It answers:

"Why did we need to make this decision?"

**QuickCart Example:**

The company needs to search across 400 policy PDFs while keeping the documents within its cloud environment.

This context helps future engineers understand the original requirement.

### 2. Decision

Decision documents the exact architectural choice.

It should be concise and unambiguous.

**QuickCart Example:**

Use the cloud provider's managed vector search service.

Anyone reading the ADR can immediately identify the selected solution.

### 3. Alternatives

Alternatives describe the other options that were evaluated and explain why they were rejected.

**QuickCart Example:**

A self-hosted vector database was considered but rejected because of additional operational work.

This prevents future developers from repeating the same evaluation without understanding the earlier reasoning.

### 4. Consequences

Consequences explain the advantages and disadvantages of the chosen decision.

Every architectural decision involves trade-offs.

**QuickCart Example:**

Advantages:
- Less infrastructure maintenance.
- Lower operational burden.

Disadvantages:
- Recurring monthly cost.
- Dependence on the cloud provider.

Documenting these trade-offs ensures that the organization understands the long-term implications.

## 4. ADR Structure – Quick Revision

| Component | Purpose | QuickCart Example |
|---|---|---|
| Context | Explains the original problem | Search across 400 policy PDFs |
| Decision | Documents the selected solution | Managed cloud vector search |
| Alternatives | Records rejected options | Self-hosted vector database |
| Consequences | Documents trade-offs | Less maintenance but recurring cost |

## 5. Why Should FDEs Write ADRs?

There are three major reasons.

### Reason 1: The FDE Will Eventually Leave

An FDE usually works with a customer for a specific engagement.

Once the project is completed, the FDE may move to another customer or assignment.

The customer's internal engineering team must then take responsibility for the solution.

Without ADRs, the internal team may struggle to understand:
- Why a particular database was selected.
- Why a specific framework was chosen.
- Why certain alternatives were rejected.
- What trade-offs were accepted.

ADRs preserve this knowledge.

### Reason 2: Technical Decisions Get Questioned

Future engineers or stakeholders may challenge earlier decisions.

For example:

"Why did we choose this managed vector database instead of ToolX or FrameworkY?"

Without documentation, the team may need to repeat the entire architectural discussion.

An ADR provides the original context and reasoning.

This makes technical knowledge easier to transfer.

### Reason 3: ADRs Are Short and Easy to Maintain

Architectural documentation does not always need to be a massive document.

An ADR is generally a short, focused record.

Best practices:
- Keep one ADR focused on one significant decision.
- Use a clear title and identifier.
- Document the context and trade-offs.
- Store it in the project repository.
- Update its status when necessary.

The training example emphasizes that an ADR can be prepared in approximately 10 minutes.

## 6. Best Practices for ADR Management

1. Create an ADR whenever an important architectural decision is made.
2. Keep the document short and focused.
3. Clearly explain the reason behind the decision.
4. Record alternatives and rejection reasons.
5. Document both positive and negative consequences.
6. Store ADRs alongside the project code.
7. Maintain a consistent numbering convention.
8. Update the status if a decision is superseded.

## 7. Example ADR Template

```markdown
# ADR-001: [Decision Title]

## Status
Proposed / Accepted / Rejected / Superseded

## Context
Explain the business problem, technical requirements,
constraints, and circumstances behind this decision.

## Decision
Describe the architectural decision clearly.

## Alternatives Considered
- Alternative 1: Description and reason for rejection.
- Alternative 2: Description and reason for rejection.

## Consequences

### Positive
- Benefit 1.
- Benefit 2.

### Negative
- Trade-off 1.
- Trade-off 2.
```

## 8. Key Takeaways

- ADR stands for Architectural Decision Record.
- ADR documents one significant architectural decision.
- Context explains why the decision was needed.
- Decision describes what was selected.
- Alternatives explain what else was considered.
- Consequences describe the trade-offs.
- ADRs help future engineers understand architectural reasoning.
- Store ADRs in the project repository.
- Keep ADRs short, focused and easy to maintain.
- ADRs are essential for knowledge transfer when an FDE leaves a customer engagement.

---

# SECTION 5: IMPORTANT CONCEPTS TO REMEMBER

## 1. Problem Decomposition

Remember the five-step framework:

1. Clarify – Who is the user and what is the goal?
2. Scope – What is included and excluded?
3. Model Data – What data is required and where does it come from?
4. Design – How will the system components work together?
5. Risks – What can fail and what is the fallback?

## 2. POC vs Pilot vs Production

| Stage | Main Purpose | Typical Duration |
|---|---|---|
| POC | Prove technical feasibility | 1–2 weeks |
| Pilot | Validate with real data and users | 4–8 weeks |
| Production | Operate reliably at full scale | Ongoing |

Remember:
- POC = Can it work?
- Pilot = Does it work in reality?
- Production = Can it operate reliably at scale?

## 3. Preventing Pilot Forever

Remember these four practices:

1. Define go-live criteria before the pilot.
2. Plan production from day one.
3. Involve security teams early.
4. Assign an internal owner for handover.

## 4. Build vs Buy vs Configure

| Approach | Meaning | Best Use Case |
|---|---|---|
| Buy | Use an existing product as-is | Common requirements |
| Configure | Customize an existing platform | Business-specific requirements |
| Build | Develop custom code | Unique or competitive requirements |

Remember the four decision questions:

1. Is this a common problem?
2. Is it a competitive advantage?
3. Who will maintain it?
4. How fast is it needed?

## 5. Statement of Work (SOW)

Remember the six components:

1. Scope.
2. Deliverables.
3. Timeline.
4. Assumptions.
5. Out of Scope.
6. Acceptance Criteria.

## 6. Product Requirements Document (PRD)

Remember the five components:

1. Problem.
2. Users.
3. Requirements.
4. Success Metrics.
5. Non-Goals.

## 7. SOW vs PRD

- SOW = Formal business agreement.
- PRD = Product and engineering requirements document.

## 8. Architectural Decision Records (ADR)

Remember the four core elements:

1. Context.
2. Decision.
3. Alternatives.
4. Consequences.

Remember why ADRs matter:

- FDEs eventually leave.
- Technical decisions get questioned.
- ADRs preserve architectural knowledge.
- They support future maintenance and handover.

---

# SECTION 5: EXAM PREPARATION – IMPORTANT QUESTIONS

## 1. Multiple Choice Questions (MCQs)

### Q1. What is the primary purpose of problem decomposition?

A. To write code faster without planning.

B. To break complex business problems into smaller actionable components.

C. To avoid communicating with stakeholders.

D. To eliminate all technical risks.

**Answer: B. To break complex business problems into smaller actionable components.**

Explanation: Problem decomposition converts vague requirements into manageable engineering tasks.

### Q2. How many steps are included in the problem decomposition framework?

A. Three.

B. Four.

C. Five.

D. Six.

**Answer: C. Five.**

### Q3. What is the first step in the problem decomposition framework?

A. Design.

B. Scope.

C. Clarify.

D. Risks.

**Answer: C. Clarify.**

Explanation: The FDE must first understand the user and their actual business objective.

### Q4. Which step defines what is included and excluded from Version 1?

A. Clarify.

B. Scope.

C. Model Data.

D. Design.

**Answer: B. Scope.**

### Q5. What is the primary purpose of modeling data?

A. To select a programming language.

B. To identify required data, sources and relationships.

C. To define project costs.

D. To prepare customer training.

**Answer: B. To identify required data, sources and relationships.**

### Q6. What should happen when the courier API becomes unavailable?

A. The AI should invent a delivery status.

B. The application should terminate immediately.

C. Show the last known status, flag it and allow human intervention.

D. Ignore the customer query.

**Answer: C. Show the last known status, flag it and allow human intervention.**

### Q7. What does a POC primarily prove?

A. Full production scalability.

B. Technical feasibility.

C. Organization-wide adoption.

D. Long-term profitability.

**Answer: B. Technical feasibility.**

### Q8. What is the typical duration of a POC?

A. 1–2 weeks.

B. 4–8 weeks.

C. 3–6 months.

D. One year.

**Answer: A. 1–2 weeks.**

### Q9. Which stage validates a solution using real data and a limited group of real users?

A. POC.

B. Pilot.

C. Production.

D. Maintenance.

**Answer: B. Pilot.**

### Q10. What is the typical duration of a pilot?

A. 1–2 days.

B. 1–2 weeks.

C. 4–8 weeks.

D. 12 months.

**Answer: C. 4–8 weeks.**

### Q11. What does production deployment primarily demonstrate?

A. The idea can work on sample data.

B. The system works reliably and safely at scale.

C. The engineering team can build a prototype.

D. The model can process one historical ticket.

**Answer: B. The system works reliably and safely at scale.**

### Q12. What is the Pilot Forever problem?

A. A POC that finishes early.

B. A solution that remains stuck in the pilot stage and never reaches production.

C. A production application that requires monitoring.

D. A project that has too many developers.

**Answer: B. A solution that remains stuck in the pilot stage and never reaches production.**

### Q13. Which of the following can prevent a pilot from reaching production?

A. No agreed success metrics.

B. No production budget.

C. Late security review.

D. All of the above.

**Answer: D. All of the above.**

### Q14. What is the recommended approach for security reviews?

A. Start after production deployment.

B. Start only when the pilot finishes.

C. Involve security teams early.

D. Avoid security reviews during development.

**Answer: C. Involve security teams early.**

### Q15. What is the primary purpose of an internal production owner?

A. To approve employee salaries.

B. To maintain and operate the solution after the FDE leaves.

C. To write the original POC.

D. To purchase additional software.

**Answer: B. To maintain and operate the solution after the FDE leaves.**

### Q16. Which approach uses an existing product without custom development?

A. Build.

B. Buy.

C. Configure.

D. Re-engineer.

**Answer: B. Buy.**

### Q17. Which approach involves customizing an existing platform using prompts, business rules and customer data?

A. Buy.

B. Configure.

C. Build.

D. Replace.

**Answer: B. Configure.**

### Q18. Which approach provides maximum flexibility?

A. Buy.

B. Configure.

C. Build.

D. Use As-Is.

**Answer: C. Build.**

### Q19. QuickCart purchases an existing ticket-tagging product. Which approach is being used?

A. Build.

B. Configure.

C. Buy.

D. Custom Integration.

**Answer: C. Buy.**

### Q20. QuickCart uses its own product knowledge and policies to customize an AI platform. Which approach is being used?

A. Buy.

B. Configure.

C. Build.

D. Replace.

**Answer: B. Configure.**

### Q21. QuickCart develops a custom courier integration. Which approach is being used?

A. Buy.

B. Configure.

C. Build.

D. Use As-Is.

**Answer: C. Build.**

### Q22. Which is NOT one of the four questions used to evaluate Build vs Buy vs Configure?

A. Is this a common problem?

B. Is it a competitive advantage?

C. Who will maintain it?

D. How many employees are in the company?

**Answer: D. How many employees are in the company?**

### Q23. What is the full form of SOW?

A. System of Workflow.

B. Statement of Work.

C. Software Operations Workflow.

D. Scope of Website.

**Answer: B. Statement of Work.**

### Q24. How many essential components of an SOW are discussed in Video 21?

A. Four.

B. Five.

C. Six.

D. Seven.

**Answer: C. Six.**

### Q25. Which SOW component identifies functionality that will not be delivered?

A. Deliverables.

B. Timeline.

C. Out of Scope.

D. Acceptance Criteria.

**Answer: C. Out of Scope.**

### Q26. Which of the following is a clear acceptance criterion?

A. The bot should work well.

B. Customers should be happy.

C. The system should be fast.

D. 95%+ accuracy across 300 test tickets.

**Answer: D. 95%+ accuracy across 300 test tickets.**

### Q27. What is the primary purpose of acceptance criteria?

A. To define employee responsibilities.

B. To establish objective conditions for customer sign-off.

C. To select the AI model.

D. To define project pricing.

**Answer: B. To establish objective conditions for customer sign-off.**

### Q28. What does a PRD primarily explain?

A. What is being built and why.

B. Only project cost.

C. Only legal terms.

D. Employee compensation.

**Answer: A. What is being built and why.**

### Q29. How many essential components of a PRD are discussed in Video 22?

A. Three.

B. Four.

C. Five.

D. Six.

**Answer: C. Five.**

### Q30. Which of the following is a PRD component?

A. Problem.

B. Users.

C. Requirements.

D. All of the above.

**Answer: D. All of the above.**

### Q31. Which document primarily defines contractual scope, cost, timeline and deliverables?

A. PRD.

B. SOW.

C. ADR.

D. Runbook.

**Answer: B. SOW.**

### Q32. Which document primarily guides the engineering team on product functionality?

A. SOW.

B. PRD.

C. Invoice.

D. Purchase Order.

**Answer: B. PRD.**

### Q33. What is the full form of ADR?

A. Application Design Requirement.

B. Architectural Decision Record.

C. Automated Development Report.

D. Architecture Deployment Review.

**Answer: B. Architectural Decision Record.**

### Q34. What is the primary purpose of an ADR?

A. To document an important architectural decision and its reasoning.

B. To record employee attendance.

C. To track project invoices.

D. To define customer support schedules.

**Answer: A. To document an important architectural decision and its reasoning.**

### Q35. Which ADR component explains the problem and constraints behind a decision?

A. Decision.

B. Context.

C. Consequences.

D. Alternatives.

**Answer: B. Context.**

### Q36. Which ADR component documents the exact selected solution?

A. Context.

B. Alternatives.

C. Decision.

D. Consequences.

**Answer: C. Decision.**

### Q37. Which ADR component explains the options evaluated but not selected?

A. Context.

B. Decision.

C. Alternatives.

D. Status.

**Answer: C. Alternatives.**

### Q38. Which ADR component explains the advantages and disadvantages of a decision?

A. Context.

B. Consequences.

C. Title.

D. Status.

**Answer: B. Consequences.**

### Q39. Where should ADRs ideally be stored?

A. Only in personal email.

B. Inside the project repository.

C. In an employee's private notes.

D. Only in meeting recordings.

**Answer: B. Inside the project repository.**

### Q40. Why are ADRs particularly important when an FDE leaves a customer engagement?

A. They eliminate the need for software testing.

B. They preserve architectural knowledge for the internal engineering team.

C. They automatically maintain the application.

D. They replace all technical documentation.

**Answer: B. They preserve architectural knowledge for the internal engineering team.**

---

# SECTION 5: QUICK REVISION – IMPORTANT NUMBERS

| Item | Value |
|---|---|
| Problem Decomposition Steps | 5 |
| QuickCart Support Agents | 120 |
| Version 1 Use Cases | 2 |
| Version 1 Scope | Order Tracking and Basic Returns |
| Refund Processing | Out of Scope |
| POC Duration | 1–2 Weeks |
| POC Historical Tickets | 50 |
| Pilot Duration | 4–8 Weeks |
| Pilot Traffic | 10% of Live Tickets |
| Production Ticket Volume | 8,000 Tickets/Day |
| SOW Components | 6 |
| SOW Pilot Duration | 8 Weeks |
| SOW Review Frequency | Every 2 Weeks |
| Database Access Deadline | Week 2 |
| Acceptance Accuracy Target | 95%+ |
| Acceptance Test Dataset | 300 Tickets |
| CSAT Acceptance Target | 4.0/5 |
| Response Draft Time | Under 5 Seconds |
| PRD Components | 5 |
| ADR Example ID | ADR-003 |
| Policy Documents | 400 PDFs |
| ADR Example Creation Time | Approximately 10 Minutes |

---

# SECTION 5: FINAL REVISION CHECKLIST

Before attempting the FDE exam, make sure you can confidently explain:

- [ ] What problem decomposition means and why it is important.
- [ ] The five steps of the problem decomposition framework.
- [ ] The difference between clarifying and scoping.
- [ ] How to model data and identify relationships.
- [ ] How to design a complete AI application workflow.
- [ ] Why failure handling and fallback mechanisms matter.
- [ ] The difference between POC, Pilot and Production.
- [ ] The typical duration and users involved in each stage.
- [ ] What causes the Pilot Forever problem.
- [ ] How to establish production readiness from day one.
- [ ] The difference between Buy, Configure and Build.
- [ ] The four questions used to select an implementation approach.
- [ ] The six components of an SOW.
- [ ] The difference between vague and measurable acceptance criteria.
- [ ] The five components of a PRD.
- [ ] The difference between SOW and PRD.
- [ ] What an Architectural Decision Record is.
- [ ] The four core elements of an ADR.
- [ ] Why ADRs are important for technical handover.
- [ ] How to write and maintain an ADR.

---

# END OF SECTION 5 – DECOMPOSITION, SCOPING AND THE SOW

**Videos Covered:** 18–22 and 24

**Core Learning:** A successful Forward-Deployed Engineer must convert vague business requirements into structured engineering plans. This involves decomposing problems, defining project boundaries, choosing between POC, pilot and production, selecting the right Build vs Buy vs Configure approach, documenting commitments through an SOW, defining product requirements through a PRD, and recording important architectural decisions using ADRs.

**Important Note:** Video 23 transcript was not included in the supplied material. Video 24 covers Architectural Decision Records.
