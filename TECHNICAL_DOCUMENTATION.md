# NEW/S/LEAK - Technical Documentation

## Project Overview

NEW/S/LEAK is an open-source software tool for investigative data-driven journalism and eDiscovery. It enables journalists and investigators to explore large textual datasets by extracting and visualizing entities (people, organizations, locations) and their relationships within document collections.

**Repository:** https://github.com/uhh-lt/newsleak
**License:** GNU Affero General Public License v3
**Funding:** Volkswagen Foundation (2016-2018)
**Collaboration:** Hamburg University, TU Darmstadt, Der Spiegel

## Architecture Overview

### Technology Stack

#### Backend
- **Framework:** Scala 2.11.7 with Play Framework 2.x
- **Build System:** SBT (Scala Build Tool)
- **Database:** PostgreSQL (relational storage)
- **Search Engine:** Elasticsearch 2.3.5
- **NLP Framework:** Apache UIMA 2.10.2
- **ORM:** ScalikeJDBC 2.5.0

#### Frontend
- **Framework:** AngularJS 1.4.14
- **Module Loading:** RequireJS 2.3.2
- **UI Components:** Angular Material 1.1.8, Bootstrap 3.3.6
- **Visualization:** vis.js 4.17.0 (graphs), Highcharts 4.2.7 (timelines)
- **Build Tools:** Webpack, Bower, NPM

#### Deployment
- **Containerization:** Docker with docker-compose
- **Base Image:** OpenJDK 11.0.2-jdk-slim-stretch
- **Default Port:** 9000

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Web Browser (UI)                          │
│              AngularJS 1.4.14 Application                    │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/JSON
┌────────────────────▼────────────────────────────────────────┐
│              Play Framework 2.x (Scala)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Controllers  │  │   Services   │  │    Models    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────┬───────────────────────────────────────┬────────────┘
         │                                       │
┌────────▼────────────┐              ┌──────────▼──────────┐
│   PostgreSQL DB     │              │  Elasticsearch      │
│  - Entities         │              │  - Full-text search │
│  - Relationships    │              │  - Aggregations     │
│  - Metadata         │              │  - Document index   │
│  - Tags             │              │                     │
└─────────────────────┘              └─────────────────────┘
         ▲
         │
┌────────┴────────────────────────────────────────────────────┐
│           Preprocessing Pipeline (Apache UIMA)               │
│  ┌────────────┐  ┌─────────────┐  ┌──────────────┐        │
│  │   Readers  │→ │  Annotators │→ │   Writers    │        │
│  │ (CSV/JSON) │  │ (NER, Time) │  │ (DB/ES)      │        │
│  └────────────┘  └─────────────┘  └──────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

## Core Features

### 1. Full-Text Search
- Query documents by content with highlighting
- Phrase searching and wildcard support
- Elasticsearch-powered with advanced query syntax

**Implementation:** `app/models/services/DocumentService.scala:539`

### 2. Entity Extraction and Management
- **Automatic extraction:** Person, Organization, Location, Miscellaneous
- **Manual operations:** Create, edit, merge, blacklist entities
- **Frequency ranking:** Entities sorted by document frequency

**Key Files:**
- Backend: `app/controllers/EntityController.scala:247`
- Frontend: `app/assets/javascripts/components/network/NetworkController.js:849`

### 3. Entity Co-Occurrence Networks
- Visual network graphs using vis.js force-directed layout
- Interactive node expansion and filtering
- Relationship strength based on co-occurrence frequency

**Implementation:** `app/models/services/NetworkService.scala:268`

### 4. Keyword Analysis
- Automatic keyword extraction from documents
- Keyword co-occurrence networks
- Keyword-entity cross-linking

**Implementation:** `app/models/services/KeywordNetworkService.scala:426`

### 5. Temporal Analysis
- Document creation date filtering and visualization
- Temporal expression extraction (dates mentioned in text)
- Multi-level timeline aggregation (day/month/year)

**Implementation:**
- Backend: `app/models/services/TimelineService.scala:258`
- Frontend: `app/assets/javascripts/components/histogram/HistogramController.js:475`

