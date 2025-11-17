# NEW/S/LEAK - Security Analysis and Bug Report

## Executive Summary

This document details security vulnerabilities, code quality issues, and bugs identified in the NEW/S/LEAK codebase. Issues are categorized by severity and include specific file locations and recommended fixes.

**Critical Findings:**
- 7 Security vulnerabilities (2 high, 3 medium, 2 low severity)
- 7 Code quality issues
- 6 Potential bugs
- Multiple outdated dependencies with known vulnerabilities

## Security Vulnerabilities

### HIGH SEVERITY

#### 1. Hardcoded Credentials in Configuration

**Location:** `conf/application.conf:44-46`

**Description:**
Default hardcoded credentials are present in the configuration file committed to version control.

```scala
authorization.login="user"
authorization.password="password"
```

**Risk:**
- Default credentials easily discovered by attackers
- Credentials exposed in Git history
- Common in development deployments that reach production

**Impact:** Unauthorized access to entire application and data

**Recommendation:**
```scala
# Use environment variables
authorization.login=${?NEWSLEAK_LOGIN}
authorization.password=${?NEWSLEAK_PASSWORD}
```

**Remediation Steps:**
1. Remove hardcoded credentials from `application.conf`
2. Use environment variables or secrets management system
3. Rotate all credentials immediately
4. Add `.env` to `.gitignore`
5. Update documentation with security best practices

---

#### 2. Weak Basic Authentication Without HTTPS Enforcement

**Location:** `app/controllers/Application.scala:54-68`

**Description:**
Application uses Basic HTTP authentication without enforcing HTTPS, transmitting credentials in Base64 encoding.

```scala
def authorize(implicit request: Request[AnyContent]): Boolean = {
  var login = request.headers.get("Authorization").toString.split(" ")(1)
  login = StringUtils.newStringUtf8(Base64.decodeBase64(login))
  val credentials = login.split(":")
  val password = credentials(1)
  if (password == NewsleakConfigReader.config.getString("authorization.password")) {
    authorized = true
  }
}
```

**Risk:**
- Base64 is encoding, not encryption (easily reversible)
- Credentials transmitted in clear text over HTTP
- Vulnerable to man-in-the-middle attacks
- No brute force protection
- No session timeout mechanism

**Impact:** Credential theft, session hijacking, unauthorized access

**Recommendation:**

1. **Enforce HTTPS:**
```scala
// Add to Global.scala or ApplicationLoader
def onRouteRequest(request: RequestHeader): Option[Handler] = {
  if (!request.secure && prodMode) {
    Some(Action(Results.MovedPermanently(
      "https://" + request.host + request.uri
    )))
  } else {
    super.onRouteRequest(request)
  }
}
```

2. **Implement stronger authentication:**
- Use Play Framework's built-in authentication
- Consider JWT tokens
- Add OAuth2 or SAML for enterprise deployments

3. **Add rate limiting:**
```scala
// Track failed login attempts
private val failedAttempts = mutable.Map[String, Int]()

def checkRateLimit(ip: String): Boolean = {
  failedAttempts.getOrElse(ip, 0) < 5
}
```

---

### MEDIUM SEVERITY

#### 3. No CORS (Cross-Origin Resource Sharing) Configuration

**Location:** `conf/application.conf` (missing configuration)

**Description:**
No explicit CORS headers or policy configured in the application.

**Risk:**
- Potential Cross-Site Request Forgery (CSRF) attacks
- Unauthorized API access from malicious websites
- Session riding attacks

**Impact:** Data exfiltration, unauthorized operations

**Recommendation:**

Add CORS filter in `conf/application.conf`:

```scala
play.filters.enabled += "play.filters.cors.CORSFilter"

play.filters.cors {
  pathPrefixes = ["/api"]
  allowedOrigins = ["https://trusted-domain.com"]
  allowedHttpMethods = ["GET", "POST"]
  allowedHttpHeaders = ["Accept", "Content-Type"]
  preflightMaxAge = 3 days
}
```

Enable CSRF protection:

```scala
play.filters.enabled += "play.filters.csrf.CSRFFilter"

play.filters.csrf {
  token.sign = true
  cookie.secure = true
}
```

