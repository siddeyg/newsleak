# NEW/S/LEAK - Software Architecture Documentation

## Executive Summary

NEW/S/LEAK is a research-oriented web application for investigative journalism and eDiscovery. It implements a three-tier architecture with a Scala/Play backend, AngularJS frontend, and dual-database approach (PostgreSQL + Elasticsearch) for relational and full-text search capabilities.

**Architecture Style:** Layered MVC with Service Layer
**Deployment Model:** Containerized microservices (Docker)
**Data Processing:** Pipeline architecture (Apache UIMA)

## System Context

### Purpose and Scope

NEW/S/LEAK enables journalists and investigators to:
- Import large document collections (thousands to millions of documents)
- Automatically extract entities (people, organizations, locations)
- Visualize entity co-occurrence networks
- Search and filter documents by multiple facets
- Track temporal patterns in data
- Tag and organize documents

### Stakeholders

1. **End Users:** Journalists, investigators, researchers
2. **Developers:** Hamburg University, TU Darmstadt teams
3. **Infrastructure:** System administrators deploying instances
4. **Data Providers:** Organizations providing document collections

### External Systems

```
┌─────────────────┐
│  Hoover Search  │ (Optional)
│   (External)    │ Document extraction platform
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│          NEW/S/LEAK Platform            │
│                                         │
│  ┌──────────┐  ┌──────────┐           │
│  │   Web    │  │   NER    │           │
│  │   App    │  │ Service  │ (External)│
│  └──────────┘  └──────────┘           │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  PostgreSQL DB  │
│  Elasticsearch  │
└─────────────────┘
```

## High-Level Architecture

### Architectural Style

**Primary Pattern:** Layered Architecture with MVC

```
┌──────────────────────────────────────────────────────┐
│              Presentation Layer                      │
│         (AngularJS Single-Page Application)          │
└────────────────────┬─────────────────────────────────┘
                     │ HTTP/JSON (RESTful)
┌────────────────────▼─────────────────────────────────┐
│              Application Layer                        │
│          (Play Framework Controllers)                 │
└────────────────────┬─────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────┐
│               Business Logic Layer                    │
│            (Service Layer - Scala Traits)             │
└────────────────────┬─────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────┐
│               Data Access Layer                       │
│    (ScalikeJDBC ORM + Elasticsearch Client)          │
└────────────────────┬─────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────────────────┐
│               Data Storage Layer                      │
│         PostgreSQL (Structured Data)                  │
│      Elasticsearch (Full-text Search & Aggregations)  │
└──────────────────────────────────────────────────────┘
```

### Component Overview

#### 1. Web Application (Play Framework)
**Technology:** Scala 2.11.7, Play Framework 2.x
**Responsibility:** HTTP request handling, session management, routing
**Location:** `app/` directory

**Key Components:**
- Controllers (7 main controllers)
- Service layer (8 service traits)
- Data models (case classes)
- Utilities (Elasticsearch, date parsing, config)

#### 2. Frontend Application (AngularJS)
**Technology:** AngularJS 1.4.14, vis.js, Highcharts
**Responsibility:** User interface, visualizations, client-side state
**Location:** `app/assets/javascripts/`

**Key Components:**
- Network visualization controller
- Document display controller
- Keyword network controller
- Metadata filtering controller
- Timeline/histogram controllers

#### 3. Data Processing Pipeline (Apache UIMA)
**Technology:** Java 8, Apache UIMA 2.10.2
**Responsibility:** Document import, NLP annotation, indexing
**Location:** `preprocessing/`

**Key Components:**
- Data readers (CSV, Hoover, Elasticsearch)
- NLP annotators (NER, temporal extraction, keywords)
- Database and index writers

#### 4. Persistence Layer
**Technology:** PostgreSQL 9.4+, Elasticsearch 2.3.5
**Responsibility:** Data storage, retrieval, search
**Location:** Docker containers or external services

**Key Components:**
- PostgreSQL (relational data, entities, relationships)
- Elasticsearch (full-text search, aggregations)

#### 5. NER Microservice (External)
**Technology:** Python, Polyglot NLP
**Responsibility:** Named Entity Recognition
**Interface:** HTTP REST API

## Detailed Component Architecture

### Backend Architecture (Scala/Play)

#### Controller Layer

**Responsibility:** HTTP request parsing, response formatting, error handling

**Pattern:** Each controller handles a specific domain area