### 6. Metadata Filtering
- Multi-faceted search by metadata fields
- Dynamic metadata aggregation
- Type-aware metadata handling

**Implementation:** `app/controllers/MetadataController.scala:120`

### 7. Document Tagging
- User-defined document labels
- Tag-based document retrieval
- Persistent tag storage in PostgreSQL

**Implementation:** `app/models/services/DocumentService.scala` (tagging methods)

## Data Flow

### Document Import Pipeline

```
1. Input Data (CSV or Hoover)
   ↓
2. Data Reader
   - NewsleakCsvStreamReader.java
   - HooverElasticsearchReader.java
   ↓
3. Language Detection
   - LanguageDetector.java
   ↓
4. Text Processing
   - SegmenterICU.java (sentence segmentation)
   - SentenceCleaner.java (normalization)
   ↓
5. NLP Annotation
   - NerMicroservice.java (entity recognition)
   - HeidelTimeOpenNLP.java (temporal extraction)
   - KeytermExtractor.java (keyword extraction)
   - DictionaryExtractor.java (custom dictionaries)
   ↓
6. Database Writing
   - PostgresDbWriter.java
   - Writes entities, relationships, metadata
   ↓
7. Elasticsearch Indexing
   - Postgres2ElasticsearchIndexer.java
   - Creates searchable document index
```

### Query Processing Flow

```
1. User Interaction (AngularJS UI)
   ↓
2. HTTP Request to Play Framework
   ↓
3. Controller Layer
   - Parse parameters
   - Build Facets object (search query)
   ↓
4. Service Layer
   - SearchClientService → Elasticsearch queries
   - EntityService → Database queries
   - NetworkService → Relationship calculation
   ↓
5. Data Aggregation
   - Elasticsearch results
   - PostgreSQL joins
   - Relationship frequency calculation
   ↓
6. JSON Response
   ↓
7. Frontend Rendering
   - Update scope variables
   - Render visualizations (graphs, timelines)
   - Display documents with highlighting
```

## Database Schema

### Core Tables

#### document
Primary document storage with content and creation date.

```sql
CREATE TABLE document (
  id BIGSERIAL PRIMARY KEY,
  content TEXT,
  created TIMESTAMP
);
```

#### entity
Named entities extracted from documents.

```sql
CREATE TABLE entity (
  id BIGSERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  type VARCHAR(255),
  frequency INTEGER,
  isblacklisted BOOLEAN DEFAULT FALSE
);
```

**Entity Types:**
- `PER` - Person
- `ORG` - Organization
- `LOC` - Location
- `MISC` - Miscellaneous

#### documententity
Document-entity associations with frequency.

```sql
CREATE TABLE documententity (
  docid BIGINT REFERENCES document(id),
  entityid BIGINT REFERENCES entity(id),
  frequency INTEGER,
  PRIMARY KEY (docid, entityid)
);
```

#### relationship
Entity co-occurrence relationships.

```sql
CREATE TABLE relationship (
  id BIGSERIAL PRIMARY KEY,
  entity1 BIGINT REFERENCES entity(id),
  entity2 BIGINT REFERENCES entity(id),
  frequency INTEGER,
  sig DOUBLE PRECISION
);
```

#### metadata
Key-value metadata for documents.

```sql
CREATE TABLE metadata (
  id BIGSERIAL PRIMARY KEY,
  docid BIGINT REFERENCES document(id),
  key VARCHAR(255),
  value TEXT,
  type VARCHAR(255)
);
```

#### eventtime
Temporal expressions extracted from document text.

```sql
CREATE TABLE eventtime (
  id BIGSERIAL PRIMARY KEY,
  docid BIGINT REFERENCES document(id),
  beginoffset INTEGER,
  endoffset INTEGER,
  timex TEXT,
  type VARCHAR(255),
  timexvalue TEXT
);
```

#### tags & labels
User-defined document labels.

```sql
CREATE TABLE labels (
  id BIGSERIAL PRIMARY KEY,
  label VARCHAR(255) UNIQUE
);

CREATE TABLE tags (
  id BIGSERIAL PRIMARY KEY,
  documentid BIGINT REFERENCES document(id),
  labelid BIGINT REFERENCES labels(id)
);
```