---

#### 4. Potential XSS in Frontend innerHTML Manipulation

**Location:** `app/assets/javascripts/components/metadata/MetadataController.js:729`

**Description:**
Direct `innerHTML` manipulation with potentially unsanitized data.

```javascript
li.innerHTML = li.innerHTML + menu[i].title;
```

**Additional Locations:**
- `DocumentController.js` - Various highlighting methods
- `NetworkController.js` - Node label rendering

**Risk:**
- Cross-Site Scripting (XSS) if `menu[i].title` contains malicious HTML
- Code injection through crafted metadata values
- Session theft via JavaScript injection

**Impact:** Cookie theft, session hijacking, malicious code execution in user browser

**Recommendation:**

**Option 1: Use Angular's sanitization:**
```javascript
// In controller
$scope.safeHtml = $sce.trustAsHtml($sanitize(menu[i].title));

// In template
<div ng-bind-html="safeHtml"></div>
```

**Option 2: Use textContent instead of innerHTML:**
```javascript
li.textContent = li.textContent + menu[i].title;
```

**Option 3: Explicit sanitization:**
```javascript
function sanitizeHtml(text) {
  var div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}
li.innerHTML = li.innerHTML + sanitizeHtml(menu[i].title);
```

**Verification:**
Test with payload: `<img src=x onerror=alert('XSS')>`

---

#### 5. Elasticsearch Cluster Port Exposure

**Location:** `conf/application.conf:62-63`

**Description:**
Application connects to Elasticsearch via transport client on port 9300 (cluster communication port).

```scala
es.address = "localhost"
es.port = 19300
```

**Risk:**
- Direct cluster node access could be exploited if exposed
- No authentication on Elasticsearch cluster
- Potential for data exfiltration or manipulation
- Denial of service through cluster API

**Impact:** Data breach, cluster disruption, unauthorized data modification

**Recommendation:**

1. **Use HTTP API instead of Transport Client:**
```scala
// Switch to HTTP client (port 9200)
// Transport client deprecated in ES 7.x
```

2. **Enable Elasticsearch Security:**
```yaml
# elasticsearch.yml
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
```

3. **Network Isolation:**
- Use Docker networks or VPC
- Firewall rules to restrict ES port access
- Only allow application server IP

4. **Authentication:**
```scala
// Add credentials to ES connection
val settings = Settings.builder()
  .put("cluster.name", clusterName)
  .put("xpack.security.user", "elastic:password")
  .build()
```

---

### LOW SEVERITY

#### 6. Database User Permissions

**Location:** `preprocessing/desc/postgresSchema.sql:117-152`

**Description:**
Broad permission revocation followed by grants may not properly isolate access.

```sql
REVOKE ALL ON SCHEMA public FROM PUBLIC;
REVOKE ALL ON TABLE document, entity, metadata FROM PUBLIC;
GRANT ALL ON ALL TABLES IN SCHEMA public TO newsreader;
```

**Risk:**
- User `newsreader` has full permissions (SELECT, INSERT, UPDATE, DELETE)
- No separation between read and write operations
- Application can drop tables or modify schema

**Impact:** Accidental or malicious data corruption

**Recommendation:**

**Create separate read-only and read-write users:**

```sql
-- Application user (read-write)
CREATE USER newsleak_app WITH PASSWORD 'strong_password';
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO newsleak_app;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO newsleak_app;

-- Reporting user (read-only)
CREATE USER newsleak_reader WITH PASSWORD 'strong_password';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO newsleak_reader;

-- Revoke dangerous permissions
REVOKE DELETE, TRUNCATE, DROP ON ALL TABLES IN SCHEMA public FROM newsleak_app;
```

**Application changes:**
- Use `newsleak_app` for web application
- Use separate admin user for schema migrations

---

#### 7. Secret Key Exposure in Version Control

**Location:** `conf/application.conf:17`

**Description:**
Play Framework's cryptographic secret key is hardcoded in repository.

```scala
play.crypto.secret="Ajl3x]cdvHIv?7CRPeYO`49/SYsIiwJj9s>j;Wd/jl;Uomr_E`L13oDG?fIdES7E"
```

