# NEW/S/LEAK - Documentation Index

## Overview

This index provides a comprehensive guide to all documentation available for the NEW/S/LEAK project. Documentation is organized by topic and intended audience.

**Last Updated:** 2025-11-17
**Documentation Version:** 1.0

---

## Quick Start

### For New Users
1. Start with **[Project Overview](#project-overview)** to understand what NEW/S/LEAK does
2. Read **[Installation Guide](documentation/content/install.md)** to set up the system
3. Explore the **[User Interface Guide](#user-interface-documentation)** (in original docs)

### For Developers
1. Read **[claude.md](claude.md)** for AI-assisted development guide
2. Study **[ARCHITECTURE.md](ARCHITECTURE.md)** for system design
3. Review **[TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)** for implementation details
4. Check **[Development Setup](documentation/content/devsetup.md)** for local environment

### For System Administrators
1. Review **[Installation Guide](documentation/content/install.md)** for deployment
2. Study **[SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md)** for security hardening
3. Check **[Docker Configuration](#docker-deployment)** sections

### For Security Auditors
1. Start with **[SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md)** for identified vulnerabilities
2. Review **[Security Architecture](ARCHITECTURE.md#security-architecture)** section
3. Check **[Patches](#patches-and-fixes)** section for proposed fixes

---

## Documentation Files

### Core Documentation

#### 📘 [claude.md](claude.md)
**Audience:** Developers, AI assistants
**Size:** ~450 lines
**Purpose:** Quick reference guide for AI-assisted development

**Contents:**
- Project overview and tech stack
- Common development tasks
- Code examples and patterns
- API endpoint reference
- Configuration guide
- Troubleshooting tips
- Development workflow

**When to use:**
- Starting development on NEW/S/LEAK
- Working with Claude AI or similar tools
- Need quick code examples
- Looking up API endpoints

---

#### 📗 [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md)
**Audience:** Developers, technical architects
**Size:** ~1,600 lines
**Purpose:** Comprehensive technical reference

**Contents:**
1. **Project Overview**
   - Purpose and functionality
   - Background and collaboration
   - License information

2. **Architecture Overview**
   - Technology stack (backend, frontend, deployment)
   - System components
   - Component interaction diagrams

3. **Core Features**
   - Full-text search
   - Entity extraction and management
   - Network visualization
   - Keyword analysis
   - Temporal analysis
   - Metadata filtering
   - Document tagging

4. **Data Flow**
   - Document import pipeline
   - Query processing flow
   - Database interactions

5. **Database Schema**
   - Core tables (document, entity, relationship, etc.)
   - Database indices
   - Table relationships

6. **API Endpoints**
   - Document operations
   - Network operations
   - Entity management
   - Keyword networks
   - Metadata and timeline APIs

7. **Configuration**
   - Application configuration
   - Preprocessing configuration
   - Docker configuration

8. **Preprocessing Pipeline**
   - Apache UIMA architecture
   - Two-stage pipeline
   - NER microservice
   - CSV input format

9. **Frontend Architecture**
   - AngularJS application structure
   - Controllers
   - Services and factories
   - Visualization components

10. **Deployment**
    - Docker configuration
    - Docker Compose setup
    - Startup scripts

11. **Development Setup**
    - Requirements
    - Local development steps
    - Building Docker images

12. **Performance Considerations**
    - Elasticsearch tuning
    - Database optimization
    - Frontend performance

13. **Security Considerations**
    - Authentication
    - Database security
    - Elasticsearch security
    - Input validation

14. **Monitoring and Logging**
    - Application logging
    - Health checks
    - Performance metrics

15. **Troubleshooting**
    - Common issues and solutions
    - Debug mode

16. **Extending NEW/S/LEAK**
    - Adding custom annotators
    - Adding custom entity types
    - Adding custom visualizations

17. **References**
    - Documentation links
    - Technology links
    - Research papers

**When to use:**
- Comprehensive technical reference
- Understanding system architecture
- API integration
- Performance tuning
- Extending functionality

---

#### 📕 [SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md)
**Audience:** Security engineers, developers, system administrators
**Size:** ~1,400 lines
**Purpose:** Security vulnerability analysis and bug documentation

**Contents:**
1. **Executive Summary**
   - Critical findings overview
   - Severity breakdown

2. **Security Vulnerabilities**
   - **HIGH SEVERITY (2)**
     - Hardcoded credentials in configuration
     - Weak basic authentication without HTTPS
   - **MEDIUM SEVERITY (3)**
     - No CORS configuration
     - Potential XSS in frontend
     - Elasticsearch cluster port exposure
   - **LOW SEVERITY (2)**
     - Database user permissions
     - Secret key exposure in version control

3. **Code Quality Issues**
   - Inconsistent error handling
   - Code duplication
   - Deprecated AngularJS version
   - Hardcoded magic numbers
   - Missing input validation
   - Incomplete documentation
   - Type safety issues

4. **Potential Bugs**
   - Missing NER service error handling
   - Character encoding issues
   - MD5 hash collisions
   - Outdated Elasticsearch version
   - Outdated Play Framework
   - Joda-Time deprecation

5. **Dependency Vulnerabilities**
   - Critical dependencies table
   - Update priority recommendations

6. **Testing Recommendations**
   - Security testing approaches
   - Automated scanning setup

7. **Summary and Action Plan**
   - Immediate actions (Week 1)
   - Short-term (Month 1)
   - Medium-term (Quarter 1)
   - Long-term (Year 1)

**When to use:**
- Security audit
- Production deployment planning
- Vulnerability assessment
- Prioritizing technical debt
- Planning upgrades

---

#### 📙 [ARCHITECTURE.md](ARCHITECTURE.md)
**Audience:** Software architects, senior developers, technical leads
**Size:** ~1,800 lines
**Purpose:** Detailed system architecture documentation

**Contents:**
1. **Executive Summary**
   - Architecture style
   - Deployment model
   - Data processing approach

2. **System Context**
   - Purpose and scope
   - Stakeholders
   - External systems

3. **High-Level Architecture**
   - Architectural style (Layered MVC)
   - Component overview
   - Layer descriptions

4. **Detailed Component Architecture**
   - **Backend (Scala/Play)**
     - Controller layer
     - Service layer
     - Data model layer
     - Data access layer
   - **Frontend (AngularJS)**
     - Module structure
     - Component architecture
     - Visualization components
   - **Preprocessing Pipeline (Apache UIMA)**
     - Pipeline architecture
     - UIMA component structure
     - Code examples

5. **Data Architecture**
   - Database schema design
   - Entity-relationship diagrams
   - Key tables
   - Elasticsearch index structure
   - Query patterns

6. **Communication Patterns**
   - Request-response flow
   - Data synchronization
   - PostgreSQL ↔ Elasticsearch sync

7. **Deployment Architecture**
   - Container architecture
   - Deployment configurations
   - Development vs Production

8. **Security Architecture**
   - Authentication flow
   - Data security
   - Security issues

9. **Performance Architecture**
   - Scalability considerations
   - Horizontal scaling potential
   - Caching strategy
   - Query optimization

10. **Technology Decisions and Trade-offs**
    - Why Scala + Play Framework?
    - Why Elasticsearch + PostgreSQL?
    - Why AngularJS 1.x?
    - Why Apache UIMA?

11. **Future Architecture Considerations**
    - Modernization roadmap
    - Frontend migration
    - Dependency updates
    - API layer improvements
    - Microservices decomposition
    - Cloud native approach

**When to use:**
- Understanding system design
- Making architectural decisions
- Planning migrations or upgrades
- Onboarding senior developers
- Discussing trade-offs

---

#### 🇩🇪 [NEWSLEAK_ARTIKEL_DEUTSCH.md](NEWSLEAK_ARTIKEL_DEUTSCH.md)
**Audience:** German-speaking users, researchers, journalists
**Size:** ~2,000 words (German language)
**Purpose:** Comprehensive German-language article about the project

**Contents:**
- Project introduction and purpose
- Historical background
- Technical architecture
- Key features and capabilities
- Use cases for investigative journalism
- Implementation details
- Benefits and limitations
- Future perspectives

**When to use:**
- German-language presentations
- Academic papers in German
- Outreach to German-speaking journalists
- Grant applications in German

---

### Original Documentation

#### 📄 [README.md](README.md)
**Audience:** General audience
**Size:** ~8 lines
**Purpose:** Basic project overview

**Contents:**
- Project name
- Link to project website

**When to use:**
- First impression of the project
- Finding the project website

---

#### 📂 [documentation/content/](documentation/content/)
**Audience:** Users, administrators, developers
**Format:** Markdown (Hugo static site)
**Purpose:** Original project documentation

**Files:**

##### [documentation/content/about.md](documentation/content/about.md)
- Project overview
- Collaboration partners
- Funding information
- Timeline (2016-2018)

##### [documentation/content/install.md](documentation/content/install.md)
- System requirements (8GB RAM, 3GB disk)
- Docker installation
- Hoover integration
- Configuration steps
- Data import process
- Security recommendations

##### [documentation/content/devsetup.md](documentation/content/devsetup.md)
- Development environment setup
- Git clone instructions
- Docker dev environment
- Database configuration
- UI compilation
- Debugging tips
- Publishing Docker images

**When to use:**
- Setting up NEW/S/LEAK for first time
- Development environment setup
- Understanding project history

---

## Documentation by Topic

### Installation and Deployment

| Document | Section | Audience |
|----------|---------|----------|
| [install.md](documentation/content/install.md) | Complete guide | Administrators |
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Deployment section | Developers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Deployment Architecture | Architects |
| [Dockerfile](Dockerfile) | Container definition | DevOps |

### Development

| Document | Section | Audience |
|----------|---------|----------|
| [claude.md](claude.md) | Complete guide | Developers |
| [devsetup.md](documentation/content/devsetup.md) | Complete guide | Developers |
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Development Setup | Developers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Component Architecture | Senior Developers |

### API Reference

| Document | Section | Audience |
|----------|---------|----------|
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | API Endpoints | API Consumers |
| [claude.md](claude.md) | API Quick Reference | Developers |
| [conf/routes](conf/routes) | Route definitions | Developers |

### Database

| Document | Section | Audience |
|----------|---------|----------|
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Database Schema | DBAs, Developers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Data Architecture | Architects |
| [preprocessing/desc/postgresSchema.sql](preprocessing/desc/postgresSchema.sql) | SQL schema | DBAs |

### Security

| Document | Section | Audience |
|----------|---------|----------|
| [SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md) | Complete guide | Security Engineers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Security Architecture | Architects |
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Security Considerations | Administrators |

### Architecture

| Document | Section | Audience |
|----------|---------|----------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Complete guide | Architects |
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Architecture Overview | Developers |

### Preprocessing Pipeline

| Document | Section | Audience |
|----------|---------|----------|
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Preprocessing Pipeline | Data Engineers |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Pipeline Architecture | Architects |
| [preprocessing/conf/newsleak.properties](preprocessing/conf/newsleak.properties) | Configuration | Operators |

### Frontend

| Document | Section | Audience |
|----------|---------|----------|
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Frontend Architecture | Frontend Devs |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Frontend Components | Architects |

### Configuration

| Document | Section | Audience |
|----------|---------|----------|
| [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md) | Configuration | Administrators |
| [conf/application.conf](conf/application.conf) | Application config | Developers |
| [preprocessing/conf/newsleak.properties](preprocessing/conf/newsleak.properties) | Pipeline config | Data Engineers |

---

## Code Documentation

### Scala/Play Backend

| Location | Description |
|----------|-------------|
| `app/controllers/*.scala` | HTTP request handlers (7 controllers) |
| `app/models/services/*.scala` | Business logic layer (8 services) |
| `app/models/*.scala` | Data models (case classes) |
| `app/util/*.scala` | Utilities (ES, Date, Config) |
| `app/views/*.scala.html` | Scala templates |

**Documentation Style:** Scaladoc comments (partial coverage)

### Java Preprocessing

| Location | Description |
|----------|-------------|
| `preprocessing/src/main/java/uhh_lt/newsleak/preprocessing/` | Pipeline orchestration |
| `preprocessing/src/main/java/uhh_lt/newsleak/reader/` | Data readers |
| `preprocessing/src/main/java/uhh_lt/newsleak/writer/` | Data writers |
| `preprocessing/src/main/java/uhh_lt/newsleak/annotator/` | NLP annotators |

**Documentation Style:** Javadoc comments (partial coverage)

### JavaScript Frontend

| Location | Description |
|----------|-------------|
| `app/assets/javascripts/components/` | AngularJS controllers (5 main) |
| `app/assets/javascripts/services/` | AngularJS services |
| `app/assets/javascripts/factory/` | AngularJS factories |
| `app/assets/javascripts/directives/` | Custom directives |

**Documentation Style:** Inline comments (minimal)

---

## Configuration Files

### Application Configuration

| File | Purpose | Documentation |
|------|---------|---------------|
| `conf/application.conf` | Main app config | [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md#configuration) |
| `conf/application.production.conf` | Production overrides | - |
| `conf/routes` | URL routing | [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md#api-endpoints) |
| `conf/logback.xml` | Logging configuration | - |

### Preprocessing Configuration

| File | Purpose | Documentation |
|------|---------|---------------|
| `preprocessing/conf/newsleak.properties` | Pipeline config | [TECHNICAL_DOCUMENTATION.md](TECHNICAL_DOCUMENTATION.md#preprocessing-configuration) |
| `preprocessing/conf/newsleak_dev.properties` | Dev overrides | - |

### Build Configuration

| File | Purpose | Documentation |
|------|---------|---------------|
| `build.sbt` | Scala build config | [devsetup.md](documentation/content/devsetup.md) |
| `preprocessing/pom.xml` | Maven config | - |
| `bower.json` | Frontend dependencies | - |
| `package.json` | NPM dependencies | - |

### Docker Configuration

| File | Purpose | Documentation |
|------|---------|---------------|
| `Dockerfile` | Container definition | [ARCHITECTURE.md](ARCHITECTURE.md#container-architecture) |
| `docker-compose.yml` | Multi-container setup | - |
| `newsleak-start.sh` | Startup script | - |

---

## Patches and Fixes

### Security Patches

**Location:** `SECURITY_PATCHES.md` (to be created from SECURITY_AND_BUGS.md recommendations)

**Planned patches:**
1. HTTPS enforcement patch
2. Input validation layer
3. CORS/CSRF protection
4. XSS sanitization fixes
5. NER service timeout handling
6. Environment-based configuration

**Status:** Documented in [SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md)

---

## External Resources

### Project Resources

- **Project Website:** https://uhh-lt.github.io/newsleak/
- **GitHub Repository:** https://github.com/uhh-lt/newsleak
- **Issues Tracker:** https://github.com/uhh-lt/newsleak/issues

### Technology Documentation

- **Scala:** https://docs.scala-lang.org/
- **Play Framework 2.5:** https://www.playframework.com/documentation/2.5.x/
- **ScalikeJDBC:** http://scalikejdbc.org/
- **AngularJS 1.x:** https://docs.angularjs.org/api
- **Apache UIMA:** https://uima.apache.org/documentation.html
- **Elasticsearch 2.3:** https://www.elastic.co/guide/en/elasticsearch/reference/2.3/
- **PostgreSQL:** https://www.postgresql.org/docs/
- **vis.js:** https://visjs.org/
- **Highcharts:** https://www.highcharts.com/

### Research Publications

- Yimam et al. (2016): "new/s/leak – Information Extraction and Visualization for Investigative Data Journalists"
- Conference: Language Resources and Evaluation Conference (LREC)

---

## Documentation Roadmap

### Completed (2025-11-17)

- ✅ Technical documentation
- ✅ Security analysis
- ✅ Architecture documentation
- ✅ Claude AI integration guide
- ✅ German article
- ✅ Documentation index

### Recommended Additions

- ⬜ User manual (end-user focused)
- ⬜ API documentation (OpenAPI/Swagger spec)
- ⬜ Video tutorials
- ⬜ Migration guide (AngularJS → React/Angular)
- ⬜ Deployment playbooks (Ansible/Terraform)
- ⬜ Monitoring setup guide
- ⬜ Backup and recovery procedures
- ⬜ Performance tuning guide
- ⬜ Multi-language documentation
- ⬜ Contributing guidelines

---

## Documentation Maintenance

### Update Frequency

- **claude.md:** Update when adding major features
- **TECHNICAL_DOCUMENTATION.md:** Update with API changes
- **SECURITY_AND_BUGS.md:** Update as issues are discovered/fixed
- **ARCHITECTURE.md:** Update with architectural changes
- **DOCUMENTATION_INDEX.md:** Update when adding new docs

### Version Control

All documentation is version controlled in Git with:
- Clear commit messages
- Version numbers in document headers
- Last updated dates

### Review Process

Documentation should be reviewed:
- Before major releases
- When onboarding new developers
- After security audits
- Quarterly for accuracy

---

## Getting Help

### For Technical Questions

1. Check this documentation index
2. Search the relevant documentation file
3. Review code comments and examples
4. Check GitHub issues: https://github.com/uhh-lt/newsleak/issues
5. Open a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Relevant logs

### For Security Issues

1. Review [SECURITY_AND_BUGS.md](SECURITY_AND_BUGS.md)
2. Check if issue is already documented
3. For new security issues, contact maintainers directly (do not open public issue)

### For Contribution

1. Read [devsetup.md](documentation/content/devsetup.md)
2. Review [ARCHITECTURE.md](ARCHITECTURE.md)
3. Follow existing code patterns
4. Update relevant documentation
5. Submit pull request

---

## Document Conventions

### File Naming

- `UPPERCASE.md` - Core documentation (technical, security, architecture)
- `lowercase.md` - Auxiliary documentation (setup, guides)
- `camelCase.md` - Language-specific articles

### Section Numbering

- Core docs use numbered sections (1, 1.1, 1.1.1)
- Guides use headers without numbers
- Index uses hierarchical bullets

### Code Examples

- Scala: Code blocks with `scala` syntax highlighting
- JavaScript: Code blocks with `javascript` syntax highlighting
- SQL: Code blocks with `sql` syntax highlighting
- Shell: Code blocks with `bash` syntax highlighting

### Cross-References

- Internal: `[Link Text](FILE.md#section)`
- External: `[Link Text](https://url)`
- Code: `file/path:line_number`

---

**Index Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained By:** NEW/S/LEAK Development Team

**Total Documentation Size:** ~8,000+ lines across 9 primary documents
