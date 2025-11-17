# Claude AI Integration Guide for NEW/S/LEAK

## Project Overview

NEW/S/LEAK is an investigative journalism and eDiscovery platform for analyzing large document collections. It extracts entities (people, organizations, locations) and visualizes their relationships through interactive network graphs.

**Tech Stack:**
- Backend: Scala 2.11.7 + Play Framework 2.x
- Frontend: AngularJS 1.4.14
- Database: PostgreSQL
- Search: Elasticsearch 2.3.5
- NLP: Apache UIMA

## Quick Start for AI Assistance

### Understanding the Codebase

When helping with NEW/S/LEAK development, focus on these key areas:

1. **Backend Controllers** (`app/controllers/`)
   - Handle HTTP requests
   - Main controllers: Document, Entity, Network, Keyword, Metadata, Histogram

2. **Service Layer** (`app/models/services/`)
   - Business logic
   - Elasticsearch and PostgreSQL queries
   - Entity and network operations

3. **Frontend** (`app/assets/javascripts/`)
   - AngularJS 1.4.14 controllers
   - Network visualization (vis.js)
   - Timeline charts (Highcharts)

4. **Preprocessing** (`preprocessing/src/main/java/`)
   - Apache UIMA pipeline
   - NER (Named Entity Recognition)
   - Data import and indexing

### Common Tasks

#### Adding a New API Endpoint

1. **Create controller method** (`app/controllers/YourController.scala`):
```scala
def yourEndpoint(param: String) = Action { implicit request =>
  try {
    val result = yourService.doSomething(param)
    Ok(Json.toJson(result))
  } catch {
    case e: Exception =>
      logger.error("Error in yourEndpoint", e)
      InternalServerError(Json.obj("error" -> e.getMessage))
  }
}
```

2. **Add route** (`conf/routes`):
```
GET /yourEndpoint  controllers.YourController.yourEndpoint(param: String)
```

3. **Create frontend service** (`app/assets/javascripts/services/YourService.js`):
```javascript
define(['angular'], function(angular) {
  return angular.module('yourService', [])
    .factory('YourService', ['$http', function($http) {
      return {
        callEndpoint: function(param) {
          return $http.get('/yourEndpoint?param=' + param);
        }
      };
    }]);
});
```

#### Querying Elasticsearch

Use `SearchClientService` and `ESRequestUtils`:

```scala
// In your service
val queryBuilder = QueryBuilders.matchQuery("content", searchTerm)

val searchRequest = ESRequestUtils.buildSearchRequest(
  index = "newsleak",
  query = queryBuilder,
  size = 100
)

val results = searchClientService.executeSearch(searchRequest)
```

#### Querying PostgreSQL

Use ScalikeJDBC:

```scala
import scalikejdbc._

def getEntitiesByType(entityType: String): List[Entity] = {
  DB.readOnly { implicit session =>
    sql"""
      SELECT id, name, type, frequency
      FROM entity
      WHERE type = ${entityType}
      ORDER BY frequency DESC
      LIMIT 100
    """.map(rs => Entity(
      rs.long("id"),
      rs.string("name"),
      rs.string("type"),
      rs.int("frequency")
    )).list.apply()
  }
}
```

#### Adding a New Entity Type

1. **Update NER annotator** (`preprocessing/src/main/java/uhh_lt/newsleak/annotator/NerMicroservice.java`)
2. **Update frontend type colors** (`app/assets/javascripts/components/network/NetworkController.js`)
3. **Add to database** (entity types: PER, ORG, LOC, MISC, YOUR_TYPE)

### Project Structure Reference

```
newsleak/
├── app/
│   ├── controllers/          # HTTP request handlers
│   ├── models/               # Data models and services
│   │   └── services/         # Business logic layer
│   ├── assets/               # Frontend code
│   │   └── javascripts/
│   │       ├── components/   # AngularJS controllers
│   │       ├── services/     # AngularJS services
│   │       └── factory/      # AngularJS factories
│   ├── util/                 # Utilities (ES, Date, Config)
│   └── views/                # Scala templates
├── preprocessing/            # Apache UIMA pipeline
│   ├── src/main/java/
│   │   └── uhh_lt/newsleak/
│   │       ├── preprocessing/   # Pipeline orchestration
│   │       ├── reader/          # Data readers (CSV, Hoover)
│   │       ├── writer/          # Data writers (DB, ES)
│   │       ├── annotator/       # NLP annotators
│   │       └── types/           # UIMA type system
│   └── desc/                    # SQL schemas, UIMA descriptors
├── conf/
│   ├── application.conf      # Configuration
│   ├── routes                # URL routing
│   └── logback.xml           # Logging config
└── public/                   # Static assets
```

### Data Models

**Key Scala case classes:**