**Risk:**
- Secret key exposed in Git history
- Used for signing session cookies and CSRF tokens
- If leaked, attackers can forge session cookies

**Impact:** Session forgery, privilege escalation

**Recommendation:**

1. **Use environment variable:**
```scala
play.crypto.secret=${?APPLICATION_SECRET}
```

2. **Generate new secret:**
```bash
sbt playGenerateSecret
```

3. **Rotate immediately:**
- Generate new secret key
- Update all deployments
- Invalidate all existing sessions

4. **Remove from Git history:**
```bash
# Use git-filter-repo or BFG Repo-Cleaner
git filter-repo --path conf/application.conf --invert-paths
```

---

## Code Quality Issues

### 1. Inconsistent Error Handling

**Location:** Multiple controllers

**Description:**
Limited error handling and validation across controllers. Many methods don't handle null cases or exceptions.

**Example - `DocumentController.scala:70-74`:**
```scala
if (Option(entities) == None) {
  response = "None"
} else response = "Some"
```

**Issues:**
- No HTTP status codes for errors
- Limited exception handling
- No user-friendly error messages
- Database exceptions not caught

**Recommendation:**

```scala
def getDocs = Action { implicit request =>
  try {
    val facets = parseFacets(request)
    val docs = documentService.getDocuments(facets)
    Ok(Json.toJson(docs))
  } catch {
    case e: IllegalArgumentException =>
      BadRequest(Json.obj("error" -> e.getMessage))
    case e: SQLException =>
      InternalServerError(Json.obj("error" -> "Database error"))
    case e: Exception =>
      logger.error("Unexpected error", e)
      InternalServerError(Json.obj("error" -> "Internal server error"))
  }
}
```

---

### 2. Code Duplication

**Location:**
- `app/controllers/NetworkController.scala:66`
- `app/controllers/KeywordNetworkController.scala:similar methods`

**Description:**
Similar methods duplicated across controllers with TODO comment acknowledging the issue.

**TODO Comment (NetworkController.scala:66):**
```scala
// TODO Duplicated code to parse facets
```

**Examples of Duplication:**
- Facets parsing logic duplicated in multiple controllers
- Similar validation code across controllers
- Entity type handling repeated

**Impact:**
- Maintenance burden
- Inconsistent behavior across endpoints
- Bug fixes must be applied multiple times

**Recommendation:**

**Create shared utility trait:**

```scala
// app/util/FacetsParser.scala
trait FacetsParser {
  def parseFacets(request: Request[AnyContent]): Facets = {
    val fullTextSearch = request.getQueryString("fullTextSearch")
      .map(_.split(",").toList).getOrElse(List())

    val entities = request.getQueryString("entities")
      .map(_.split(",").map(_.toLong).toList).getOrElse(List())

    // ... rest of parsing logic

    Facets(fullTextSearch, entities, ...)
  }
}

// In controllers
class DocumentController extends Controller with FacetsParser {
  def getDocs = Action { implicit request =>
    val facets = parseFacets(request)
    // ...
  }
}
```

---

### 3. Deprecated AngularJS Version

**Location:** `bower.json:8`

**Description:**
Using AngularJS 1.4.14 (released December 2015, EOL since January 2022).

```json
"angular": "1.4.14"
```

**Issues:**
- No security updates since January 2022
- Multiple known vulnerabilities (CVE-2020-7676, CVE-2019-10768)
- No Long-Term Support (LTS)
- Incompatible with modern tooling

**Known Vulnerabilities:**
- **CVE-2020-7676:** Prototype pollution
- **CVE-2019-10768:** DOM XSS via `sanitize()` bypass

**Impact:** Security vulnerabilities, lack of support, technical debt

**Recommendation:**

**Short-term:**
- Upgrade to AngularJS 1.8.3 (final version)
- Apply security patches

**Long-term:**
- Migrate to modern framework (Angular 15+, React, Vue)
- Plan incremental migration
- Use Angular compatibility layer during transition

**Migration Path:**
1. Audit component dependencies
2. Create migration plan
3. Implement new components in modern framework
4. Gradual replacement of old components
5. Final cutover