```scala
trait ControllerBase extends Controller {
  // Common authentication and error handling
  def authorize(request: Request): Boolean
  def handleError(e: Throwable): Result
}

class DocumentController extends ControllerBase {
  // Injected dependencies
  val documentService: DocumentService
  val entityService: EntityService

  // Endpoint methods
  def getDocs(): Action[AnyContent]
  def getDocsByIds(ids: List[Long]): Action[AnyContent]
  def addTag(docId: Long, labelId: Long): Action[AnyContent]
}
```

**Controllers:**

| Controller | Lines | Responsibility |
|-----------|-------|----------------|
| Application | 173 | Authentication, dataset management, main page |
| DocumentController | 348 | Document CRUD, search, tagging |
| EntityController | 247 | Entity management, blacklisting, merging |
| NetworkController | 279 | Entity co-occurrence network generation |
| KeywordNetworkController | 266 | Keyword network operations |
| HistogramController | 102 | Timeline data for creation dates |
| MetadataController | 120 | Metadata aggregation and filtering |

#### Service Layer

**Responsibility:** Business logic, database queries, data transformation

**Pattern:** Trait-based with implementations

```scala
trait DocumentService {
  def getDocuments(facets: Facets, offset: Int, size: Int): List[Document]
  def tagDocument(docId: Long, labelId: Long): Boolean
  def getDocumentById(id: Long): Option[Document]
}

class DocumentServiceImpl extends DocumentService {
  // Dependencies
  val searchClient: SearchClient
  implicit val session: DBSession

  def getDocuments(facets: Facets, offset: Int, size: Int): List[Document] = {
    val query = buildQuery(facets)
    val esResults = searchClient.search(query, offset, size)
    esResults.map(hit => documentFromHit(hit))
  }
}
```

**Services:**

| Service | Lines | Responsibility |
|---------|-------|----------------|
| DocumentService | 539 | Document retrieval, search, tagging operations |
| EntityService | 499 | Entity CRUD, blacklist/whitelist, merging |
| NetworkService | 268 | Network creation from entity relationships |
| KeywordNetworkService | 426 | Keyword network generation and management |
| AggregateService | 329 | Elasticsearch aggregation queries |
| TimelineService | 258 | Temporal data aggregation and bucketing |
| SearchClientService | 60 | Elasticsearch client lifecycle management |

#### Data Model Layer

**Pattern:** Immutable case classes

```scala
// Core domain models
case class Document(
  id: Long,
  content: String,
  created: LocalDateTime,
  highlightedContent: Option[String] = None
)

case class Entity(
  id: Long,
  name: String,
  entityType: String,  // PER, ORG, LOC, MISC
  freq: Int,
  isBlacklisted: Boolean = false
)

case class Relationship(
  id: Long,
  entity1: Long,
  entity2: Long,
  frequency: Int,
  significance: Option[Double] = None
)

case class Network(
  nodes: List[NodeBucket],
  relations: List[Relationship]
)

case class Facets(
  fullTextSearch: List[String],
  generic: Map[String, List[String]],      // Metadata filters
  entities: List[Long],                    // Entity ID filters
  keywords: List[String],
  fromDate: Option[LocalDateTime],
  toDate: Option[LocalDateTime],
  fromTimeExpression: Option[LocalDateTime],
  toTimeExpression: Option[LocalDateTime]
)
```

#### Data Access Layer

**PostgreSQL Access (ScalikeJDBC):**

```scala
// Repository pattern with ScalikeJDBC
object EntityRepository {
  def findById(id: Long)(implicit session: DBSession): Option[Entity] = {
    sql"""
      SELECT id, name, type, frequency, isblacklisted
      FROM entity
      WHERE id = ${id}
    """.map(rs => Entity(
      id = rs.long("id"),
      name = rs.string("name"),
      entityType = rs.string("type"),
      freq = rs.int("frequency"),
      isBlacklisted = rs.boolean("isblacklisted")
    )).single.apply()
  }

  def findByType(entityType: String, limit: Int)
                (implicit session: DBSession): List[Entity] = {
    sql"""
      SELECT id, name, type, frequency, isblacklisted
      FROM entity
      WHERE type = ${entityType}
      AND isblacklisted = false
      ORDER BY frequency DESC
      LIMIT ${limit}
    """.map(rsToEntity).list.apply()
  }
}
```

**Elasticsearch Access:**

```scala
// Elasticsearch query building
object ESRequestUtils {
  def buildSearchRequest(
    index: String,
    query: QueryBuilder,
    aggregations: Option[AggregationBuilder] = None,
    from: Int = 0,
    size: Int = 50
  ): SearchRequestBuilder = {

    val request = client.prepareSearch(index)
      .setQuery(query)
      .setFrom(from)
      .setSize(size)

    aggregations.foreach(agg => request.addAggregation(agg))

    request
  }

  def executeSearch(request: SearchRequestBuilder): SearchResponse = {
    request.execute().actionGet()
  }
}
```