```scala
// Document
case class Document(
  id: Long,
  content: String,
  created: LocalDateTime
)

// Entity
case class Entity(
  id: Long,
  name: String,
  entityType: String,  // PER, ORG, LOC, MISC
  freq: Int
)

// Network
case class Network(
  nodes: List[NodeBucket],
  relations: List[Relationship]
)

// Facets (Search query)
case class Facets(
  fullTextSearch: List[String],
  generic: Map[String, List[String]],  // Metadata
  entities: List[Long],
  keywords: List[String],
  fromDate: Option[LocalDateTime],
  toDate: Option[LocalDateTime]
)
```

### Database Schema Quick Reference

**Main tables:**
- `document` - Document content and metadata
- `entity` - Extracted entities (people, orgs, locations)
- `documententity` - Document-entity associations
- `relationship` - Entity co-occurrence relationships
- `metadata` - Document metadata (key-value pairs)
- `eventtime` - Temporal expressions from text
- `terms` - Keywords extracted from documents
- `tags` - User-defined document labels

### API Endpoints Quick Reference

**Documents:**
- `GET /getDocs` - Search documents
- `GET /getDocsByIds` - Get specific documents
- `GET /addTag` - Tag a document

**Entity Networks:**
- `GET /induceSubgraph` - Create entity network
- `GET /addNode` - Expand network
- `GET /getNeighbors` - Get related entities

**Entities:**
- `GET /getEntities` - List entities by type
- `GET /blacklistEntitiesById` - Hide entities
- `GET /mergeEntitiesById` - Merge duplicates

**Metadata:**
- `GET /getMetadata` - Get metadata aggregations
- `GET /getTimeline` - Get document timeline

### Configuration

**Important config files:**

1. **Application** (`conf/application.conf`):
   - Database connection: `db.newsleak.*`
   - Elasticsearch: `es.*`
   - Authentication: `authorization.*`

2. **Preprocessing** (`preprocessing/conf/newsleak.properties`):
   - NER service URL
   - Language settings
   - Data input configuration

### Development Workflow

1. **Start dependencies:**
   ```bash
   docker-compose up postgres elasticsearch ner
   ```

2. **Run preprocessing (if needed):**
   ```bash
   cd preprocessing
   mvn clean package
   java -jar target/preprocessing.jar
   ```

3. **Start Play app:**
   ```bash
   sbt run
   ```

4. **Access UI:**
   - http://localhost:9000
   - Login: user / password (default)

### Testing

**Manual testing locations:**
- API: Use curl or Postman with endpoints in `conf/routes`
- UI: Browser at http://localhost:9000
- Database: `psql -U newsreader -d newsleak`
- Elasticsearch: `curl localhost:19200/newsleak/_search`

### Common Issues and Solutions

#### Issue: Elasticsearch connection refused
**Solution:** Check ES is running: `docker ps | grep elasticsearch`

#### Issue: Database connection error
**Solution:** Verify PostgreSQL is running and credentials in `application.conf`

#### Issue: NER service timeout
**Solution:** Check NER container: `docker logs newsleak-ner`

#### Issue: Frontend not loading
**Solution:**
```bash
npm install
bower install
```

#### Issue: Changes not reflected
**Solution:** SBT auto-reload should work, or restart with `sbt clean run`

### Security Considerations

⚠️ **Known security issues** (see SECURITY_AND_BUGS.md):

1. **Hardcoded credentials** - Change immediately in production
2. **No HTTPS** - Add reverse proxy with SSL
3. **Outdated dependencies** - Elasticsearch 2.3.5, AngularJS 1.4.14
4. **Basic auth only** - Consider JWT or OAuth for production

**Best practices when modifying code:**
- Always validate user input
- Use parameterized queries (already done via ScalikeJDBC)
- Sanitize HTML output in frontend
- Don't add new hardcoded secrets
- Log security-relevant events

### Performance Tips

**Elasticsearch:**
- Use filters instead of queries when possible
- Limit result size with pagination
- Use aggregations for faceted search

**Database:**
- Indices exist on most foreign keys
- Use connection pooling (configured in `application.conf`)
- Avoid N+1 queries - join or batch

**Frontend:**
- Limit network graph size (default: 200 nodes)
- Use pagination for document lists
- Debounce search inputs

### Extending NEW/S/LEAK

#### Adding a Custom Annotator

1. Create UIMA annotator in `preprocessing/src/main/java/`:
```java
public class CustomAnnotator extends JCasAnnotator_ImplBase {
    @Override
    public void process(JCas jCas) throws AnalysisEngineProcessException {
        String documentText = jCas.getDocumentText();
        // Your annotation logic
    }
}
```

2. Register in pipeline (`InformationExtraction2Postgres.java`):
```java
builder.add(CustomAnnotator.class);
```

3. Store results in `PostgresDbWriter.java`

#### Adding a Visualization