---

### 4. Hardcoded Magic Numbers

**Location:** Multiple files

**Examples:**

`NetworkController.scala:46:`
```scala
private val numberOfNeighbors = 200
```

`DocumentController.scala:47:`
```scala
private val defaultPageSize = 50
```

`app/models/services/EntityService.scala:various lines:`
```scala
val limit = 2000  // Entity query limit
```

**Issues:**
- No centralized configuration
- Difficult to tune for different deployments
- Requires recompilation to change
- No per-collection customization

**Recommendation:**

**Move to configuration file:**

```scala
// conf/application.conf
newsleak {
  network.maxNeighbors = 200
  documents.defaultPageSize = 50
  entities.queryLimit = 2000
  search.maxResults = 10000
}

// In code
class NetworkController @Inject()(config: Configuration) {
  private val numberOfNeighbors = config.get[Int]("newsleak.network.maxNeighbors")
}
```

---

### 5. Missing Input Validation

**Location:** All controllers

**Description:**
Limited validation of query parameters before passing to services.

**Examples:**

`NetworkController.scala` - No validation:
```scala
def induceSubgraph(id: Long, etype: Option[String]) = Action {
  // id could be negative, etype could be invalid
  val network = networkService.createNetwork(id, etype)
  Ok(Json.toJson(network))
}
```

**Risk:**
- SQL injection (mitigated by parameterized queries)
- Elasticsearch injection
- Denial of service via expensive queries
- Invalid data causing exceptions

**Recommendation:**

**Add validation layer:**

```scala
// app/validators/RequestValidator.scala
object RequestValidator {
  def validateEntityId(id: Long): Either[String, Long] = {
    if (id <= 0) Left("Entity ID must be positive")
    else Right(id)
  }

  def validateEntityType(etype: String): Either[String, String] = {
    val validTypes = Set("PER", "ORG", "LOC", "MISC")
    if (validTypes.contains(etype)) Right(etype)
    else Left(s"Invalid entity type: $etype")
  }

  def validatePageSize(size: Int): Either[String, Int] = {
    if (size < 1 || size > 1000) Left("Page size must be 1-1000")
    else Right(size)
  }
}

// In controller
def induceSubgraph(id: Long, etype: Option[String]) = Action {
  val validated = for {
    validId <- validateEntityId(id)
    validType <- etype.map(validateEntityType).getOrElse(Right(None))
  } yield (validId, validType)

  validated match {
    case Right((id, etype)) =>
      val network = networkService.createNetwork(id, etype)
      Ok(Json.toJson(network))
    case Left(error) =>
      BadRequest(Json.obj("error" -> error))
  }
}
```

---

### 6. Incomplete Documentation

**Location:** Service layer classes

**Description:**
Many service implementations lack detailed Scaladoc.

**Example - `EntityService.scala:25-26`:**
```scala
// TODO merge keywords and undo merging
// TODO
def mergeKeywords(duplicates: List[String], focal: String): String
```

**Issues:**
- Unclear parameter meanings
- No return value documentation
- Missing examples
- TODO comments instead of implementations

**Recommendation:**

**Add comprehensive Scaladoc:**

```scala
/**
 * Merges duplicate keyword entries into a single focal keyword.
 *
 * All occurrences of duplicate keywords in documents will be replaced
 * with the focal keyword. Document-keyword relationships are updated
 * and keyword co-occurrence statistics are recalculated.
 *
 * @param duplicates List of keyword strings to be merged
 * @param focal The target keyword that will replace all duplicates
 * @return Status message indicating success or failure
 * @throws IllegalArgumentException if focal keyword is empty
 * @throws SQLException if database update fails
 *
 * @example {{{
 * entityService.mergeKeywords(
 *   List("organisation", "organization"),
 *   "organization"
 * )
 * }}}
 */
def mergeKeywords(duplicates: List[String], focal: String): String
```

---

### 7. Scala Type Safety Issues

**Location:** Multiple Scala files

**Description:**
Unsafe type casting and potential null pointer exceptions.

**Example - Type casting:**
```scala
var login = request.headers.get("Authorization").toString.split(" ")(1)
```

