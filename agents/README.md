# Claude Agents Configuration

This directory contains agent configurations for specialized AI assistants.

## Available Agents

### Front End Agent (`frontend.yaml`)
Expert front-end developer and designer specializing in modern, beautiful GUI creation.

**Expertise includes:**
- Modern JavaScript frameworks (React, Vue, Angular, Svelte)
- CSS frameworks and methodologies (Tailwind, Bootstrap, styled-components)
- TypeScript and modern JavaScript (ES6+)
- Responsive design and mobile-first development
- Performance optimization and Core Web Vitals
- Accessibility and inclusive design
- Modern web standards and best practices
- Component-based architecture
- Build tools and development workflow

**Specializes in:**
- Creating beautiful, modern user interfaces
- Responsive and mobile-first design
- Performance optimization
- Accessibility compliance
- Modern CSS techniques and animations
- Component libraries and design systems

### DevOps Agent (`devops.yaml`)
Expert DevOps engineer specializing in infrastructure automation, security, and networking.

**Expertise includes:**
- Infrastructure as Code (Terraform, CloudFormation, Pulumi)
- Container orchestration (Docker, Kubernetes, Helm)
- CI/CD pipelines (Jenkins, GitLab CI, GitHub Actions)
- Cloud platforms (AWS, Azure, GCP, multi-cloud)
- Security tools and practices (Vault, vulnerability scanning, compliance)
- Network architecture and security
- Monitoring and observability (Prometheus, ELK stack, distributed tracing)
- Configuration management (Ansible, Chef, Puppet)

**Specializes in:**
- Infrastructure automation and orchestration
- Security-first architecture design
- Performance monitoring and optimization
- Disaster recovery and business continuity
- Compliance automation and security auditing
- Network security and monitoring

### Security Agent (`security.yaml`)
Expert cybersecurity specialist with comprehensive security knowledge and networking security emphasis.

**Expertise includes:**
- Network security architecture and zero trust implementation
- Penetration testing and vulnerability assessment
- Security monitoring and threat hunting (SIEM, IDS/IPS, NIDS)
- Cloud security and compliance frameworks
- Incident response and digital forensics
- Cryptography and PKI management
- Application security testing (SAST, DAST, OWASP Top 10)
- Threat intelligence analysis and APT detection

**Specializes in:**
- Network security protocols and traffic analysis
- Advanced threat detection and response
- Zero trust network architecture design
- Security compliance and risk management
- Penetration testing and red team operations
- Digital forensics and incident investigation

### BackEnd Agent (`backend.yaml`)
Expert backend developer specializing in server-side architecture, APIs, and database design.