### Frontend Architecture (AngularJS)

#### Module Structure

```javascript
// Main application module
angular.module('myApp', [
  'ui.router',           // Routing
  'ngMaterial',          // Material Design
  'ui.bootstrap',        // Bootstrap components
  'highcharts-ng',       // Charts
  'ngVis',               // Network graphs
  'network',             // Network controller
  'sources',             // Document controller
  'metadata',            // Metadata controller
  'histogram',           // Timeline controller
  'keywordNetwork',      // Keyword network controller
  'history'              // History controller
])
```

#### Component Architecture

**Controller Pattern:**

```javascript
define(['angular', 'app'], function(angular, app) {
  return app.controller('NetworkController',
    ['$scope', '$http', 'ObserverService', 'EntityService',
    function($scope, $http, ObserverService, EntityService) {

      // Scope variables (component state)
      $scope.network = {
        nodes: [],
        edges: []
      };
      $scope.selectedEntities = [];

      // Initialization
      $scope.init = function() {
        ObserverService.registerObserver('facetsChanged',
          $scope.onFacetsChanged);
      };

      // Methods
      $scope.induceSubgraph = function() {
        EntityService.induceNetwork($scope.facets)
          .then(function(response) {
            $scope.network = response.data;
            $scope.renderNetwork();
          });
      };

      $scope.renderNetwork = function() {
        // vis.js rendering logic
      };

      // Event handlers
      $scope.onFacetsChanged = function(facets) {
        $scope.facets = facets;
        $scope.induceSubgraph();
      };

      $scope.init();
    }]
  );
});
```

**Service/Factory Pattern:**

```javascript
define(['angular'], function(angular) {
  return angular.module('entityService', [])
    .factory('EntityService', ['$http', function($http) {
      return {
        induceNetwork: function(facets) {
          return $http({
            method: 'GET',
            url: '/induceSubgraph',
            params: {
              fullTextSearch: facets.fullTextSearch.join(','),
              entities: facets.entities.join(','),
              // ... other params
            }
          });
        },

        blacklistEntity: function(entityId) {
          return $http.get('/blacklistEntitiesById', {
            params: { eids: entityId }
          });
        }
      };
    }]);
});
```

**Observer Pattern (Cross-Component Communication):**

```javascript
define(['angular'], function(angular) {
  return angular.module('observerService', [])
    .factory('ObserverService', [function() {
      var observers = {};

      return {
        registerObserver: function(event, callback) {
          if (!observers[event]) {
            observers[event] = [];
          }
          observers[event].push(callback);
        },

        notifyObservers: function(event, data) {
          if (observers[event]) {
            observers[event].forEach(function(callback) {
              callback(data);
            });
          }
        }
      };
    }]);
});
```

#### Visualization Components

**Network Graph (vis.js):**

```javascript
// Network visualization configuration
$scope.visOptions = {
  nodes: {
    shape: 'dot',
    scaling: {
      min: 10,
      max: 30,
      label: {
        enabled: true,
        min: 14,
        max: 30
      }
    },
    font: { size: 14 }
  },
  edges: {
    width: 0.15,
    color: { inherit: 'from' },
    smooth: {
      type: 'continuous'
    }
  },
  physics: {
    stabilization: { iterations: 200 },
    barnesHut: {
      gravitationalConstant: -80000,
      springConstant: 0.001,
      springLength: 200
    }
  }
};

$scope.visData = {
  nodes: new vis.DataSet($scope.network.nodes),
  edges: new vis.DataSet($scope.network.edges)
};
```

**Timeline Chart (Highcharts):**

```javascript
$scope.chartConfig = {
  options: {
    chart: { type: 'column', zoomType: 'x' },
    plotOptions: {
      series: {
        cursor: 'pointer',
        point: {
          events: {
            click: function() {
              $scope.selectDateRange(this.category);
            }
          }
        }
      }
    }
  },
  series: [{
    name: 'Documents',
    data: $scope.timelineData
  }],
  title: { text: 'Document Timeline' },
  xAxis: { type: 'datetime' },
  yAxis: { title: { text: 'Count' } }
};
```

### Preprocessing Pipeline Architecture

#### Apache UIMA Pipeline

**Pattern:** Pipeline architecture with sequential annotators