**Issues:**
- `toString` on `Option` returns "Some(value)" or "None"
- Array indexing without bounds checking
- `asInstanceOf` used without type guards

**Recommendation:**

**Use Option properly:**

```scala
val authHeader = request.headers.get("Authorization")
authHeader match {
  case Some(header) =>
    val parts = header.split(" ")
    if (parts.length == 2 && parts(0) == "Basic") {
      val encodedCredentials = parts(1)
      // Process credentials
    } else {
      BadRequest("Invalid Authorization header format")
    }
  case None =>
    Unauthorized("Authorization header missing")
}
```

**Avoid asInstanceOf:**
```scala
// Instead of
val kwd = keywords(i).asInstanceOf[List[_]](0).toString

// Use pattern matching
keywords(i) match {
  case list: List[_] if list.nonEmpty =>
    list.head.toString
  case _ =>
    logger.warn(s"Unexpected keyword format at index $i")
    ""
}
```

---

## Potential Bugs

### 1. Missing NER Service Error Handling

**Location:** `preprocessing/src/main/java/uhh_lt/newsleak/annotator/NerMicroservice.java`

**Description:**
No timeout or retry logic for HTTP calls to NER microservice.

```java
HttpPost httpPost = new HttpPost(serviceUrl);
HttpResponse response = client.execute(httpPost);
```

**Issue:**
- Processing hangs indefinitely if NER service is unavailable
- No connection timeout configured
- No fallback mechanism
- Pipeline fails silently

**Impact:** Preprocessing pipeline stalls, data not processed

**Recommendation:**

```java
// Configure timeout
RequestConfig requestConfig = RequestConfig.custom()
    .setConnectTimeout(5000)
    .setSocketTimeout(30000)
    .build();

HttpPost httpPost = new HttpPost(serviceUrl);
httpPost.setConfig(requestConfig);

// Add retry logic
int maxRetries = 3;
int retryCount = 0;
HttpResponse response = null;

while (retryCount < maxRetries) {
    try {
        response = client.execute(httpPost);
        if (response.getStatusLine().getStatusCode() == 200) {
            break;
        }
    } catch (IOException e) {
        retryCount++;
        if (retryCount >= maxRetries) {
            logger.error("NER service unavailable after " + maxRetries + " retries");
            // Continue without NER annotations
            return;
        }
        Thread.sleep(1000 * retryCount); // Exponential backoff
    }
}
```

---

### 2. Character Encoding Issues

**Location:** Multiple preprocessing classes

**Description:**
Inconsistent UTF-8 handling may cause issues with non-Latin scripts.

**Examples:**
- CSV reader encoding not explicitly set
- Database connection character set not specified
- Elasticsearch index mapping character encoding

**Impact:** Corrupted text, incorrect entity extraction, search failures

**Recommendation:**

```java
// CSV Reader
CSVParser parser = CSVParser.parse(
    new InputStreamReader(inputStream, StandardCharsets.UTF_8),
    CSVFormat.DEFAULT.withFirstRecordAsHeader()
);

// Database connection
String dbUrl = "jdbc:postgresql://localhost/newsleak?characterEncoding=UTF-8&useUnicode=true";

// Elasticsearch mapping
{
  "settings": {
    "analysis": {
      "analyzer": {
        "default": {
          "type": "standard",
          "filter": ["lowercase", "asciifolding"]
        }
      }
    }
  }
}
```

---

### 3. MD5 Hash Collisions in Metadata Index

**Location:** `preprocessing/desc/postgresIndices.sql:31`

**Description:**
Using MD5 hash for metadata value indexing.

```sql
CREATE INDEX "Metadata_Value_md5_idx" ON metadata USING btree (md5(value));
```

**Issue:**
- MD5 has known collision vulnerabilities
- Multiple values could hash to same value
- Queries using this index may return incorrect results
- Performance benefit unclear vs. text index

**Impact:** Incorrect search results, potential denial of service

**Recommendation:**

