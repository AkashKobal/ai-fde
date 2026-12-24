# AI Forward-Deployed Engineer (FDE) – Complete Study Material
## Videos 11–17 | Detailed Notes, Exam Preparation & Practice Questions

---

# VIDEO 11: MAPPING THE STAKEHOLDERS

## 1. Introduction to Stakeholder Mapping

A **Stakeholder Map** identifies all the important people involved in a project, their responsibilities, and their influence on the project's success.

Before writing a single line of code, a Forward-Deployed Engineer (FDE) must understand who matters in the customer's organization.

A successful AI project depends not only on engineering but also on the people who fund, approve, use, maintain, and support the solution.

### Why does discovery come before coding?

There are three major reasons:

**1. Business requirements are usually vague**

Leadership might say, "We want AI for support."

However, this is only a broad request, not a clear engineering problem.

An FDE must investigate:
- What type of customer support is required?
- Which specific queries need to be handled?
- What business outcome is expected?
- What problem should the AI solution solve?

**2. Solving the wrong problem wastes time**

Starting development without understanding the actual problem can result in weeks or months of wasted engineering effort.

Building quickly in the wrong direction is one of the costliest mistakes an FDE can make.

**3. People determine project success**

Even the best AI solution can fail if:
- Leadership does not approve it.
- End users do not adopt it.
- IT does not provide the required access.
- Security teams reject the implementation.
- Finance does not approve the budget.

Therefore, stakeholder alignment must happen before development begins.

## 2. The Six Key Stakeholders

Every FDE should identify these six important stakeholder categories.

### 1. Sponsor

The sponsor is the person who funds the project and defines what success looks like.

Responsibilities:
- Owns or controls the project budget.
- Defines business expectations.
- Provides executive support.
- Evaluates business outcomes.

**QuickCart example:** Neha is the sponsor because she owns the budget and sets business expectations.

### 2. Champion

A champion is a respected person within the team who encourages adoption and helps promote the solution among other employees.

Responsibilities:
- Encourages employees to use the solution.
- Builds trust in the AI system.
- Collects user feedback.
- Helps drive adoption.

**QuickCart example:** Ravi is the champion because his opinion carries weight and he encourages the team to adopt the solution.

### 3. End Users

End users are the people who interact with the AI solution in their daily work.

Responsibilities:
- Use the system regularly.
- Provide feedback about usability.
- Identify practical workflow problems.
- Validate whether the solution addresses their pain points.

**QuickCart example:** The 120 support agents who use the solution every day.

### 4. IT Team

The IT team manages the organization's technical infrastructure, systems, integrations, and access permissions.

Responsibilities:
- Provides system access.
- Manages infrastructure.
- Handles integrations.
- Controls technical permissions.
- Supports deployment requirements.

**QuickCart example:** Arjun is the IT lead.

If IT is not involved early, the project may face integration and access-related delays.

### 5. Security and Legal

Security and legal teams evaluate data usage, compliance requirements, and overall project risks.

Responsibilities:
- Approve data usage.
- Evaluate security risks.
- Review customer data protection.
- Ensure compliance requirements are addressed.
- Identify potential legal issues.

**QuickCart example:** Meera, the Chief Information Security Officer (CISO), represents the security function.

### 6. Finance

Finance evaluates the financial feasibility and business return of the project.

Responsibilities:
- Reviews project costs.
- Evaluates licensing expenses.
- Checks infrastructure costs.
- Evaluates return on investment (ROI).
- Ensures financial justification.

**QuickCart example:** Karan represents the finance team.

## 3. QuickCart Stakeholder Mapping Summary

| Stakeholder | Person | Primary Responsibility |
|---|---|---|
| Sponsor | Neha | Budget and business expectations |
| Champion | Ravi | User adoption and team support |
| End Users | 120 Support Agents | Daily usage and feedback |
| IT | Arjun | Infrastructure, access and integrations |
| Security and Legal | Meera (CISO) | Data security and compliance |
| Finance | Karan | Costs and ROI |

## 4. Key Takeaways

- Never start coding before understanding the stakeholders.
- Identify who funds, approves, uses, and maintains the solution.
- Involve IT and security from the beginning.
- End users are essential because they understand actual operational problems.
- A technically successful solution can still fail because of poor adoption.

---

# VIDEO 12: RUNNING A DISCOVERY INTERVIEW

## 1. Introduction to Discovery Interviews

A **Discovery Interview** is a structured conversation between an FDE and customer stakeholders to understand their actual business problems, daily activities, operational challenges, and expectations.

The primary responsibility of an FDE during a discovery interview is not to pitch solutions or demonstrate AI models.

Instead, the FDE must:
- Ask meaningful questions.
- Listen more than they speak.
- Understand the customer's actual workflow.
- Identify the root cause behind reported problems.
- Discover opportunities where AI can create business value.

