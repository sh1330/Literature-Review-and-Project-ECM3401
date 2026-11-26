
# Week 10 Meeting - 24th November 2026

#### Review of Progress
- Literature review and project specification completed and submitted.
- Further research into AI-assisted requirements engineering.
- Preliminary thoughts on experimental methodology.

#### Literature Review Follow-up
- Looked into AI-generated stakeholder personas, requirements engineering and user stories.
- Not convinced that AI is currently reliable enough to independently establish requirements due to ambiguity in natural language and the potential for downstream errors.
- By the time sufficient context has been provided to the AI, the potential efficiency benefits may be diminished.
- AI could still be useful for structuring and documenting human-established requirements.

#### Llechfan Requirements Engineering
An initial stakeholder and use case diagram was shown during the meeting.

Stakeholders identified:
- Warden / Assistant Warden
- Active Volunteers
- Booking Clerks
- General Manager (Admin)
- Volunteer Coordinator
- G.G. Fund Admin

Functionality identified:
- Accommodation availability
- Booking creation and approval
- Room and bed allocation
- Volunteer verification
- Payments and account management
- Key and door access code management
- Arrivals and departures
- Building and maintenance management
- Communications and messaging
- Payment and accommodation statistics
- Potential G.G. Fund functionality

#### Outstanding Requirements Questions
- G.G. Fund application and processing requirements.
- Existing payment methods and whether these need to be retained.

#### Before Next Term Plan
- Requirements engineering and system design.
- Tooling exploration:
    - Technology stack.
    - AI models.
    - Agents and agentic development tools.
    - Single-agent vs multi-agent approaches.
    - Independent code review agent.
    - Technical guardrails.
    - Associated costs.
- Establish the initial agentic workflow.
- Define the core booking system and identify experimental features.
- Begin developing the experimental methodology.

#### Proposed Core Booking System
The core booking system will initially be developed using a flexible AI-assisted approach, producing a barebones MVP.

Potential core functionality:
- Comparable functionality to the existing booking process.
- Basic relational database.
- Administrator-only CRUD operations on bookings.
- Manual room allocations.
- Manual emailing of booking details.
- Manual key and access code management.

Both experimental approaches will receive an identical starting codebase.

#### Preliminary Experimental Methodology

##### Approaches
- Structured approach:
    - Defined development stages.
    - Human approval checkpoints.
    - Technical guardrails.
    - Testing procedures.
    - Code review.
- Less constrained approach:
    - Greater agent autonomy.
    - Fewer workflow restrictions.
    - Less formal human oversight.
    - Same baseline environmental security.

##### Experimental Task Suite
- Establish a suite of features to be implemented by both approaches.
- Select features of varying complexity.
- Keep experimental tasks independent wherever possible.
- Each trial should begin from an identical, fixed codebase.

##### Controlled Variables
- AI model and version.
- Initial codebase.
- Development environment.
- Task requirements.
- Available computational resources.
- Final evaluation criteria.

##### Evaluation Metrics
- Functional correctness
- Requirements fulfilment
- Code complexity
- Process adherence
- Guardrail effectiveness
- Human intervention
- Code review effectiveness
- Development efficiency

##### Further Experimental Considerations
- Establish independent tests and acceptance criteria.
- Conduct repeated trials where feasible.
- Determine how many experimental features and repetitions would be sufficient.
- Record unsuccessful as well as successful trials.

#### Actions
- Digitise the initial stakeholder and use case diagram.
- Document stakeholder responsibilities and permissions.
- Produce a preliminary booking lifecycle.
- Identify outstanding requirements questions.
- Begin formal requirements engineering.
- Begin tooling exploration.
- Update README and weekly plan.
- Commit progress to the repository.