**Option 1: Use PostgreSQL full-text search:**
```sql
-- Add tsvector column
ALTER TABLE metadata ADD COLUMN value_tsv tsvector;

-- Create trigger to update tsvector
CREATE TRIGGER metadata_value_tsv_update
BEFORE INSERT OR UPDATE ON metadata
FOR EACH ROW EXECUTE FUNCTION
tsvector_update_trigger(value_tsv, 'pg_catalog.english', value);

-- Create GIN index
CREATE INDEX metadata_value_tsv_idx ON metadata USING gin(value_tsv);

-- Query
SELECT * FROM metadata WHERE value_tsv @@ to_tsquery('search & term');
```

**Option 2: Use better hash:**
```sql
CREATE INDEX "Metadata_Value_sha256_idx"
ON metadata USING btree (encode(digest(value, 'sha256'), 'hex'));
```

**Option 3: Remove hash index, use B-tree:**
```sql
CREATE INDEX "Metadata_Value_idx" ON metadata (value text_pattern_ops);
```

---

### 4. Outdated Elasticsearch Version (2.3.5)

**Location:** `build.sbt:16`

**Description:**
Using Elasticsearch 2.3.5 released in 2016, End-of-Life since 2019.

```scala
"org.elasticsearch" % "elasticsearch" % "2.3.5"
```

**Known Vulnerabilities:**
- **CVE-2020-7009:** Path traversal vulnerability
- **CVE-2015-5531:** Directory traversal in snapshot API
- **CVE-2015-4165:** Groovy scripting sandbox bypass

**Issues:**
- No security updates for 6+ years
- Transport client deprecated and removed in ES 8.x
- Missing modern features (runtime fields, SQL, etc.)

**Impact:** Security vulnerabilities, lack of support, compatibility issues

**Recommendation:**

**Upgrade to Elasticsearch 8.x:**

1. **Update dependency:**
```scala
// build.sbt
libraryDependencies ++= Seq(
  "co.elastic.clients" % "elasticsearch-java" % "8.11.0",
  "com.fasterxml.jackson.core" % "jackson-databind" % "2.15.0"
)
```

2. **Migrate from Transport Client to REST Client:**
```scala
// Old (Transport Client)
val client = TransportClient.builder().build()
  .addTransportAddress(new InetSocketTransportAddress(
    InetAddress.getByName("localhost"), 9300))

// New (REST Client)
val client = new ElasticsearchClient(
  new RestClientTransport(
    RestClient.builder(
      new HttpHost("localhost", 9200, "http")
    ).build(),
    new JacksonJsonpMapper()
  )
)
```

3. **Update queries:**
- Query DSL largely compatible
- Update aggregation syntax
- Test all queries

4. **Migration path:**
- Test with ES 7.x first (Transport client still available)
- Update index mappings
- Migrate to REST client
- Upgrade to ES 8.x

---

### 5. Outdated Play Framework

**Location:** Implicit in `build.sbt`

**Description:**
Using Play Framework 2.x (appears to be 2.5 or earlier based on syntax).

**Issues:**
- Play 2.5 End-of-Life: November 2018
- Known security vulnerabilities
- Incompatible with modern Scala versions
- Missing security features from newer versions

**Recommendation:**

**Upgrade to Play 2.8 or 2.9:**

1. **Update build.sbt:**
```scala
lazy val root = (project in file("."))
  .enablePlugins(PlayScala)
  .settings(
    scalaVersion := "2.13.12",
    libraryDependencies ++= Seq(
      guice,
      jdbc,
      "com.typesafe.play" %% "play" % "2.9.0"
    )
  )
```

2. **Update deprecated APIs:**
- `Action.async` instead of `Action.apply`
- Dependency injection with Guice
- New forms and validation API

3. **Test thoroughly:**
- Routing still compatible
- Template syntax largely unchanged
- Configuration format compatible

---

### 6. Joda-Time Deprecation

**Location:** `app/util/DateUtils.scala`

**Description:**
Using Joda-Time library which is deprecated in favor of `java.time` API.

**Issue:**
- Joda-Time in maintenance mode since Java 8
- `java.time` is now standard (JSR 310)
- Future compatibility concerns

**Recommendation:**

**Migrate to java.time:**