Customers often describe symptoms or request specific features instead of explaining the actual root cause.

Therefore, asking the right questions is essential.

## 2. The Four Most Important Discovery Questions

### Question 1: Walk me through your day.

This question helps understand how employees actually perform their daily activities.

Why is it important?

Official documentation and company manuals explain how a process should work theoretically.

However, employees may follow different practices in reality.

By asking this question, an FDE can discover:
- Manual workarounds.
- Hidden spreadsheets.
- Repetitive activities.
- Operational bottlenecks.
- Actual day-to-day challenges.

**QuickCart example:**

When Ravi explains his daily routine, the FDE discovers that he spends half his day checking the courier website.

This activity is not necessarily documented in the official process, but it represents a significant operational bottleneck.

### Question 2: What takes the most time?

This question identifies time-consuming and repetitive activities.

The objective is to find tasks that consume significant employee time and could benefit from automation or AI.

Why is it important?

Building AI for a task that takes only two minutes per week may provide very little business value.

Instead, focus on activities that:
- Occur frequently.
- Consume significant time.
- Require repetitive manual effort.
- Involve searching across multiple systems.

### Question 3: What happens when it goes wrong?

This question identifies the consequences and risks associated with process failures.

An FDE must understand the impact of mistakes before automating a business process.

Consider:
- Does the error create a minor inconvenience?
- Does it result in financial loss?
- Can it create compliance problems?
- Can it damage customer trust?
- Does it cause a customer to leave?

Understanding the consequences helps determine the appropriate level of automation and human review.

### Question 4: How do you measure success today?

This question identifies the existing performance metrics and establishes a baseline.

Examples:
- Average handling time.
- Error rates.
- Number of tickets processed.
- Operational costs.
- Customer satisfaction.

Without baseline measurements, it is impossible to demonstrate whether an AI implementation actually improved business performance.

## 3. QuickCart Discovery Interview Example

During the conversation with Ravi, the FDE discovers that he spends half his day checking courier websites.

This reveals a real operational problem.

The discovery process helps identify an opportunity for automation that might not appear in official documentation.

## 4. Good Discovery Practices (DOs)

**1. Ask open-ended questions**

Use how and why questions instead of simple yes/no questions.

Example:
- Good: How do you currently handle customer complaints?
- Bad: Do you need an AI chatbot?

**2. Talk to real end users**

Do not rely exclusively on managers.

Managers understand the high-level business process, while end users understand the actual daily challenges.

**3. Record exact words and numbers**

Document the customer's actual terminology, measurements, and specific statements.

Avoid assumptions and generalizations.

**4. Repeat back what you heard**

Summarize the customer's explanation and confirm whether your understanding is correct.

This prevents misunderstandings.

## 5. Common Discovery Mistakes (DON'Ts)

| Mistake | Why to Avoid It |
|---|---|
| Pitching a solution in the first meeting | Discovery should focus on understanding the problem. |
| Asking leading questions | Customers may simply agree without explaining their actual needs. |
| Depending only on official documentation | Documentation may not reflect real working practices. |
| Promising delivery timelines too early | The actual data and technical complexity may not yet be understood. |

## 6. Key Takeaways

- Listen more than you speak.
- Ask open-ended questions.
- Understand the actual problem before proposing a solution.
- Interview real end users, not just managers.
- Capture exact numbers and customer terminology.
- Never promise delivery dates before understanding the data and requirements.

---

# VIDEO 13: MAPPING THE CURRENT WORKFLOW

## 1. Introduction to Workflow Mapping

**Workflow Mapping** is the process of documenting and visualizing the customer's existing business process step by step.

Before developing an AI solution, an FDE must understand how the work is currently performed.

The objective is to identify:
- Bottlenecks.
- Manual activities.
- Delays.
- Repetitive tasks.
- Error-prone activities.
- Inefficient handoffs between teams.

Without understanding the current workflow, it is difficult to identify where AI and automation can create meaningful improvements.

## 2. QuickCart: Current Ticket Handling Workflow

QuickCart uses a five-step process to handle customer support tickets.

### Step 1: Read the Ticket – 1 Minute

A human support agent reads the incoming customer message and understands the issue.

Time required: **1 minute**

### Step 2: Find the Order – 3 Minutes

The agent opens the order management system and searches for customer details or the relevant order ID.

Time required: **3 minutes**

### Step 3: Check Courier – 4 Minutes

The agent takes the tracking details, opens the courier website, waits for it to load, and checks the actual delivery status.

Time required: **4 minutes**

This is the most time-consuming step in the entire workflow.

### Step 4: Check Policy – 2 Minutes

The agent opens the written policy PDF and checks which rules apply to the customer's issue.

Time required: **2 minutes**