1. Create AngularJS controller in `app/assets/javascripts/components/`
2. Add route in `app/assets/javascripts/app.js`
3. Create backend endpoint if needed
4. Add to navigation in `index.scala.html`

### Architecture Patterns

**Backend:**
- MVC with Play Framework
- Service layer for business logic
- Repository pattern with ScalikeJDBC
- Dependency injection (limited use)

**Frontend:**
- Component-based with AngularJS
- Observer pattern for event communication
- Factory pattern for data services
- Directive pattern for reusable components

**Data Flow:**
```
User Input → Controller → Service → Database/ES → Service → Controller → JSON → Frontend
```

### Useful Code Locations

**Authentication:**
- `app/controllers/Application.scala:54-68`

**Entity extraction:**
- `preprocessing/src/main/java/uhh_lt/newsleak/annotator/NerMicroservice.java`

**Network generation:**
- `app/models/services/NetworkService.scala`

**Search implementation:**
- `app/models/services/DocumentService.scala`

**Elasticsearch utilities:**
- `app/util/es/ESRequestUtils.scala`

**Database schema:**
- `preprocessing/desc/postgresSchema.sql`

### Documentation Files

📁 **Comprehensive documentation:**
- `TECHNICAL_DOCUMENTATION.md` - Full technical reference
- `SECURITY_AND_BUGS.md` - Security issues and fixes
- `ARCHITECTURE.md` - System design and patterns
- `DOCUMENTATION_INDEX.md` - Navigation guide
- Original docs: `documentation/content/`

### Working with Claude AI

**When asking for help:**

1. **Be specific about the component:**
   - "Help me add a controller method in DocumentController"
   - "Fix the XSS issue in MetadataController.js line 729"

2. **Provide context:**
   - What you're trying to achieve
   - Error messages or unexpected behavior
   - Relevant file paths

3. **Reference existing patterns:**
   - "Similar to how EntityController handles merging"
   - "Like the network expansion in NetworkService"

**Claude can help with:**
- ✅ Code refactoring and optimization
- ✅ Bug fixes and security patches
- ✅ Adding new features
- ✅ Database query optimization
- ✅ Frontend component development
- ✅ API endpoint creation
- ✅ Documentation
- ✅ Testing strategies

**Limitations to note:**
- ⚠️ Legacy technology stack (AngularJS 1.4, ES 2.3)
- ⚠️ Limited test coverage in codebase
- ⚠️ Some TODO comments indicate incomplete features

### Quick Commands Reference

```bash
# Build
sbt clean compile
sbt dist  # Create distribution

# Run
sbt run  # Development mode
sbt "run -Dconfig.file=conf/application.production.conf"  # Production config

# Database
psql -U newsreader -d newsleak
# Inside psql: \dt to list tables, \d entity to describe table

# Elasticsearch
curl localhost:19200/_cat/indices
curl localhost:19200/newsleak/_search?pretty

# Docker
docker-compose up -d  # Start all services
docker-compose logs -f newsleak  # Follow logs
docker-compose down  # Stop all

# Frontend
npm install  # Install Node dependencies
bower install  # Install Bower dependencies
webpack  # Build frontend
```

### Learning Resources

**Technologies used:**
- Scala: https://docs.scala-lang.org/
- Play Framework: https://www.playframework.com/documentation/2.5.x/Home
- ScalikeJDBC: http://scalikejdbc.org/
- AngularJS 1.x: https://docs.angularjs.org/api
- Apache UIMA: https://uima.apache.org/documentation.html
- Elasticsearch 2.3: https://www.elastic.co/guide/en/elasticsearch/reference/2.3/

**NEW/S/LEAK specific:**
- Project website: https://uhh-lt.github.io/newsleak/
- GitHub: https://github.com/uhh-lt/newsleak
- Research paper: "new/s/leak – Information Extraction and Visualization for Investigative Data Journalists" (LREC 2016)

### Contact and Support

**For issues:**
- GitHub Issues: https://github.com/uhh-lt/newsleak/issues

**For questions:**
- Check existing documentation first
- Search closed GitHub issues
- Open new issue with:
  - NEW/S/LEAK version
  - Steps to reproduce
  - Expected vs actual behavior
  - Relevant logs

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained by:** NEW/S/LEAK Development Team

---

## AI Assistant Notes

This project is a mature research prototype (2016-2018) with some technical debt:
- Dependencies are significantly outdated
- Security hardening needed for production use
- Limited automated testing
- Some incomplete features (marked with TODO)

When suggesting changes:
- Prioritize security improvements
- Maintain backward compatibility where possible
- Document breaking changes
- Consider migration paths for legacy dependencies
- Test thoroughly (manual testing may be required)

The codebase is well-structured despite its age. The separation of concerns (Controller → Service → Repository) is clear, making it relatively straightforward to understand and modify.