```
┌─────────────────────────────────────────────────────┐
│              Data Reader (UIMA Reader)              │
│                                                     │
│  • NewsleakCsvStreamReader                         │
│  • HooverElasticsearchReader                       │
│  • NewsleakElasticsearchReader                     │
└──────────────────┬──────────────────────────────────┘
                   │ CAS (Common Analysis Structure)
┌──────────────────▼──────────────────────────────────┐
│          Annotation Pipeline (Sequential)           │
│                                                     │
│  ┌──────────────────────────────────────────┐     │
│  │  1. Language Detector                     │     │
│  │     Identifies document language          │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  2. Sentence Segmenter (ICU)              │     │
│  │     Splits text into sentences            │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  3. NER Microservice                      │     │
│  │     Extracts Person, Org, Location        │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  4. HeidelTime (Temporal)                 │     │
│  │     Extracts dates and times              │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  5. Keyterm Extractor                     │     │
│  │     Identifies important keywords         │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  6. Dictionary Extractor                  │     │
│  │     Custom entity dictionaries            │     │
│  └──────────────┬───────────────────────────┘     │
│                 │                                   │
│  ┌──────────────▼───────────────────────────┐     │
│  │  7. Sentence Cleaner                      │     │
│  │     Text normalization                    │     │
│  └──────────────┬───────────────────────────┘     │
└─────────────────┼───────────────────────────────────┘
                  │ Annotated CAS
┌─────────────────▼───────────────────────────────────┐
│           Consumer/Writer (UIMA Consumer)           │
│                                                     │
│  • PostgresDbWriter                                │
│  • ElasticsearchDocumentWriter                     │
└─────────────────────────────────────────────────────┘
```

#### UIMA Component Structure

**Reader Example:**

```java
public class NewsleakCsvStreamReader extends JCasResourceCollectionReader_ImplBase {

  @Override
  public void getNext(JCas jCas) throws IOException, CollectionException {
    // Read CSV record
    CSVRecord record = csvParser.iterator().next();

    // Set document text
    jCas.setDocumentText(record.get("Content"));

    // Add metadata
    Metadata metadata = new Metadata(jCas);
    metadata.setKey("Id");
    metadata.setValue(record.get("Id"));
    metadata.addToIndexes();

    // Set document language
    jCas.setDocumentLanguage(detectLanguage(jCas.getDocumentText()));
  }
}
```

**Annotator Example:**

```java
public class NerMicroservice extends JCasAnnotator_ImplBase {

  @Override
  public void process(JCas jCas) throws AnalysisEngineProcessException {
    String documentText = jCas.getDocumentText();
    String language = jCas.getDocumentLanguage();

    // Call NER service
    List<EntityAnnotation> entities = callNerService(documentText, language);

    // Add annotations to CAS
    for (EntityAnnotation entity : entities) {
      NamedEntity ne = new NamedEntity(jCas, entity.getStart(), entity.getEnd());
      ne.setEntityType(entity.getType());  // PER, ORG, LOC
      ne.addToIndexes();
    }
  }

  private List<EntityAnnotation> callNerService(String text, String language) {
    // HTTP POST to NER microservice
    HttpPost request = new HttpPost(nerServiceUrl);
    request.setEntity(new StringEntity(
      "{\"text\":\"" + text + "\",\"language\":\"" + language + "\"}"
    ));

    HttpResponse response = httpClient.execute(request);
    return parseNerResponse(response);
  }
}
```

**Writer Example:**

```java
public class PostgresDbWriter extends JCasAnnotator_ImplBase {

  private Connection dbConnection;
  private PreparedStatement entityStmt;
  private PreparedStatement docEntityStmt;

  @Override
  public void process(JCas jCas) throws AnalysisEngineProcessException {
    // Get document ID from metadata
    long docId = getDocumentId(jCas);

    // Extract all entity annotations
    FSIndex<Annotation> entityIndex = jCas.getAnnotationIndex(NamedEntity.type);
    Iterator<Annotation> entityIter = entityIndex.iterator();

    Map<String, Integer> entityCounts = new HashMap<>();

    while (entityIter.hasNext()) {
      NamedEntity entity = (NamedEntity) entityIter.next();
      String entityName = entity.getCoveredText();
      String entityType = entity.getEntityType();

      // Get or create entity ID
      long entityId = getOrCreateEntity(entityName, entityType);

      // Track frequency
      entityCounts.merge(entityName, 1, Integer::sum);

      // Store document-entity relationship
      storeDocumentEntity(docId, entityId, entity.getBegin(), entity.getEnd());
    }

    // Calculate and store entity co-occurrences
    calculateRelationships(docId, entityCounts.keySet());
  }

  private void calculateRelationships(long docId, Set<String> entities) {
    // For each pair of entities in same document
    List<String> entityList = new ArrayList<>(entities);
    for (int i = 0; i < entityList.size(); i++) {
      for (int j = i + 1; j < entityList.size(); j++) {
        long entity1Id = getEntityId(entityList.get(i));
        long entity2Id = getEntityId(entityList.get(j));

        // Increment relationship frequency
        updateRelationship(entity1Id, entity2Id);
      }
    }
  }
}
```