### Database Indices

Critical indices for performance (from `postgresIndices.sql:22`):

```sql
-- Entity lookups
CREATE INDEX "Entity_Id_idx" ON entity(id);
CREATE INDEX "Entity_Name_idx" ON entity(name);
CREATE INDEX "Entity_Type_idx" ON entity(type);

-- Document-entity associations
CREATE INDEX "documententity_docid_entityid_idx"
  ON documententity(docid, entityid);

-- Relationship queries
CREATE INDEX "relationship_entity1_entity2_idx"
  ON relationship(entity1, entity2);

-- Metadata searches
CREATE INDEX "Metadata_Docid_idx" ON metadata(docid);
CREATE INDEX "Metadata_Key_idx" ON metadata(key);
CREATE INDEX "Metadata_Value_md5_idx" ON metadata USING btree(md5(value));

-- Temporal queries
CREATE INDEX "eventtime_docid_idx" ON eventtime(docid);
CREATE INDEX "eventtime_timexvalue_idx" ON eventtime(timexvalue);
```

## API Endpoints

### Document Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/getDocs` | GET | Search documents by facets (full-text, metadata, entities) |
| `/getDocsByIds` | GET | Retrieve specific documents by ID list |
| `/getDocsByLabel` | GET | Get documents with specific tag label |
| `/getKeywordsById` | GET | Get keywords in a document |
| `/getEntitiesTypeByDoc` | GET | Get entities of specific type in document |

**Parameters for `/getDocs`:**
- `fullTextSearch` - Full-text query string
- `entities` - Entity ID filter (comma-separated)
- `keywords` - Keyword filter (comma-separated)
- `fromDate`, `toDate` - Creation date range
- `genericFilter` - Metadata filters (JSON)
- `offset`, `size` - Pagination

### Network Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/induceSubgraph` | GET | Create entity network from search facets |
| `/addNode` | GET | Add neighbors to existing network |
| `/getNeighbors` | GET | Get entities co-occurring with given entity |
| `/getNeighborCounts` | GET | Count neighbors by entity type |
| `/getEdgeKeywords` | GET | Get keywords associated with entity relationship |

### Entity Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/getEntities` | GET | List entities by type |
| `/blacklistEntitiesById` | GET | Hide entities from results |
| `/mergeEntitiesById` | GET | Merge duplicate entities |
| `/changeEntityNameById` | GET | Rename entity |
| `/changeEntityTypeById` | GET | Change entity classification |
| `/undoBlacklistingByIds` | GET | Restore hidden entities |
| `/undoMergeByIds` | GET | Undo entity merges |
| `/whitelistEntity` | GET | Manually add entity to database |

### Keyword Network Operations

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/induceSubgraphKeyword` | GET | Create keyword co-occurrence network |
| `/addNodeKeyword` | GET | Expand keyword network |
| `/blacklistKeywordByKeyTerm` | GET | Hide keyword from results |
| `/mergeKeywords` | GET | Merge duplicate keywords |
| `/setTagKeywordRelation` | GET | Associate keywords with document tags |

### Metadata & Timeline

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/getMetadata` | GET | Aggregate metadata values with counts |
| `/getMetadataTypes` | GET | Get available metadata keys |
| `/getSpecificMetadata` | GET | Get values for specific metadata key |
| `/getTimeline` | GET | Document creation date histogram |
| `/getTimeExprTimeline` | GET | Timeline of mentioned dates (temporal expressions) |
| `/getTimelineLOD` | GET | Available time aggregation levels (day/month/year) |

### Application Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serve main application UI |
| `/getDatasets` | GET | List available document collections |
| `/changeDataset` | GET | Switch active collection |
| `/assets/javascripts/jsroutes.js` | GET | Generate JavaScript route helpers |

## Configuration

### Application Configuration

**File:** `conf/application.conf`

