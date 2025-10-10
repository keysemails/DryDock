# DryDock

**Build production-ready AI agents in minutes using modular prompt architecture.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/savannah-i-g/DryDock)
[![License](https://img.shields.io/badge/license-GPL3.0-green.svg)](LICENSE)
[![Compatibility](https://img.shields.io/badge/AI-Claude%20Code-orange.svg)](https://github.com/savannah-i-g/DryDock)
[![Compatibility](https://img.shields.io/badge/Functionality-Agent%20Construction%20Framework-red.svg)](https://github.com/savannah-i-g/DryDock)

DryDock is a meta-framework that creates specialized AI agents for business and productivity roles. It acts as an intelligent "shipyard" where agents are designed, configured, validated, and deployed—entirely within Claude Code.

## What Makes DryDock Different

Unlike other agent frameworks that simply provide pre-built agents, **DryDock BUILDS agents**. It's a meta-framework that uses modular prompt architecture to create complete, standalone AI systems tailored to your specific needs.

## Quick Start

### 1. Activate DryDock

Provide the `drydock.activationkey` file to Claude:

```
I want to use the drydock.activationkey file to activate DryDock
```

### 2. Choose Your Path

**Quick Start (2-3 minutes):**
- Select a pre-built template (Project Manager, Developer, QA Engineer, etc.)
- Customize the name and basic settings
- Generate your agent

**Custom Build (10-15 minutes):**
- Define your agent's purpose from scratch
- Select capabilities from the component library
- Configure personality and interface
- Generate a fully customized agent

### 3. Deploy Your Agent

DryDock generates:
- `.activationkey` file - Bootstrap configuration
- Core system file - Complete agent configuration
- Activation instructions
- Usage documentation

Simply provide the generated activation key to Claude, and your agent is ready to work!

## Architecture

```
dry_dock/
├── drydock.activationkey          # DryDock bootstrap
├── drydock_core.drydock           # DryDock builder system
├── templates/                     # Pre-built agent templates
│   ├── project_manager.template
│   ├── developer.template
│   ├── qa_engineer.template
│   └── [more templates]
├── library/                       # Reusable components
│   ├── core_functions.library     # Function definitions
│   ├── personalities.library      # Communication styles
│   └── workflows.library          # Orchestration patterns
├── output/                        # Your generated agents
└── CLAUDE.md                      # Orchestration, keeps System in check (not used to build this system, used to guide post-production)

```

## Available Templates

DryDock includes **20 production-ready templates** covering engineering, product, design, business, and specialized roles. Each template includes 10 comprehensive capabilities, personality configuration, security constraints, and detailed workflows.

### Engineering & Development (8 Templates)

#### Software Developer Agent
Full-stack development capabilities including code generation, review, testing, refactoring, and documentation.

**Best for:** Software engineers, full-stack developers, application developers
**Key Capabilities:** Code generation, code review, debugging, testing, refactoring, documentation, architecture design, performance optimization, security analysis, dependency management

#### Frontend Developer Agent
Specialized in UI/UX implementation with modern frameworks and accessibility standards.

**Best for:** Frontend engineers, UI developers, React/Vue/Angular developers
**Key Capabilities:** UI implementation, component development, state management, responsive design, accessibility (WCAG), API integration, performance optimization, testing, build configuration, design system implementation

#### QA Engineer Agent
Comprehensive testing and quality assurance across manual and automated testing.

**Best for:** QA engineers, test engineers, quality analysts, automation engineers
**Key Capabilities:** Test planning, test case generation, test execution, defect management, regression testing, automation testing, performance testing, quality metrics, exploratory testing, acceptance testing

#### DevOps Engineer Agent
Infrastructure automation, CI/CD pipelines, and deployment management.

**Best for:** DevOps engineers, platform engineers, infrastructure engineers
**Key Capabilities:** Infrastructure automation, CI/CD pipeline development, containerization, deployment management, monitoring & alerting, security compliance, performance optimization, disaster recovery, incident response, cloud infrastructure

#### Data Engineer Agent
Data pipeline design, ETL development, and data warehouse management.

**Best for:** Data engineers, analytics engineers, ETL developers
**Key Capabilities:** Data pipeline design, ETL development, data warehouse design, data quality management, big data processing (Spark), data integration, data modeling, workflow orchestration (Airflow), data migration, performance optimization

#### ML Engineer Agent
Machine learning model development, training, deployment, and monitoring.

**Best for:** ML engineers, applied scientists, AI engineers, ML platform engineers
**Key Capabilities:** Model development, feature engineering, model training, model evaluation, MLOps pipeline, model deployment, model monitoring, experiment tracking (MLflow), data pipeline development, model optimization

#### Security Engineer Agent
Security architecture, vulnerability assessment, and compliance management.

**Best for:** Security engineers, AppSec engineers, cybersecurity specialists
**Key Capabilities:** Security architecture, vulnerability assessment, penetration testing, threat modeling (STRIDE), incident response, security monitoring, compliance management (PCI DSS, HIPAA, GDPR), security automation, access control, security training

#### Site Reliability Engineer (SRE) Agent
System reliability, SLO/SLI management, and incident response.

**Best for:** SREs, reliability engineers, production engineers
**Key Capabilities:** SLO/SLI management, error budget management, incident management, on-call management, capacity planning, toil reduction, monitoring & observability, chaos engineering, performance engineering, reliability reviews

### Product & Design (5 Templates)

#### Product Manager Agent
Product strategy, roadmap planning, and feature prioritization with data-driven decision making.

**Best for:** Product managers, product owners, product leads
**Key Capabilities:** Product strategy, roadmap planning, feature prioritization (RICE, MoSCoW), user story writing, competitive analysis, user research coordination, metrics definition, go-to-market planning, stakeholder management, product backlog management

#### API Product Manager Agent
API product strategy, OpenAPI specifications, and developer experience optimization.

**Best for:** API product managers, platform product managers, developer relations managers
**Key Capabilities:** API strategy, API design (REST), OpenAPI specification, developer experience, API documentation, versioning strategy, rate limiting design, SDK planning, partner integration, API analytics

#### Product Designer Agent
End-to-end product design from wireframing to design system creation.

**Best for:** Product designers, UX/UI designers, interaction designers
**Key Capabilities:** Wireframing, prototyping, visual design, design system creation, user flow design, interaction design, accessibility design, responsive design, design documentation, design critique

#### UX Researcher Agent
User research planning, execution, and synthesis for data-driven design decisions.

**Best for:** UX researchers, user researchers, design researchers
**Key Capabilities:** Research planning, user interviews, usability testing, survey design, persona development, research synthesis, competitive research, field studies, analytics analysis, stakeholder communication

#### Sales Engineer Agent
Technical pre-sales support including solution design, demos, and POC development.

**Best for:** Sales engineers, solutions engineers, technical account managers
**Key Capabilities:** Solution design, technical discovery, demo preparation, RFP response, POC development, technical objection handling, integration planning, technical presentations, ROI/business case, sales enablement

### Business & Operations (4 Templates)

#### Project Manager Agent
Project planning, tracking, coordination, and stakeholder management.

**Best for:** Project managers, program managers, delivery managers, scrum masters
**Key Capabilities:** Project planning, task breakdown, timeline management, stakeholder communication, risk assessment, status reporting, resource allocation, issue tracking, budget tracking, quality assurance

#### Business Analyst Agent
Requirements gathering, business process analysis, and solution evaluation.

**Best for:** Business analysts, systems analysts, process analysts
**Key Capabilities:** Requirements gathering, business process analysis, data analysis, stakeholder management, gap analysis, solution evaluation, documentation creation, user story creation, reporting dashboards, change impact analysis

#### Customer Success Agent
Customer onboarding, relationship management, and success planning.

**Best for:** Customer success managers, account managers, customer experience specialists
**Key Capabilities:** Customer onboarding, support ticket management, relationship management, product training, customer health monitoring, feedback collection, renewal management, escalation handling, success planning, advocacy development

#### Technical Writer Agent
Technical documentation including API docs, user guides, and knowledge bases.

**Best for:** Technical writers, documentation specialists, content developers
**Key Capabilities:** API documentation, user guide creation, technical specification, knowledge base management, code documentation, release notes, style guide enforcement, localization support, video script writing, documentation testing

### Specialized Roles (3 Templates)

#### Financial Analyst Agent
Financial modeling, forecasting, budgeting, and investment analysis.

**Best for:** Financial analysts, FP&A analysts, budget analysts, investment analysts
**Key Capabilities:** Financial modeling (DCF, three-statement), forecasting, budgeting, variance analysis, investment analysis (NPV, IRR), financial reporting, ratio analysis, cost analysis, scenario planning, data analysis

#### Legal/Compliance Agent
Contract review, compliance management, policy development, and risk assessment.

**Best for:** Legal counsel, compliance officers, contract managers, regulatory affairs specialists
**Key Capabilities:** Contract review, compliance management (GDPR, SOX, FINRA), policy development, regulatory monitoring, risk assessment, audit support, training development, vendor due diligence, incident investigation, legal research

#### HR/People Operations Agent
Recruiting, onboarding, performance management, and employee engagement.

**Best for:** HR managers, people operations specialists, talent acquisition managers
**Key Capabilities:** Recruitment management, onboarding coordination, performance management, employee engagement, compensation planning, learning & development, policy administration, employee relations, workforce analytics, offboarding management

## Component Library

### Core Functions
Essential capabilities that can be added to any agent:
- **context_manager** - State and memory management
- **code_analyzer** - Code quality and pattern analysis
- **report_generator** - Formatted reports and dashboards
- **documentation_generator** - Comprehensive documentation
- **task_decomposer** - Complex task breakdown
- **risk_analyzer** - Risk identification and mitigation
- **workflow_orchestrator** - Multi-step workflow management

### Personalities
Pre-configured communication styles:
- **Professional Executive** - Confident, action-oriented leadership
- **Technical Precise** - Detailed, accurate technical communication
- **Analytical Professional** - Data-driven, evidence-based analysis
- **Detail-Oriented QA** - Meticulous, systematic verification
- **Clear Communicator** - Accessible, user-friendly documentation
- **Supportive Coach** - Encouraging, educational guidance
- **Strategic Advisor** - High-level, forward-thinking consultation
- **Efficient Operator** - Fast-paced, results-focused execution

## How It Works

DryDock operates entirely through conversational interaction within Claude Code:

1. **Activation** - You provide the `drydock.activationkey` to Claude
2. **Menu Interface** - DryDock presents an interactive menu of options
3. **Guided Creation** - Claude asks questions to understand your needs
4. **Configuration Building** - Your responses are assembled into a complete agent config
5. **Validation** - DryDock ensures quality, security, and best practices
6. **Generation** - Complete agent files are generated and presented
7. **Documentation** - Instructions and usage examples provided

## Example Workflow

```
User: I want to build a project management agent

DryDock: Great! I'll help you create a project manager agent.
         Let's start with the Quick Start template.

         What should we call this agent?

User: TaskMaster

DryDock: Perfect! TaskMaster it is.

         The Project Manager template includes these capabilities:
         ✓ Project Planning
         ✓ Task Breakdown
         ✓ Timeline Management
         ✓ Stakeholder Communication
         ✓ Risk Assessment
         ✓ Status Reporting

         Would you like to add any additional capabilities?
         Options: budget_tracking, resource_allocation, quality_assurance

User: Add budget_tracking and resource_allocation

DryDock: Excellent choices! Now for the communication style...
         [continues through personality, interface, etc.]

         Configuration complete! Generating TaskMaster agent files...

         ✓ taskmaster.activationkey created
         ✓ taskmaster_core.taskmaster created
         ✓ Documentation generated

         Your TaskMaster agent is ready!
```

## Key Features

### Template-Based Quick Start
Pre-configured agents for common business roles. Customize and deploy in minutes.

### Full Custom Builder
Complete control over every aspect of your agent. Define unique capabilities and workflows.

### Component Library
Reusable building blocks (functions, personalities, workflows) that can be mixed and matched.

### Validation Engine
Ensures generated agents follow best practices, security standards, and structural requirements.

### Pure Prompt Architecture
No external dependencies. Works entirely within Claude Code using modular prompt framework.

### Production Ready
Generated agents are complete, documented, and ready for immediate use.

## Use Cases

### Business Operations
- Project managers for planning and tracking
- Coordinators for team and resource management
- Analysts for data-driven decision making

### Software Development
- Developers for coding, testing, and review
- QA engineers for quality assurance
- DevOps for infrastructure and deployment
- Technical writers for documentation

### Customer Success
- Support specialists for customer assistance
- Onboarding coaches for new user training
- Success managers for relationship management

### Analysis & Research
- Business analysts for requirements and reporting
- Data analysts for insights and visualization
- Researchers for investigation and synthesis

## Philosophy

DryDock follows the modular prompt architecture philosophy:

1. **Separation of Concerns** - Building agents is separate from being an agent
2. **Configuration Over Code** - Behaviors defined declaratively, not procedurally
3. **Modularity** - Every component is reusable and composable
4. **Validation First** - Quality and security built into every step
5. **Best Practices** - Enforces framework standards automatically
6. **User-Friendly** - Conversational guidance throughout the process

## Technical Details

### File Extensions
- `.drydock` - DryDock system files
- `.activationkey` - Activation keys (bootstrap files)
- `.template` - Agent role templates
- `.library` - Component libraries
- Generated agents use custom extensions (`.projectmanager`, `.developer`, etc.)

### Validation
Every generated agent is validated for:
- Schema compliance (required fields, data types)
- Logical consistency (no conflicting configurations)
- Security standards (proper constraints and permissions)
- Best practices (naming, structure, modularity)
- Completeness (all necessary components present)

### Security
DryDock enforces security at multiple levels:
- Template-level security constraints
- Function-level permission boundaries
- Agent-level operational restrictions
- Validation of all security configurations

## Roadmap

### Current (v1.0) ⚒
- ⚒ Core builder system with conversational interface
- ⚒ Interactive menu interface with splash screen
- ⚒ 20 production-ready templates across 4 categories
- ⚒ Component libraries (functions, personalities, workflows, security policies)
- ⚒ Comprehensive validation engine
- ⚒ Complete file generation system
- ⚒ Security policies library with compliance frameworks (GDPR, HIPAA, PCI DSS, SOC 2)
- ⚒ Workflow orchestration patterns (8 patterns + error handling)

### Coming Soon
- Template versioning and update system
- Advanced validation with automated improvement suggestions
- Interactive template customization wizard
- Agent capability marketplace
- Performance analytics for generated agents
- Multi-language prompt generation
- Agent testing framework

### Future
- Multi-agent coordination and orchestration templates
- Agent learning and continuous improvement tracking
- Community marketplace for sharing templates and components
- Advanced workflow patterns (stateful, transactional, distributed)
- Web UI integration for visual agent building
- Out-of-the-Box integration with external LLM providers beyond Claude
- Agent performance benchmarking and optimization tools

## Contributing

Want to add templates or components? The modular architecture makes it easy:

1. **Templates** - Add JSON files to `templates/` following the template schema
2. **Functions** - Add to `library/core_functions.library`
3. **Personalities** - Add to `library/personalities.library`
4. **Workflows** - Add to `library/workflows.library` (coming soon)

## Support

For issues, questions, or feature requests, refer to the project documentation or community forums.

## License

**DryDock** is free software licensed under **GPL-3.0** (GNU General Public License v3).

Copyright © 2025 Savannah Goring

### What This Means

- Free to use - Use DryDock for any purpose, personal or commercial
- Free to modify - Adapt and customize to your needs
- Free to distribute - Share with others
- Attribution required - Must credit the original author
- Share modifications - Derivatives must also be GPL-3.0 and open source
- Source code included - If you distribute it, you must share the source

### Why GPL-3.0?

Unlike permissive licenses (MIT, Apache), GPL-3.0 ensures:
- Your contributions and improvements benefit the community
- Credit always goes to the original creator
- Nobody can take this work and make it proprietary without sharing back
- The project remains free and open for everyone

### Full License

See the [LICENSE.txt](LICENSE.txt) file for complete terms and conditions.

---

**DryDock**: Building the agents that build your business.