## Data Architecture

### Database Schema Design

#### Entity-Relationship Diagram

```
┌──────────────┐
│   document   │
│──────────────│
│ id (PK)      │◄─────────┐
│ content      │          │
│ created      │          │
└──────────────┘          │
                          │
                          │ 1:N
┌──────────────┐          │
│    entity    │          │
│──────────────│          │
│ id (PK)      │◄─────┐   │
│ name         │      │   │
│ type         │      │   │
│ frequency    │      │ N:N
│isblacklisted │      │   │
└──────────────┘      │   │
       ▲              │   │
       │              │   │
       │ N:N          │   │
       │              │   │
┌──────┴───────┐      │   │
│ relationship │      │   │
│──────────────│      │   │
│ id (PK)      │      │   │
│ entity1 (FK) │──────┘   │
│ entity2 (FK) │          │
│ frequency    │          │
│ sig          │          │
└──────────────┘          │
                          │
┌───────────────┐         │
│documententity │         │
│───────────────│         │
│ docid (FK)    │─────────┤
│ entityid (FK) │─────────┘
│ frequency     │
└───────────────┘
       │
       │ 1:N
       │
       ▼
┌───────────────┐
│ entityoffset  │
│───────────────│
│ docid (FK)    │
│ entid (FK)    │
│ entitystart   │
│ entityend     │
└───────────────┘
```

#### Key Tables

**document:**
- Stores document content and creation date
- Primary key: `id` (BIGSERIAL)
- Indexed on: `id`, `created`

**entity:**
- Named entities extracted from documents
- Primary key: `id` (BIGSERIAL)
- Indexed on: `id`, `name`, `type`, `frequency`
- Unique constraint on: `name`

**documententity:**
- Many-to-many relationship between documents and entities
- Composite primary key: `(docid, entityid)`
- Stores entity frequency per document
- Indexed on: `docid`, `entityid`, `(docid, entityid)`

**entityoffset:**
- Exact character positions of entity mentions
- Enables precise highlighting in UI
- Indexed on: `docid`, `entid`

**relationship:**
- Entity co-occurrence within same documents
- Stores frequency of co-occurrence
- Optional significance measure
- Indexed on: `entity1`, `entity2`, `(entity1, entity2)`

**metadata:**
- Key-value pairs for document metadata
- Supports multiple metadata entries per document
- Type field for metadata categorization
- Indexed on: `docid`, `key`, `md5(value)`

**eventtime:**
- Temporal expressions extracted from text
- Normalized temporal values (timexvalue)
- Character offsets for highlighting
- Indexed on: `docid`, `timexvalue`

**terms:**
- Keywords/key terms extracted from documents
- Frequency per document
- Indexed on: `term`, `docid`

**tags & labels:**
- User-defined document labels
- `labels` table stores label definitions
- `tags` table stores document-label associations

### Elasticsearch Index Structure

#### Index Mapping

```json
{
  "mappings": {
    "doc": {
      "properties": {
        "Id": { "type": "long" },
        "Content": {
          "type": "text",
          "analyzer": "standard",
          "term_vector": "with_positions_offsets"
        },
        "Created": {
          "type": "date",
          "format": "yyyy-MM-dd HH:mm:ss"
        },
        "Entities": {
          "type": "nested",
          "properties": {
            "id": { "type": "long" },
            "name": { "type": "keyword" },
            "type": { "type": "keyword" },
            "frequency": { "type": "integer" }
          }
        },
        "Keywords": {
          "type": "nested",
          "properties": {
            "term": { "type": "keyword" },
            "frequency": { "type": "integer" }
          }
        },
        "Metadata": {
          "type": "object",
          "dynamic": true
        },
        "TimeExpressions": {
          "type": "nested",
          "properties": {
            "text": { "type": "keyword" },
            "value": { "type": "date" },
            "type": { "type": "keyword" }
          }
        }
      }
    }
  }
}
```

#### Query Patterns