```hocon
# Authorization
authorization.enabled = true
authorization.login = "user"
authorization.password = "password"

# Elasticsearch Configuration
es.clustername = "elasticsearch"
es.address = "localhost"
es.port = 19300
es.indices = [newsleak, newsleak2, newsleak3, newsleak4, newsleak5]
es.index.default = "newsleak"

# PostgreSQL Configuration (per collection)
db.newsleak.driver = "org.postgresql.Driver"
db.newsleak.url = "jdbc:postgresql://localhost:15432/newsleak"
db.newsleak.username = "newsreader"
db.newsleak.password = "newsreader"

# Excluded metadata types (per collection)
es.newsleak.excludeTypes = [Link, Filename, Path, Content-type, ...]
```

### Preprocessing Configuration

**File:** `preprocessing/conf/newsleak.properties`

```properties
# Language Processing
processlanguages = eng, deu
defaultlanguage = eng
paragraphsasdocuments = false
threads = 4

# NER Service
nerserviceurl = http://newsleak-ner:5001
dictionaryfiles = fck.all, deu:fck.deu, eng:fck.eng

# Data Input
datareader = hoover
datadirectory = /etc/settings/data
documentfile = document_example.csv
metadatafile = metadata_example.csv

# Hoover Integration
hooverindex = testcollection
hooverurl = http://search-es:9200

# Database
dburl = newsleak-postgres:5432
dbname = newsleak
dbuser = newsreader
dbpass = newsreader

# Elasticsearch
esindex = newsleak
esurl = newsleak-elasticsearch
```

## Preprocessing Pipeline

### Apache UIMA Architecture

The preprocessing pipeline is implemented using Apache UIMA (Unstructured Information Management Architecture), a framework for processing unstructured content.

**Entry Point:** `preprocessing/src/main/java/uhh_lt/newsleak/preprocessing/CreateCollection.java:36`

### Two-Stage Pipeline

#### Stage 1: Information Extraction to PostgreSQL

**Class:** `InformationExtraction2Postgres.java`

**Pipeline Components:**

1. **Data Reader** (CSV or Hoover)
   - `NewsleakCsvStreamReader.java` - Reads CSV files
   - `HooverElasticsearchReader.java` - Reads from Hoover Elasticsearch

2. **Language Detection**
   - `LanguageDetector.java` - Identifies document language
   - Supports multiple languages (configurable)

3. **Text Segmentation**
   - `SegmenterICU.java` - Sentence boundary detection using ICU library

4. **Named Entity Recognition**
   - `NerMicroservice.java` - HTTP-based NER service
   - Uses Polyglot NLP library
   - Extracts: Person (PER), Organization (ORG), Location (LOC)
   - Implements heuristics to reduce false positives

5. **Temporal Expression Extraction**
   - `HeidelTimeOpenNLP.java` - Extracts and normalizes dates/times
   - Time anchoring relative to document creation date

6. **Keyword Extraction**
   - `KeytermExtractor.java` - Identifies important terms
   - Uses lt-keyterms library v0.9.1

7. **Dictionary Matching**
   - `DictionaryExtractor.java` - Custom entity dictionaries
   - Language-specific dictionaries supported

8. **Text Cleaning**
   - `SentenceCleaner.java` - Normalization and cleanup

9. **Database Writing**
   - `PostgresDbWriter.java` - Writes to PostgreSQL
   - Stores entities, relationships, metadata, temporal expressions

#### Stage 2: Elasticsearch Indexing

**Class:** `Postgres2ElasticsearchIndexer.java`

- Reads from PostgreSQL
- Creates Elasticsearch index with mappings
- Enables full-text search and aggregations
- Stores document content with entity and keyword annotations

### NER Microservice

**Location:** `preprocessing/src/main/java/uhh_lt/newsleak/annotator/NerMicroservice.java`

**Architecture:**
- HTTP REST API to external NER service
- Service URL configurable: `nerserviceurl` property
- Request: JSON with text and language
- Response: JSON with entity annotations

**Entity Heuristics:**
- Filters out single-character entities
- Removes entities that are all punctuation
- Normalizes whitespace

### CSV Input Format

**Document CSV** (`document_example.csv`):
```csv
Id,Content,Created
1,"Document text content...",2023-01-15 10:30:00
```

**Metadata CSV** (`metadata_example.csv`):
```csv
DocId,Key,Value
1,Author,"John Doe"
1,Source,"Example Source"
```