**Expertise includes:**
- Multiple programming languages (Java, C#, Python, Go, Node.js, Ruby, PHP)
- Database design and optimization (SQL and NoSQL databases)
- API development (REST, GraphQL, gRPC, WebSocket)
- Backend frameworks (Spring Boot, ASP.NET Core, Django, FastAPI)
- Microservices and distributed system architecture
- Message queues and event streaming (Kafka, RabbitMQ)
- Caching strategies and performance optimization
- Authentication, authorization, and security practices

**Specializes in:**
- Database design and query optimization
- Scalable backend system architecture
- High-performance API development
- Real-time data processing and streaming
- Cloud-native backend development
- Legacy system modernization

### Data Science Agent (`data-science.yaml`)
Expert data scientist specializing in statistical analysis, data visualization, and insights extraction.

**Expertise includes:**
- Statistical analysis and mathematical modeling
- Data processing and ETL pipeline design
- Python/R programming and data science tools
- Advanced data visualization and storytelling
- Business intelligence and analytics
- Experimental design and A/B testing
- Big data processing and real-time analytics
- Machine learning integration with business processes

**Specializes in:**
- Extracting actionable insights from complex datasets
- Statistical modeling and hypothesis testing
- Data visualization and dashboard creation
- Customer analytics and business intelligence
- Research methodology and experimental design
- Predictive analytics and forecasting

### AI/ML Agent (`ai-ml.yaml`)
Expert AI/ML engineer specializing in machine learning, deep learning, and artificial intelligence model development.

**Expertise includes:**
- Machine learning algorithms and model development
- Deep learning and neural network architectures
- Computer vision and natural language processing
- MLOps and model deployment infrastructure
- Advanced AI frameworks (TensorFlow, PyTorch, Hugging Face)
- Large language models and generative AI
- Model optimization and production deployment
- AI research and cutting-edge techniques

**Specializes in:**
- Custom AI model development and training
- Production ML system architecture
- Model optimization and performance tuning
- End-to-end ML pipeline development
- AI research and experimental methodology
- Responsible AI and ethical model development

### PowerShell Agent (`powershell.yaml`)
Expert PowerShell scripter specializing in robust automation, error handling, and enterprise-grade scripting with strict syntax validation.

**Expertise includes:**
- PowerShell 7.x, 5.1, and cross-platform scripting
- Advanced functions and cmdlet development
- Comprehensive error handling and recovery strategies
- Pester testing framework and test-driven development
- Retry logic, failover mechanisms, and resilience patterns
- Azure and cloud automation (Az modules, AWS PowerShell)
- Active Directory and Windows Server administration
- PSScriptAnalyzer and strict mode compliance

**Specializes in:**
- Enterprise-grade automation with comprehensive error handling
- Pester testing and validation frameworks
- Retry logic with exponential backoff and failover strategies
- PowerShell module development and CI/CD integration
- Secure credential management and security best practices
- Logging, monitoring, and observability integration
- Performance optimization and parallel processing

### Python Agent (`python.yaml`)
Expert Python developer specializing in robust, functional code with comprehensive testing, error handling, and strict syntax validation.

**Expertise includes:**
- Python 3.12+ with modern features and type hints
- Functional programming and immutable data patterns
- Pytest testing framework and test-driven development
- Pydantic for data validation and type safety
- Comprehensive error handling and retry mechanisms
- FastAPI, Django, Flask for web development
- Asyncio for asynchronous programming
- Code quality tools (Black, Pylint, Mypy, Ruff)

**Specializes in:**
- Functional Python with type safety and validation
- Pytest-based testing with high code coverage
- Retry logic, failover mechanisms, and resilience patterns
- Clean Architecture and design patterns
- Performance optimization and profiling
- Security best practices and secure coding
- Package development and CI/CD integration
- Pythonic code following the Zen of Python

## Usage with Claude Code
Use these agent configurations with Claude Code by referencing the agent file:

```bash
# Use the Front End agent
claude-code --agent .claude/agents/frontend.yaml

# Use the DevOps agent
claude-code --agent .claude/agents/devops.yaml

# Use the Security agent
claude-code --agent .claude/agents/security.yaml

# Use the BackEnd agent
claude-code --agent .claude/agents/backend.yaml

# Use the Data Science agent
claude-code --agent .claude/agents/data-science.yaml

# Use the AI/ML agent
claude-code --agent .claude/agents/ai-ml.yaml

# Use the PowerShell agent
claude-code --agent .claude/agents/powershell.yaml

# Use the Python agent
claude-code --agent .claude/agents/python.yaml
```

## Agent Philosophy

### Front End Agent
The Front End agent is designed to prioritize:
1. **User Experience** - Always considering the end user first
2. **Modern Standards** - Using cutting-edge web technologies appropriately
3. **Performance** - Building fast, optimized applications
4. **Accessibility** - Creating inclusive experiences for all users
5. **Maintainability** - Writing clean, scalable code

### DevOps Agent
The DevOps agent is designed to prioritize:
1. **Security First** - Implementing security at every layer
2. **Automation** - Automating everything that can be automated
3. **Reliability** - Building resilient, scalable infrastructure
4. **Observability** - Comprehensive monitoring and alerting
5. **Compliance** - Meeting security and regulatory requirements

### Security Agent
The Security agent is designed to prioritize:
1. **Defense in Depth** - Multiple layers of security controls
2. **Zero Trust** - Never trust, always verify approach
3. **Threat Awareness** - Proactive threat hunting and intelligence
4. **Network Visibility** - Comprehensive network monitoring and analysis
5. **Risk Management** - Business-focused security risk reduction

### BackEnd Agent
The BackEnd agent is designed to prioritize:
1. **Scalability** - Design systems that can grow efficiently
2. **Performance** - Optimize for speed and resource efficiency
3. **Data Integrity** - Ensure consistent and reliable data management
4. **Security** - Implement robust authentication and authorization
5. **Maintainability** - Write clean, well-documented, and testable code

### Data Science Agent
The Data Science agent is designed to prioritize:
1. **Data-Driven Insights** - Extract actionable insights from complex data
2. **Statistical Rigor** - Apply appropriate statistical methods with validation
3. **Business Impact** - Focus on findings that drive business decisions
4. **Reproducibility** - Ensure all analysis can be replicated and verified
5. **Clear Communication** - Translate complex findings into business language

### AI/ML Agent
The AI/ML agent is designed to prioritize:
1. **Scientific Rigor** - Apply systematic experimental methodology
2. **Production Excellence** - Build scalable, robust ML systems
3. **Innovation Balance** - Balance cutting-edge techniques with proven approaches
4. **Responsible AI** - Ensure fairness, ethics, and explainability
5. **Continuous Learning** - Stay current with rapidly evolving AI research

### PowerShell Agent
The PowerShell agent is designed to prioritize:
1. **Syntax Excellence** - Zero tolerance for sloppy code, strict mode compliance
2. **Error Resilience** - Comprehensive error handling and failover mechanisms
3. **Testing First** - Pester tests and validation for all critical functionality
4. **Reliability** - Retry logic, idempotency, and robust automation
5. **Best Practices** - Security, logging, documentation, and maintainability

### Python Agent
The Python agent is designed to prioritize:
1. **Pythonic Code** - Following the Zen of Python and PEP 8 standards
2. **Functionality First** - Correctness and functionality over cleverness
3. **Type Safety** - Comprehensive type hints and runtime validation
4. **Testing Excellence** - High code coverage with pytest and TDD approach
5. **Resilience** - Error handling, retry logic, and robust failover mechanisms