**Full-text search with filters:**

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "Content": "search terms"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "Created": {
              "gte": "2020-01-01",
              "lte": "2020-12-31"
            }
          }
        },
        {
          "nested": {
            "path": "Entities",
            "query": {
              "terms": {
                "Entities.id": [1, 2, 3]
              }
            }
          }
        }
      ]
    }
  },
  "highlight": {
    "fields": {
      "Content": {}
    }
  }
}
```

**Metadata aggregation:**

```json
{
  "size": 0,
  "aggs": {
    "metadata_values": {
      "nested": {
        "path": "Metadata"
      },
      "aggs": {
        "by_value": {
          "terms": {
            "field": "Metadata.Source",
            "size": 100
          }
        }
      }
    }
  }
}
```

## Communication Patterns

### Request-Response Flow

#### Document Search Request

```
User → Frontend Controller → HTTP GET /getDocs

Backend:
1. Controller.getDocs()
   ├─ Parse query parameters → Facets object
   ├─ Validate inputs
   └─ Call DocumentService.getDocuments(facets)

2. DocumentService.getDocuments()
   ├─ Build Elasticsearch query from facets
   │  ├─ Full-text query (match/multi_match)
   │  ├─ Entity filter (nested query)
   │  ├─ Keyword filter (nested query)
   │  ├─ Date range filter
   │  └─ Metadata filter (terms query)
   ├─ Execute search via SearchClientService
   ├─ Process results:
   │  ├─ Extract document IDs
   │  ├─ Fetch full content from PostgreSQL (if needed)
   │  └─ Merge ES highlights with DB content
   └─ Return List[Document]

3. Controller formats response
   ├─ Convert to JSON (Play JSON)
   └─ Return HTTP 200 OK

Frontend:
4. AngularJS receives JSON
   ├─ Update $scope.documents
   ├─ Trigger document list rendering
   └─ Apply entity/keyword highlighting
```

#### Network Generation Request

```
User → Frontend → HTTP GET /induceSubgraph

Backend:
1. NetworkController.induceSubgraph()
   └─ Call NetworkService.createNetwork(facets)

2. NetworkService.createNetwork()
   ├─ Get documents matching facets (via DocumentService)
   ├─ Extract entity IDs from documents
   ├─ Query relationships:
   │  SQL: SELECT entity1, entity2, frequency
   │      FROM relationship
   │      WHERE entity1 IN (...) AND entity2 IN (...)
   ├─ Build network structure:
   │  ├─ Nodes = entities (with frequency as size)
   │  └─ Edges = relationships (with frequency as weight)
   └─ Return Network object

3. Controller formats response
   └─ Return JSON with nodes and edges

Frontend:
4. NetworkController receives network data
   ├─ Transform to vis.js format
   │  ├─ Nodes: { id, label, size, color (by type) }
   │  └─ Edges: { from, to, width (by frequency) }
   ├─ Create vis.Network instance
   └─ Render graph with physics simulation
```

### Data Synchronization

**PostgreSQL ↔ Elasticsearch Synchronization:**

```
Preprocessing Stage 1:
  Raw Data → UIMA Pipeline → PostgreSQL
  - All structured data written to PostgreSQL
  - Entities, relationships, metadata, temporal data

Preprocessing Stage 2:
  PostgreSQL → Indexer → Elasticsearch
  - Read documents with associated entities/keywords from PostgreSQL
  - Build Elasticsearch documents with nested structures
  - Index in Elasticsearch for fast search

Runtime:
  Application queries BOTH data stores:
  - Elasticsearch: Full-text search, aggregations, filtering
  - PostgreSQL: Detailed entity data, relationships, user tags

  User modifications (tags, blacklist, merge):
  - Written to PostgreSQL immediately
  - Elasticsearch NOT updated (acceptable staleness)
  - Next full reindex syncs changes