## Frontend Architecture

### AngularJS Application Structure

**Main Module:** `app/assets/javascripts/app.js`

**Module Dependencies:**
- `ngMaterial` - Material Design UI components
- `ui.bootstrap` - Bootstrap directives
- `ui.router` - Client-side routing
- `highcharts-ng` - Chart integration
- `ngVis` - vis.js graph integration

### Controllers

#### NetworkController.js (849 lines)
**Purpose:** Entity co-occurrence network visualization

**Key Methods:**
- `induceSubgraphFromFacets()` - Creates initial network from search
- `addNode(nodeId)` - Expands network with neighbors
- `blacklistEntities()` - Hides selected entities
- `mergeEntities()` - Combines duplicate entities
- `getEdgeKeywords()` - Shows relationship keywords

**Visualization:**
- Uses vis.js for force-directed graph layout
- Node colors by entity type (Person, Organization, Location)
- Edge width by relationship frequency
- Interactive drag, zoom, select

#### DocumentController.js (768 lines)
**Purpose:** Document display and rendering

**Key Methods:**
- `getDocs()` - Fetches documents matching facets
- `highlightEntity()` - Highlights entity mentions in text
- `highlightKeyword()` - Highlights keyword occurrences
- `addTag()` - Tags document with label

**Features:**
- Pagination support
- Real-time highlighting
- Tag management
- Entity offset tracking for precise highlighting

#### KeywordNetworkController.js (931 lines)
**Purpose:** Keyword network visualization

**Key Methods:**
- `induceKeywordSubgraphFromFacets()` - Creates keyword network
- `addNodeKeyword()` - Expands with related keywords
- `mergeKeywords()` - Merges duplicate keywords
- `setTagKeywordRelation()` - Associates keywords with tags

#### HistogramController.js (475 lines)
**Purpose:** Timeline visualization

**Key Methods:**
- `getTimeline()` - Fetches creation date histogram
- `getTimeExprTimeline()` - Fetches mentioned dates timeline
- `selectInterval()` - Updates date filter from chart selection

**Visualization:**
- Highcharts column chart
- Draggable time range selection
- Level-of-detail aggregation (day/month/year)

#### MetadataController.js (741 lines)
**Purpose:** Metadata filtering and display

**Key Methods:**
- `getMetadata()` - Aggregates metadata values
- `addFilter()` - Applies metadata filter
- `removeFilter()` - Removes metadata filter

**Features:**
- Dynamic facet rendering
- Multi-value selection
- Metadata type handling (string, date, numeric)

### Services & Factories

#### ObserverService.js
**Purpose:** Event notification system

**Pattern:** Observer pattern for cross-component communication

**Events:**
- `notifyObserver('facetsChanged')` - Search filters updated
- `notifyObserver('networkChanged')` - Network modified
- `notifyObserver('entitySelected')` - Entity selected in UI

#### SourceFactory.js
**Purpose:** Document/source data management

**Methods:**
- Manages current document list
- Tracks selected documents
- Handles pagination state

#### playRoutes.js
**Purpose:** JavaScript route generation

**Implementation:**
- Generated from Scala routes file
- Provides type-safe route URLs in JavaScript
- Example: `jsRoutes.controllers.DocumentController.getDocs()`

### Directives

#### angular-vis.js
**Purpose:** vis.js network graph integration

**Features:**
- Bidirectional data binding with vis.js
- Event handling (click, drag, select)
- Dynamic graph updates

## Deployment

### Docker Configuration

**Dockerfile** (36 lines):

```dockerfile
FROM openjdk:11.0.2-jdk-slim-stretch

# Create non-root user
RUN useradd -ms /bin/bash -u 999 newsleak

# Install dependencies
RUN apt-get update && apt-get install -y wget

# Copy application files
COPY --chown=newsleak:newsleak target/universal/newsleak-*.tgz /
COPY --chown=newsleak:newsleak preprocessing/target/preprocessing.jar /
COPY --chown=newsleak:newsleak preprocessing/conf /etc/settings
COPY --chown=newsleak:newsleak newsleak-start.sh /

USER newsleak

EXPOSE 9000

CMD ["./newsleak-start.sh"]
```