### Step 5: Write the Reply – 2 Minutes

After gathering all the required information, the agent prepares and sends a response to the customer.

Time required: **2 minutes**

## 3. Complete Workflow Breakdown

| Step | Activity | Time Required |
|---|---|---|
| 1 | Read the customer ticket | 1 minute |
| 2 | Find the order | 3 minutes |
| 3 | Check courier website | 4 minutes |
| 4 | Check policy PDF | 2 minutes |
| 5 | Write the customer reply | 2 minutes |
| | **Total** | **12 minutes** |

### Important Observation

Checking the courier website consumes 4 minutes, making it the biggest individual time-consuming activity.

Therefore, it becomes the best initial candidate for automation.

## 4. Four Patterns to Identify in a Workflow

An FDE should look for four important patterns when analyzing an existing business workflow.

### 1. Slow Steps

Slow steps are activities that create bottlenecks because employees spend excessive time waiting, searching, or transferring information manually.

Examples:
- Searching across multiple systems.
- Waiting for websites to load.
- Copying and pasting information.
- Manually retrieving records.

These are potential automation opportunities.

### 2. Repeated Steps

Repeated steps are activities performed frequently, sometimes hundreds or thousands of times every day.

Examples:
- Checking order status.
- Processing customer queries.
- Retrieving tracking information.
- Repeating the same data-entry activities.

AI and automation can reduce repetitive manual effort.

### 3. Error-Prone Steps

Error-prone steps are activities where human mistakes can create financial losses or negatively affect customer trust.

Examples:
- Entering incorrect customer details.
- Selecting the wrong order.
- Missing important information.
- Providing incorrect policy information.

These activities require accuracy and consistency.

### 4. Handoffs

Handoffs occur when one team completes its work and transfers responsibility to another team.

Examples:
- Waiting for email responses.
- Waiting for approvals.
- Manual follow-ups.
- Transferring information between departments.

These handoffs can create delays and unnecessary operational friction.

## 5. Key Takeaways

- Always map the existing workflow before automating it.
- Identify the time required for every individual step.
- Look for slow, repeated, and error-prone activities.
- Identify unnecessary handoffs between teams.
- Start automation with the most time-consuming and valuable bottleneck.

---

# VIDEO 14: CHOOSING THE RIGHT AI USE CASE

## 1. Introduction to AI Use Case Selection

Choosing the right AI use case is one of the most important responsibilities of an FDE.

Businesses often want to implement AI everywhere, but attempting to automate everything at once can lead to project failure.

The objective is to identify a first use case that provides:

- High business value.
- Technical feasibility.
- Operational practicality.
- Measurable business impact.

The FDE must evaluate and prioritize opportunities before development begins.

## 2. Value vs Feasibility Matrix

The **Value vs Feasibility Matrix** helps evaluate different AI opportunities based on two dimensions:

1. Business Value – How much benefit will the solution provide?
2. Feasibility – How easy or difficult is it to implement?

There are four major categories.

### Quadrant 1: High Value + Easy to Build (START HERE)

These are the best initial AI use cases.

They provide significant business benefits with relatively low technical complexity.

**Example: Where is my order?**

Customer support teams receive many order-tracking questions.

In a typical company, this question can account for 45% of all customer support tickets.

Why is this a good use case?
- High ticket volume.
- Tracking information already exists.
- Low implementation risk.
- Significant potential cost savings.
- Can be implemented relatively quickly.

**Priority: Highest**

### Quadrant 2: High Value + Difficult to Build (PLAN NEXT)

These use cases provide significant business value but require more complex implementation.

**Example: Automatic Refunds**

Why is this difficult?
- Financial risk.
- Multiple approval levels.
- Strict policy checks.
- Need for accurate transaction processing.

These use cases should be planned for a later phase after the technical foundation is established.

**Priority: High, but not the first implementation.**

### Quadrant 3: Low Value + Easy to Build (QUICK WINS LATER)

These are technically simple but provide limited business impact.

**Example: Automatic Ticket Tagging**

A classifier can automatically assign categories to incoming support tickets.

However, compared with resolving customer problems directly, the business impact is relatively small.

Keep these ideas in the backlog and implement them later if resources permit.

**Priority: Low**

### Quadrant 4: Low Value + Difficult to Build (AVOID)

These use cases require significant engineering effort but provide very little business value.

**Example: AI Return Product Reviews**

This involves considerable engineering effort and quality risks while delivering limited business benefits.

Avoid spending valuable engineering resources on these opportunities.

**Priority: Lowest**

## 3. Value vs Feasibility Summary

| Category | Business Value | Technical Difficulty | Recommendation |
|---|---|---|---|
| High Value + Easy | High | Low | Start Here |
| High Value + Difficult | High | High | Plan Next |
| Low Value + Easy | Low | Low | Quick Wins Later |
| Low Value + Difficult | Low | High | Avoid |