```

## Deployment Architecture

### Container Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Host                          │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │         newsleak-postgres (Container)            │  │
│  │  • PostgreSQL 9.6                                │  │
│  │  • Port: 5432 → 15432 (host)                     │  │
│  │  • Volume: postgres-data                         │  │
│  └──────────────────────────────────────────────────┘  │
│                         ▲                               │
│  ┌──────────────────────┼───────────────────────────┐  │
│  │                      │                           │  │
│  │    newsleak-elasticsearch (Container)           │  │
│  │  • Elasticsearch 2.3.5                          │  │
│  │  • Port: 9200 → 19200 (HTTP)                    │  │
│  │  • Port: 9300 → 19300 (Transport)               │  │
│  │  • Volume: es-data                              │  │
│  └─────────────────────▲─────────────────────────────┘  │
│                        │                                │
│  ┌────────────────────┼──────────────────────────────┐  │
│  │                    │                              │  │
│  │         newsleak-ner (Container)                 │  │
│  │  • Python/Polyglot NLP                          │  │
│  │  • Port: 5001 → 5001                            │  │
│  └────────────────────▲──────────────────────────────┘  │
│                       │                                 │
│  ┌────────────────────┴──────────────────────────────┐  │
│  │                                                   │  │
│  │         newsleak (Main Application)              │  │
│  │  • Play Framework Application                    │  │
│  │  • Preprocessing Pipeline (JAR)                  │  │
│  │  • Port: 9000 → 9000 (host)                      │  │
│  │  • Volumes:                                      │  │
│  │    - /etc/settings (config)                      │  │
│  │    - /etc/settings/data (input data)             │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
                           │
                           │ Port 9000
                           ▼
                    ┌──────────────┐
                    │   Reverse    │
                    │    Proxy     │
                    │ (nginx/etc.) │
                    └──────────────┘
                           │ Port 443 (HTTPS)
                           ▼
                       Internet
```

### Deployment Configurations

#### Development (Local)

```bash
# Start dependencies only
docker-compose up postgres elasticsearch ner

# Run application locally
sbt run

# Access: http://localhost:9000
```

#### Production (Docker Compose)

```yaml
version: '3'
services:
  postgres:
    image: postgres:9.6
    environment:
      POSTGRES_DB: newsleak
      POSTGRES_USER: newsreader
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - backend

  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:2.3.5
    environment:
      - "ES_JAVA_OPTS=-Xms2g -Xmx2g"
    volumes:
      - es-data:/usr/share/elasticsearch/data
    networks:
      - backend

  ner:
    image: uhh-lt/newsleak-ner:latest
    networks:
      - backend

  newsleak:
    image: uhh-lt/newsleak:latest
    depends_on:
      - postgres
      - elasticsearch
      - ner
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
      - ES_CLUSTER=elasticsearch
      - NER_URL=http://ner:5001
    volumes:
      - ./data:/etc/settings/data
      - ./conf:/etc/settings/conf
    networks:
      - backend
      - frontend
    ports:
      - "9000:9000"

  nginx:
    image: nginx:alpine
    depends_on:
      - newsleak
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    networks:
      - frontend
    ports:
      - "443:443"

networks:
  backend:
  frontend:

volumes:
  postgres-data:
  es-data:
```

## Security Architecture

### Authentication Flow

```
1. User requests protected resource
   ├─ Browser sends HTTP request
   └─ Authorization header: "Basic base64(username:password)"

2. Application.authorize() interceptor
   ├─ Extract Authorization header
   ├─ Decode Base64
   ├─ Split into username:password
   ├─ Compare with configured credentials
   └─ Set session flag if valid

3. If authorized:
   ├─ Continue to controller
   └─ Return requested resource

4. If unauthorized:
   ├─ Return HTTP 401 Unauthorized
   └─ WWW-Authenticate: Basic realm="newsleak"
```

**Security Issues:**
- Basic authentication without HTTPS
- Credentials in config file
- No session timeout
- No brute force protection

### Data Security

**Database Security:**
- PostgreSQL with username/password authentication
- Role-based access control (REVOKE/GRANT)
- Connection from application container only

**Elasticsearch Security:**
- No authentication (security issue)
- Network isolation via Docker networks
- Transport port not exposed to internet (configuration dependent)

**Application Security:**
- ScalikeJDBC uses parameterized queries (prevents SQL injection)
- Limited input validation
- XSS vulnerabilities in frontend

## Performance Architecture

### Scalability Considerations

**Current Limitations:**
- Single-server deployment
- In-memory session storage (not distributed)
- Elasticsearch single-node configuration
- PostgreSQL single instance

**Horizontal Scaling Potential:**

```
┌─────────────────────────────────────────────────────┐
│             Load Balancer (nginx)                   │
└──────┬──────────────┬─────────────┬─────────────────┘
       │              │             │
   ┌───▼───┐     ┌───▼───┐     ┌───▼───┐
   │ App 1 │     │ App 2 │     │ App 3 │
   └───┬───┘     └───┬───┘     └───┬───┘
       │             │             │
       └─────────────┼─────────────┘
                     │
      ┌──────────────┴──────────────┐
      │                             │
┌─────▼──────┐            ┌─────────▼────────┐
│ PostgreSQL │            │  Elasticsearch   │
│  (Master)  │            │    (Cluster)     │
│     │      │            │  ┌────┬────┬───┐ │
│  ┌──▼──┐   │            │  │N1  │N2  │N3 │ │
│  │Slave│   │            │  └────┴────┴───┘ │
│  └─────┘   │            │                   │
└────────────┘            └───────────────────┘
```