```scala
// Old (Joda-Time)
import org.joda.time.DateTime
import org.joda.time.format.DateTimeFormat

val formatter = DateTimeFormat.forPattern("yyyy-MM-dd")
val date = DateTime.parse(dateStr, formatter)

// New (java.time)
import java.time.LocalDateTime
import java.time.format.DateTimeFormatter

val formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd")
val date = LocalDateTime.parse(dateStr, formatter)
```

**Benefits:**
- Better immutability
- Thread-safe by default
- Better API design
- Part of JDK (no external dependency)

---

## Dependency Vulnerabilities

### Critical Dependencies to Update

| Dependency | Current | Latest | Known CVEs |
|-----------|---------|--------|-----------|
| Elasticsearch | 2.3.5 | 8.11.0 | CVE-2020-7009, CVE-2015-5531 |
| AngularJS | 1.4.14 | 1.8.3 | CVE-2020-7676, CVE-2019-10768 |
| Play Framework | ~2.5 | 2.9.0 | Multiple |
| PostgreSQL JDBC | 9.4-1206 | 42.7.0 | CVE-2022-31197 |
| Apache UIMA | 2.10.2 | 3.5.0 | None critical |
| OpenNLP | 1.8.3 | 2.3.0 | None critical |
| Commons IO | 2.4 | 2.15.0 | None critical |

### Recommended Update Priority

1. **Immediate (Security Critical):**
   - Elasticsearch 2.3.5 → 8.x
   - AngularJS 1.4.14 → 1.8.3 (then plan React/Angular migration)
   - PostgreSQL JDBC driver

2. **High Priority:**
   - Play Framework to 2.8+
   - Apache HttpComponents
   - Jackson dependencies

3. **Medium Priority:**
   - Apache UIMA to 3.x
   - OpenNLP to 2.x
   - Other library updates

---

## Testing Recommendations

### Security Testing

1. **Static Analysis:**
   - Use FindBugs/SpotBugs for Scala code
   - ESLint with security plugin for JavaScript
   - OWASP Dependency Check for vulnerable libraries

2. **Dynamic Analysis:**
   - OWASP ZAP for web vulnerability scanning
   - Burp Suite for API testing
   - SQL injection testing
   - XSS payload testing

3. **Penetration Testing:**
   - Authentication bypass attempts
   - Session management testing
   - Authorization testing
   - Input validation testing

### Automated Security Scanning

**GitHub Actions workflow:**

```yaml
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: OWASP Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'newsleak'
          path: '.'
          format: 'HTML'

      - name: Upload Results
        uses: actions/upload-artifact@v2
        with:
          name: dependency-check-report
          path: dependency-check-report.html
```

---

## Summary and Prioritized Action Plan

### Immediate Actions (Week 1)

1. ✅ **Change all default credentials**
2. ✅ **Add HTTPS enforcement**
3. ✅ **Rotate Play Framework secret key**
4. ✅ **Update PostgreSQL JDBC driver**
5. ✅ **Add rate limiting to login**

### Short-term (Month 1)

1. ✅ **Upgrade AngularJS to 1.8.3**
2. ✅ **Add input validation layer**
3. ✅ **Implement comprehensive error handling**
4. ✅ **Add CORS and CSRF protection**
5. ✅ **Fix XSS vulnerabilities**
6. ✅ **Add NER service timeouts and retries**

### Medium-term (Quarter 1)

1. ✅ **Upgrade Elasticsearch to 7.x then 8.x**
2. ✅ **Migrate to REST client from Transport client**
3. ✅ **Upgrade Play Framework to 2.8+**
4. ✅ **Implement proper authentication (JWT/OAuth)**
5. ✅ **Add comprehensive test suite**
6. ✅ **Database permission segregation**

### Long-term (Year 1)

1. ✅ **Migrate frontend to modern framework (Angular/React)**
2. ✅ **Implement CI/CD with security scanning**
3. ✅ **Add monitoring and alerting**
4. ✅ **Performance optimization**
5. ✅ **Comprehensive security audit**
6. ✅ **Documentation overhaul**

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Severity Levels:** Critical (2) | High (2) | Medium (3) | Low (2)