## 4. Four Factors for Scoring an AI Use Case

After identifying possible use cases, evaluate them using four important parameters.

### 1. Value

Determine the actual business impact.

Questions to ask:
- How many customer support tickets are involved?
- How many manual hours are spent every week?
- How much money does the problem affect?
- How many employees are involved?

A use case affecting thousands of tickets or saving significant operational costs has high business value.

### 2. Data

Determine whether the required data exists and whether the team can access it.

Questions to ask:
- Does the required data exist?
- Is the data available in the relevant systems?
- Is the data clean and usable?
- Does the engineering team have permission to access it?

A high-value idea cannot be implemented effectively if the required data is unavailable.

### 3. Risk

Evaluate the consequences if the AI system makes a mistake.

Questions to ask:
- Could the mistake cause financial loss?
- Could it create a security issue?
- Could it cause legal problems?
- Would human review be required?

High-risk use cases may require a human-in-the-loop approach.

### 4. Speed

Determine how quickly the team can build and demonstrate results.

The goal is to deliver a working prototype and measurable results in weeks rather than waiting six months or a year.

Quick implementation helps:
- Demonstrate business value.
- Build customer confidence.
- Prove the concept.
- Gain stakeholder approval.
- Create momentum for larger projects.

## 5. QuickCart: Selecting the First AI Use Case

The customer query "Where is my order?" is selected as the first AI use case.

Reasons:

- Ticket volume is high.
- Order tracking data already exists.
- Implementation risk is minimal.
- Results can be demonstrated within a few weeks.

Therefore, it is a strong candidate for the first AI implementation.

## 6. Key Takeaways

- Always prioritize business value and technical feasibility.
- Start with high-value, easy-to-build use cases.
- Plan complex, high-value opportunities for later phases.
- Avoid low-value, technically difficult projects.
- Evaluate value, data, risk, and speed before selecting a use case.
- Focus on measurable business outcomes rather than building AI for the sake of AI.

---

# VIDEO 15: CHECKING DATA READINESS

## 1. Introduction to Data Readiness

**Data Readiness** is the process of evaluating whether the customer's data is available, accessible, clean, complete, and safe to use for an AI implementation.

The golden rule is:

**Always check the data before promising anything to the customer or stakeholder.**

Even the most powerful AI model cannot deliver reliable results if the underlying data is poor, incomplete, or inaccessible.

An FDE must evaluate data readiness before committing to project timelines or implementation plans.

## 2. The Five Data Readiness Questions

The QuickCart data readiness framework evaluates five important questions.

### 1. Where does the data live?

Identify the locations of all required data sources.

**QuickCart example:**

Data is distributed across three sources:

- Order system running on a 15-year-old database.
- External courier APIs for tracking information.
- Policy PDFs containing return rules.

**Status: Known**

The team understands where the required data resides.

However, the data is spread across legacy databases, live APIs, and unstructured documents.

### 2. Can we actually access it?

Knowing where the data exists is not enough.

The engineering team must also have the required permissions to access it.

**QuickCart example:**

The IT department requires two whole weeks to approve simple read-only database access.

**Status: Risk**

Access approval can delay the entire project before development even begins.

This is why access requirements should be identified and requested early.

### 3. Is the data clean?

Data must be consistent and usable before it can be processed effectively.

**QuickCart example:**

Dates are stored in three different formats across different systems.

If inconsistent data is passed directly into an AI pipeline, it can cause processing problems and incorrect results.

**Status: Fix Needed**

The engineering team must clean and standardize the date formats.

### 4. Is the data complete?

The required information must be available for the intended use case.

**QuickCart example:**

Courier tracking information is missing for 5% of orders.

This means one out of every 20 orders has no tracking information.

**Status: Gap**

The AI system cannot retrieve tracking information for these orders.

The team must determine how to handle missing tracking information before deployment.

### 5. Is the data sensitive?

Customer information may contain personally identifiable information (PII).

**QuickCart example:**

The data contains:
- Customer names.
- Phone numbers.
- Physical delivery addresses.

**Status: Needs Care**

Sensitive customer information must be protected before being passed into an AI system.

Potential protection measures include:
- Data masking.
- Anonymization.
- Privacy compliance.

## 3. QuickCart Data Readiness Summary

| Question | QuickCart Finding | Status |
|---|---|---|
| Where does the data live? | Legacy database, courier APIs, policy PDFs | Known |
| Can we access it? | IT approval requires two weeks | Risk |
| Is it clean? | Three different date formats | Fix Needed |
| Is it complete? | Tracking data missing for 5% of orders | Gap |
| Is it sensitive? | Contains names, phone numbers and addresses | Needs Care |

## 4. Why Data Readiness Matters