**Required Changes for Scaling:**
- Distributed session storage (Redis)
- PostgreSQL replication
- Elasticsearch cluster (3+ nodes)
- Sticky sessions or stateless auth (JWT)

### Caching Strategy

**Current Caching:**
- Play Framework cache (in-memory, non-distributed)
- Elasticsearch query cache (built-in)
- Browser cache for static assets

**Cache Locations:**

```scala
// Application-level cache
Cache.set("dataset:" + datasetName, dataset, 3600)
val cachedDataset = Cache.get[Dataset]("dataset:" + datasetName)

// Elasticsearch query cache (automatic)
// - Filter cache for frequently used filters
// - Field data cache for aggregations
```

**Recommended Additions:**
- Entity cache (frequently accessed entities)
- Network cache (common network patterns)
- Metadata aggregation cache
- Full-page cache for read-only views

### Query Optimization

**Elasticsearch Optimization:**

```scala
// Use filters instead of queries (cacheable)
val query = QueryBuilders.boolQuery()
  .must(QueryBuilders.matchQuery("content", searchTerm))
  .filter(QueryBuilders.termsQuery("entities.id", entityIds))
  .filter(QueryBuilders.rangeQuery("created").gte(fromDate).lte(toDate))

// Limit field retrieval
searchRequest.setFetchSource(Array("id", "created"), null)

// Use aggregations instead of post-processing
val agg = AggregationBuilders.terms("entity_counts")
  .field("entities.id")
  .size(100)
```

**PostgreSQL Optimization:**

```sql
-- Use covering indices
CREATE INDEX relationship_covering_idx
ON relationship(entity1, entity2, frequency);

-- Batch queries
SELECT * FROM entity WHERE id IN (?, ?, ?, ...);  -- Single query

-- Use connection pooling (ScalikeJDBC)
db.newsleak.poolInitialSize = 5
db.newsleak.poolMaxSize = 20
```

## Technology Decisions and Trade-offs

### Why Scala + Play Framework?

**Advantages:**
- Type safety reduces runtime errors
- Excellent concurrency support (Akka actors)
- Expressive query DSL (ScalikeJDBC)
- Fast development with hot reload
- JSON library integration

**Trade-offs:**
- Longer compilation times
- Smaller talent pool than Java
- Learning curve for developers new to Scala

### Why Elasticsearch + PostgreSQL?

**Rationale:**
- PostgreSQL: Structured data, relationships, ACID guarantees
- Elasticsearch: Full-text search, aggregations, real-time faceting

**Advantages:**
- Best of both worlds (relational + search)
- Elasticsearch excellent for document search
- PostgreSQL reliable for entity relationships

**Trade-offs:**
- Data duplication between systems
- Synchronization complexity
- Two systems to maintain

### Why AngularJS 1.x?

**Historical Context (2016):**
- Mature framework with large ecosystem
- Good documentation and community
- Strong data binding for dynamic UIs
- Material Design integration

**Current Trade-offs:**
- Framework is end-of-life (EOL 2022)
- Security vulnerabilities
- Missing modern features
- Migration effort required

### Why Apache UIMA?

**Advantages:**
- Industry standard for NLP pipelines
- Language-agnostic type system
- Pipeline composability
- Good performance for batch processing

**Trade-offs:**
- Complex framework with steep learning curve
- XML configuration (verbose)
- Java-centric (less modern language support)

## Future Architecture Considerations

### Modernization Roadmap

1. **Frontend Migration**
   - Angular 15+ or React
   - TypeScript for type safety
   - Modern build tools (Vite/Webpack 5)

2. **Dependency Updates**
   - Elasticsearch 8.x (security, performance)
   - Play 2.9 or 3.x
   - Scala 2.13 or 3.x

3. **API Layer**
   - RESTful API with OpenAPI spec
   - GraphQL for flexible querying
   - WebSocket for real-time updates

4. **Microservices Decomposition**
   - Separate search service
   - Separate preprocessing service
   - API gateway pattern

5. **Cloud Native**
   - Kubernetes deployment
   - Managed databases (RDS, Elasticsearch Service)
   - Horizontal pod autoscaling

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Architecture Style:** Layered MVC with Pipeline Processing
**Deployment Model:** Containerized Monolith