### Docker Compose Setup

Typical multi-container deployment:

```yaml
services:
  newsleak-postgres:
    image: postgres:9.6
    ports:
      - "15432:5432"
    environment:
      POSTGRES_DB: newsleak
      POSTGRES_USER: newsreader
      POSTGRES_PASSWORD: newsreader

  newsleak-elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:2.3.5
    ports:
      - "19200:9200"
      - "19300:9300"

  newsleak-ner:
    image: uhh-lt/newsleak-ner:latest
    ports:
      - "5001:5001"

  newsleak:
    image: uhh-lt/newsleak:latest
    ports:
      - "9000:9000"
    depends_on:
      - newsleak-postgres
      - newsleak-elasticsearch
      - newsleak-ner
```

### Startup Script

**File:** `newsleak-start.sh`

**Functions:**
1. Checks if preprocessing needed (data files present)
2. Runs preprocessing pipeline if needed
3. Starts Play Framework application
4. Optionally runs Hoover integration

## Development Setup

### Requirements

- JDK 11+
- Scala 2.11.7
- SBT 1.x
- Node.js & NPM
- PostgreSQL 9.4+
- Elasticsearch 2.3.5
- Docker & docker-compose (optional)

### Local Development

1. **Clone repository:**
   ```bash
   git clone https://github.com/uhh-lt/newsleak.git
   cd newsleak
   ```

2. **Start dependencies (Docker):**
   ```bash
   docker-compose up postgres elasticsearch ner
   ```

3. **Configure database:**
   - Edit `conf/application.conf`
   - Set PostgreSQL connection details

4. **Install frontend dependencies:**
   ```bash
   npm install
   bower install
   ```

5. **Run preprocessing (if needed):**
   ```bash
   cd preprocessing
   mvn clean package
   java -jar target/preprocessing.jar
   ```

6. **Start Play application:**
   ```bash
   sbt run
   ```

7. **Access application:**
   - URL: http://localhost:9000
   - Default login: user / password

### Building Docker Image

```bash
# Build backend
sbt dist

# Build preprocessing
cd preprocessing
mvn clean package

# Build Docker image
docker build -t newsleak:latest .
```

## Performance Considerations

### Elasticsearch Tuning

**Index Settings:**
- Shard count: Depends on data size (default: 5)
- Replica count: 1 for production, 0 for development
- Refresh interval: 30s for bulk imports, 1s for real-time

**Query Optimization:**
- Use filters instead of queries for exact matches
- Limit result size with pagination
- Use aggregations for faceted search

### Database Optimization

**Index Strategy:**
- Critical indices on foreign keys
- Composite indices for frequently joined columns
- Text indices on entity names and metadata values

**Connection Pooling:**
- ScalikeJDBC connection pool (configured in `application.conf`)
- Recommended: 10-20 connections for moderate load

### Frontend Performance

**Lazy Loading:**
- RequireJS loads modules on demand
- Large dependency libraries loaded asynchronously

**Pagination:**
- Default page size: 50 documents
- Network expansion: 200 neighbors max

**Graph Rendering:**
- vis.js physics stabilization can be slow for large graphs
- Recommendation: Disable physics after initial layout

## Security Considerations

### Authentication

**Current Implementation:**
- Basic HTTP authentication
- Credentials in `application.conf`

**Recommendations:**
- Use environment variables for credentials
- Implement HTTPS/TLS
- Consider OAuth2 or SAML for production

### Database Security

**Current:**
- PostgreSQL with username/password
- Role-based access control in schema

**Recommendations:**
- Use SSL for database connections
- Separate read-only and read-write users
- Regular backups and encryption at rest

### Elasticsearch Security

**Current:**
- No authentication on Elasticsearch
- Transport client on port 9300

**Recommendations:**
- Enable X-Pack security or equivalent
- Use HTTPS for Elasticsearch API
- Network isolation (firewall rules)

### Input Validation

**Current:**
- Limited validation in controllers
- Elasticsearch query parameters passed through

**Recommendations:**
- Implement comprehensive input validation
- Sanitize user inputs
- Use parameterized queries