### 1. AI is only as good as its data

An advanced AI model cannot compensate for poor-quality, outdated, or incorrect data.

Bad input data can produce unreliable outputs.

### 2. Access takes time

Enterprise environments typically involve:
- IT approval processes.
- Security reviews.
- Governance requirements.
- Access permissions.

These processes can delay development.

Therefore, request access early.

### 3. Data gaps change project timelines

A project initially estimated to take four weeks may extend to three months if a critical data source is missing.

Identifying data gaps early prevents unrealistic delivery commitments.

## 5. Practical Data Readiness Best Practice

During the first week of a project:

- Request database access.
- Identify required data sources.
- Contact IT and security teams.
- Check data quality.
- Identify missing information.

While IT and security teams process approvals, the engineering team can continue other preparation activities.

This reduces unnecessary waiting time.

## 6. Key Takeaways

- Always check data readiness before promising delivery.
- Identify where the data lives.
- Confirm that the engineering team can access it.
- Check data quality and consistency.
- Identify missing information.
- Protect sensitive customer information.
- Request access during the first week.

---

# VIDEO 16: DEFINING SUCCESS METRICS AND A BASELINE

## 1. Introduction to Success Metrics and Baselines

A **Baseline** is the measurement of the current business performance before an AI solution is implemented.

**Success Metrics** are measurable targets used to evaluate whether the AI implementation achieves the expected business outcomes.

Before building an AI model or designing a pipeline, an FDE must agree with the customer on how success will be measured.

The golden rule is:

**If you have no baseline, you have no proof of improvement.**

Without measuring current performance, it is impossible to demonstrate the actual business value delivered by AI.

## 2. QuickCart: Existing Business Baseline

Before implementing AI, QuickCart has the following operational metrics.

### 1. Daily Support Ticket Volume

QuickCart receives:

**8,000 support tickets per day.**

This represents a significant daily workload for the support team.

### 2. Average Handling Time (AHT)

Each ticket takes approximately:

**12 minutes per ticket.**

This is the average time required for an agent to resolve one customer ticket.

### 3. Cost Per Ticket

Each ticket handled by a human agent costs approximately:

**₹60 per ticket.**

This represents the operational cost of handling customer queries.

## 3. QuickCart Baseline Summary

| Metric | Current Baseline |
|---|---|
| Daily Support Tickets | 8,000 |
| Average Handling Time | 12 minutes |
| Human Handling Cost | ₹60 per ticket |
| AI Fully Answered Tickets | 0% |
| Customer Satisfaction | 3.6/5 |
| AI Answer Accuracy Baseline | Not officially tracked |

### Important Calculation

Daily human handling cost:

8,000 × ₹60 = ₹4,80,000 per day.

This demonstrates the potential financial impact of optimizing the support process.

## 4. Success Metrics Agreed with Neha

The FDE and sponsor (Neha) agree on specific targets for the AI pilot.

### 1. Tickets Fully Answered by AI

**Current baseline:** 0%

**Pilot target:** 40%

The objective is for AI to completely resolve 40% of incoming tickets without requiring manual intervention.

### 2. Average Handling Time

**Current baseline:** 12 minutes.

**Pilot target:** 4 minutes.

AI should help reduce the average handling time from 12 minutes to 4 minutes.

### 3. Answer Accuracy

**Current baseline:** Not officially tracked.

**Pilot target:** 95%+ accuracy.

Accuracy must be verified directly by domain experts.

Fast answers are not sufficient if they are incorrect.

### 4. Customer Satisfaction Score (CSAT)

**Current baseline:** 3.6/5.

**Pilot target:** At least 4.0/5.

The objective is to improve the customer experience through faster and more accurate responses.

## 5. QuickCart Success Metrics Summary

| Metric | Current Baseline | Pilot Target |
|---|---|---|
| Tickets Fully Answered by AI | 0% | 40% |
| Average Handling Time | 12 minutes | 4 minutes |
| Answer Accuracy | Not officially tracked | 95%+ |
| Customer Satisfaction | 3.6/5 | 4.0/5 or higher |

## 6. Why Success Metrics Matter

Success metrics help an FDE:

- Measure business improvement.
- Demonstrate ROI.
- Evaluate AI performance.
- Compare pre-implementation and post-implementation results.
- Build stakeholder confidence.
- Justify further AI investment.

These metrics will also be used later when preparing the ROI one-pager.

## 7. Key Takeaways

- Establish a baseline before implementing AI.
- Agree on success metrics with stakeholders.
- Use measurable targets rather than vague expectations.
- Evaluate both operational efficiency and answer quality.
- Track customer satisfaction.
- Validate AI accuracy through domain experts.
- Without a baseline, there is no reliable proof of improvement.

---

# VIDEO 17: THE ASSUMPTIONS AND RISKS LOG

## 1. Introduction to Assumptions and Risks Log

During an AI implementation, an FDE makes several assumptions about:

- Data availability.
- Infrastructure.
- Technical capabilities.
- Project timelines.
- Business expectations.
- Security requirements.

These assumptions may introduce risks if they are not verified.

An **Assumptions and Risks Log** is a document used to record assumptions and potential project risks, assign ownership, and define actions to validate or mitigate them.

The most important rule is:

**Write down assumptions and risks and share them early.**

Never keep assumptions in your head or wait until delivery day to communicate problems.

## 2. Four Core Columns of the Log

The QuickCart project uses four important columns.

### 1. Item

Describes the exact assumption or potential risk.

Example:
- Courier API allows 10 calls per second.
- Database access will be approved in two weeks.
- Security review may block customer data usage.

### 2. Type

Identifies whether the entry is an assumption or an active risk.

Two possible categories:
- Assumption.
- Risk.

### 3. Owner

Identifies the specific person responsible for tracking and resolving the item.

If nobody owns an item, nobody is accountable for fixing it.

### 4. Action

Defines the concrete next step required to validate an assumption or mitigate a risk.

## 3. Understanding Assumptions vs Risks

### Assumption

An assumption is something the project team believes to be true but has not yet officially verified.

Example:

The team assumes that the courier API allows 10 calls per second.

However, nobody has confirmed the limit in writing or tested it under load.

This is an assumption because it has not yet been validated.

### Risk

A risk is an identified uncertainty that could seriously disrupt or block the project if it materializes.

Example:

The security team may reject the use of customer data.

This could prevent the project from moving forward.

Therefore, it is classified as a risk.

### Important Difference

| Assumption | Risk |
|---|---|
| Something believed to be true but not verified | An identified uncertainty that could negatively affect the project |
| Requires validation | Requires mitigation |
| May become a confirmed fact or an issue | May materialize and disrupt the project |

**Remember:** Every assumption is basically a risk until someone officially confirms it.

## 4. QuickCart Assumptions and Risks Log

### Entry 1: Courier API Rate Limit

**Item:** Courier API allows 10 calls per second.

**Type:** Assumption

**Owner:** Arjun

**Action:** Confirm the exact API rate limit directly with the courier partner.

Reason: Nobody has verified the rate limit in writing or tested it under load.

### Entry 2: Database Access Approval

**Item:** Database access will be approved in two weeks.

**Type:** Assumption

**Owner:** Arjun

**Action:** Request database access during the first week itself.

Reason: The project team is assuming that IT approval will arrive within two weeks, but this is not officially guaranteed.

### Entry 3: Security Review

**Item:** Security review may block customer data usage.

**Type:** Risk

**Owner:** Meera

**Action:** Meet with the security team in week two and address compliance concerns proactively.

Reason: Security restrictions could prevent the project from using customer data.

### Entry 4: Support Agent Trust

**Item:** Support agents may not trust AI-generated answers.

**Type:** Risk

**Owner:** Ravi

**Action:** Involve support agents early and collect their feedback from day one.

Reason: If frontline employees do not trust AI answers, the solution may fail during adoption.

## 5. QuickCart Assumptions and Risks Summary

| Item | Type | Owner | Action |
|---|---|---|---|
| Courier API allows 10 calls per second | Assumption | Arjun | Confirm rate limit with courier partner |
| Database access approved in two weeks | Assumption | Arjun | Request access in week one |
| Security review may block customer data usage | Risk | Meera | Meet security team in week two |
| Support agents may not trust AI answers | Risk | Ravi | Involve agents early and collect feedback |

## 6. Four Best Practices for Managing the Log

### 1. Write It on Day One

Create the assumptions and risks log during project kickoff.

Do not wait until problems appear.

Record every unverified assumption immediately.

### 2. Assign an Owner

Every item must have a specific person responsible for tracking and validating it.

Assign a target date for validation.

### 3. Review It Every Week

The log must be maintained throughout the project.

During weekly team meetings:
- Review existing assumptions.
- Validate confirmed assumptions.
- Close resolved items.
- Update active risks.
- Add newly identified risks.

### 4. Share It with the Customer

Share the log directly with the customer to maintain transparency.

Discuss assumptions and potential risks from the beginning.

This prevents unexpected surprises later in the project.

## 7. Key Takeaways

- Document assumptions and risks from day one.
- Clearly distinguish assumptions from risks.
- Assign an owner to every item.
- Define a concrete action for each entry.
- Review the log every week.
- Share the log with the customer.
- Every assumption remains a risk until officially confirmed.

---

# SECTION 4: IMPORTANT CONCEPTS TO REMEMBER

## 1. Stakeholder Mapping

Identify six stakeholders:

1. Sponsor – Funds the project and defines success.
2. Champion – Encourages adoption.
3. End Users – Use the solution daily.
4. IT – Manages systems, infrastructure and access.
5. Security and Legal – Approves data usage and evaluates risks.
6. Finance – Evaluates costs and ROI.

## 2. Discovery Interview

Remember these four questions:

1. Walk me through your day.
2. What takes the most time?
3. What happens when it goes wrong?
4. How do you measure success today?

## 3. Workflow Mapping

Identify four important patterns:

1. Slow steps.
2. Repeated steps.
3. Error-prone steps.
4. Handoffs.

## 4. AI Use Case Selection

Remember the four Value vs Feasibility categories:

1. High Value + Easy – Start Here.
2. High Value + Difficult – Plan Next.
3. Low Value + Easy – Quick Wins Later.
4. Low Value + Difficult – Avoid.

Evaluate every use case using:

- Value.
- Data.
- Risk.
- Speed.

## 5. Data Readiness

Ask five questions:

1. Where does the data live?
2. Can we actually access it?
3. Is it clean?
4. Is it complete?
5. Is it sensitive?

## 6. Success Metrics and Baselines

Remember the QuickCart baseline and pilot targets:

| Metric | Baseline | Target |
|---|---|---|
| Daily Tickets | 8,000 | Not specified |
| Average Handling Time | 12 minutes | 4 minutes |
| Cost Per Ticket | ₹60 | Not specified |
| AI Resolution Rate | 0% | 40% |
| Answer Accuracy | Not tracked | 95%+ |
| Customer Satisfaction | 3.6/5 | 4.0/5 |

## 7. Assumptions and Risks Log

Remember the four columns:

1. Item.
2. Type.
3. Owner.
4. Action.

Remember the four management practices:

1. Write it on day one.
2. Assign an owner.
3. Review it every week.
4. Share it with the customer.

---

# SECTION 4: EXAM PREPARATION – IMPORTANT QUESTIONS

## 1. Multiple Choice Questions (MCQs)

### Q1. Who is responsible for funding the project and defining business success?

A. Champion  
B. Sponsor  
C. End User  
D. IT Team

**Answer: B. Sponsor**

Explanation: The sponsor owns or controls the budget and defines business expectations.

### Q2. Who encourages employees to adopt the AI solution?

A. Finance  
B. Security  
C. Champion  
D. Sponsor

**Answer: C. Champion**

Explanation: A champion is a respected team member who drives adoption.

### Q3. How many key stakeholder categories are discussed in Video 11?

A. Four  
B. Five  
C. Six  
D. Seven

**Answer: C. Six**

### Q4. Which question helps identify hidden manual workarounds?

A. Do you need AI?  
B. Walk me through your day.  
C. Can we start development?  
D. What is your budget?

**Answer: B. Walk me through your day.**

### Q5. Which discovery question helps identify the consequences of process failures?

A. What takes the most time?  
B. Who approves the project?  
C. What happens when it goes wrong?  
D. Where does the data live?

**Answer: C. What happens when it goes wrong?**

### Q6. Which of the following is NOT a good discovery practice?

A. Asking open-ended questions  
B. Talking to real end users  
C. Pitching a solution in the first meeting  
D. Recording exact numbers

**Answer: C. Pitching a solution in the first meeting**

### Q7. How many steps are included in the QuickCart ticket-handling workflow?

A. Three  
B. Four  
C. Five  
D. Six

**Answer: C. Five**

### Q8. Which activity consumes the most time in the QuickCart workflow?

A. Reading the ticket  
B. Finding the order  
C. Checking the courier website  
D. Writing the reply

**Answer: C. Checking the courier website**

Explanation: Checking the courier website takes four minutes.

### Q9. Which of the following is one of the four workflow patterns?

A. Budgeting  
B. Handoffs  
C. Licensing  
D. Recruitment

**Answer: B. Handoffs**

### Q10. Which use case should be prioritized first in the Value vs Feasibility Matrix?

A. High Value + Easy  
B. High Value + Difficult  
C. Low Value + Easy  
D. Low Value + Difficult

**Answer: A. High Value + Easy**

### Q11. Automatic refunds are an example of which category?

A. High Value + Easy  
B. High Value + Difficult  
C. Low Value + Easy  
D. Low Value + Difficult

**Answer: B. High Value + Difficult**

### Q12. Which four factors are used to score an AI use case?

A. Cost, Team, Time, Infrastructure  
B. Value, Data, Risk, Speed  
C. Budget, Security, Hiring, Quality  
D. Data, Coding, Testing, Deployment

**Answer: B. Value, Data, Risk, Speed**

### Q13. How long does QuickCart's IT department require to approve simple read-only database access?

A. One day  
B. One week  
C. Two weeks  
D. One month