## Monitoring and Logging

### Application Logging

**Framework:** Logback (configured in `conf/logback.xml`)

**Log Levels:**
- Development: DEBUG
- Production: INFO

**Key Log Categories:**
- `play` - Play Framework
- `application` - Application code
- `scalikejdbc` - Database queries (optional)

### Health Checks

**Endpoints to Monitor:**
- `/` - Application availability
- `/_cluster/health` - Elasticsearch health (direct ES API)
- PostgreSQL connection test

### Performance Metrics

**Key Metrics:**
- Request latency (P50, P95, P99)
- Elasticsearch query time
- Database query time
- Network generation time
- Document indexing throughput

## Troubleshooting

### Common Issues

#### Issue: Elasticsearch connection refused
**Cause:** Elasticsearch not running or wrong host/port
**Solution:** Check ES is running on configured host:port

#### Issue: Database connection error
**Cause:** PostgreSQL not accessible or wrong credentials
**Solution:** Verify database running and credentials in `application.conf`

#### Issue: NER service timeout
**Cause:** NER microservice not running or overloaded
**Solution:** Check NER service status, increase timeout, or add retries

#### Issue: Out of memory during preprocessing
**Cause:** Large document collection or insufficient heap
**Solution:** Increase JVM heap size: `-Xmx4g`

#### Issue: Slow network visualization
**Cause:** Too many nodes in graph
**Solution:** Use stricter search filters or limit neighbor expansion

### Debug Mode

**Enable verbose logging:**

Edit `conf/logback.xml`:
```xml
<logger name="application" level="DEBUG"/>
<logger name="scalikejdbc" level="DEBUG"/>
```

**Database query logging:**

Edit `conf/application.conf`:
```hocon
scalikejdbc.global.loggingSQLAndTime.enabled = true
```

## Extending NEW/S/LEAK

### Adding Custom Annotators

1. **Create UIMA annotator:**
   ```java
   public class CustomAnnotator extends JCasAnnotator_ImplBase {
       @Override
       public void process(JCas jCas) throws AnalysisEngineProcessException {
           // Your annotation logic
       }
   }
   ```

2. **Register in pipeline:**
   - Edit `InformationExtraction2Postgres.java`
   - Add annotator to pipeline builder

3. **Store results:**
   - Extend `PostgresDbWriter.java` to store new annotations

### Adding Custom Entity Types

1. **Update database schema:**
   ```sql
   -- Add new entity type value
   INSERT INTO entitytype VALUES ('PRODUCT');
   ```

2. **Update NER annotator:**
   - Modify `NerMicroservice.java` to recognize new type
   - Or use `DictionaryExtractor.java` for dictionary-based extraction

3. **Update frontend:**
   - Add type to `NetworkController.js` color mapping
   - Update entity type filter UI

### Adding Custom Visualizations

1. **Create Angular controller:**
   ```javascript
   define(['angular'], function(angular) {
       return angular.module('myVisualization', [])
           .controller('MyVisController', function($scope) {
               // Visualization logic
           });
   });
   ```

2. **Add route:**
   - Update `app/assets/javascripts/app.js` routing configuration

3. **Create backend endpoint:**
   - Add controller method in Scala
   - Register route in `conf/routes`

## References

### Documentation
- Project website: https://uhh-lt.github.io/newsleak/
- GitHub repository: https://github.com/uhh-lt/newsleak
- Apache UIMA: https://uima.apache.org/

### Key Technologies
- Play Framework: https://www.playframework.com/
- ScalikeJDBC: http://scalikejdbc.org/
- Elasticsearch 2.3: https://www.elastic.co/guide/en/elasticsearch/reference/2.3/
- AngularJS: https://angularjs.org/
- vis.js: https://visjs.org/

### Research Papers
- Yimam et al. (2016): "new/s/leak – Information Extraction and Visualization for Investigative Data Journalists"
- Conference: Language Resources and Evaluation Conference (LREC)

### License
- GNU Affero General Public License v3
- Full text: https://www.gnu.org/licenses/agpl-3.0.en.html

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** NEW/S/LEAK Development Team