**Answer: C. Two weeks**

### Q14. What percentage of QuickCart orders are missing courier tracking information?

A. 1%  
B. 3%  
C. 5%  
D. 10%

**Answer: C. 5%**

### Q15. Which technique can help protect sensitive customer information?

A. Data masking  
B. Data anonymization  
C. Privacy compliance  
D. All of the above

**Answer: D. All of the above**

### Q16. What is QuickCart's current daily support ticket volume?

A. 4,000  
B. 6,000  
C. 8,000  
D. 10,000

**Answer: C. 8,000**

### Q17. What is QuickCart's current average handling time?

A. 4 minutes  
B. 8 minutes  
C. 10 minutes  
D. 12 minutes

**Answer: D. 12 minutes**

### Q18. What is the target percentage of tickets fully answered by AI?

A. 20%  
B. 30%  
C. 40%  
D. 50%

**Answer: C. 40%**

### Q19. What is the target AI answer accuracy?

A. 80%  
B. 90%  
C. 95%+  
D. 100%

**Answer: C. 95%+**

### Q20. How many columns are used in the Assumptions and Risks Log?

A. Two  
B. Three  
C. Four  
D. Five

**Answer: C. Four**

### Q21. Who owns the courier API rate-limit assumption in QuickCart?

A. Neha  
B. Ravi  
C. Arjun  
D. Meera

**Answer: C. Arjun**

### Q22. Who owns the security review risk?

A. Karan  
B. Meera  
C. Ravi  
D. Neha

**Answer: B. Meera**

### Q23. How frequently should the assumptions and risks log be reviewed?

A. Daily  
B. Weekly  
C. Monthly  
D. Only at project completion

**Answer: B. Weekly**

### Q24. What is the golden rule of data readiness?

A. Build the model first.  
B. Always check the data before promising anything.  
C. Start deployment immediately.  
D. Ignore missing data.

**Answer: B. Always check the data before promising anything.**

### Q25. What does the statement "If you have no baseline, you have no proof of improvement" mean?

A. Baselines are unnecessary.  
B. Success cannot be measured without current performance data.  
C. AI always improves performance.  
D. Customer feedback is not required.

**Answer: B. Success cannot be measured without current performance data.**

---

# SECTION 4: QUICK REVISION – IMPORTANT NUMBERS

| Item | Value |
|---|---|
| Stakeholder Categories | 6 |
| QuickCart Support Agents | 120 |
| Discovery Interview Questions | 4 |
| Workflow Steps | 5 |
| Ticket Reading Time | 1 minute |
| Finding Order Time | 3 minutes |
| Checking Courier Time | 4 minutes |
| Checking Policy Time | 2 minutes |
| Writing Reply Time | 2 minutes |
| Total Handling Time | 12 minutes |
| Order Tracking Tickets (Typical Example) | 45% |
| Database Age | 15 years |
| IT Access Approval | 2 weeks |
| Missing Courier Data | 5% |
| Daily Support Tickets | 8,000 |
| Human Cost Per Ticket | ₹60 |
| Current Average Handling Time | 12 minutes |
| AI Resolution Target | 40% |
| Target Handling Time | 4 minutes |
| Target Answer Accuracy | 95%+ |
| Current CSAT | 3.6/5 |
| Target CSAT | 4.0/5 |
| Courier API Rate Limit Assumption | 10 calls/second |
| Assumptions and Risks Log Columns | 4 |

---

# SECTION 4: FINAL REVISION CHECKLIST

Before attempting the FDE exam, make sure you can confidently explain:

- [ ] Why customer discovery must happen before coding.
- [ ] The six key stakeholder categories and their responsibilities.
- [ ] The difference between a sponsor and a champion.
- [ ] The four questions used in a discovery interview.
- [ ] The DOs and DON'Ts of customer discovery.
- [ ] The five steps in QuickCart's ticket-handling workflow.
- [ ] The four patterns to identify in a workflow.
- [ ] The four quadrants of the Value vs Feasibility Matrix.
- [ ] The four factors used to score AI use cases.
- [ ] The five questions used to check data readiness.
- [ ] The difference between data quality and data completeness.
- [ ] QuickCart's baseline metrics and pilot targets.
- [ ] The purpose of an assumptions and risks log.
- [ ] The difference between an assumption and a risk.
- [ ] The four columns of the assumptions and risks log.
- [ ] The four best practices for managing project assumptions and risks.

---

# END OF SECTION 4 – CUSTOMER DISCOVERY

**Videos Covered:** 11–17

**Core Learning:** A successful Forward-Deployed Engineer does not start by writing code. They first understand the stakeholders, discover the actual business problem, map the existing workflow, prioritize valuable AI use cases, validate data readiness, establish measurable success metrics, and proactively manage assumptions and risks.
