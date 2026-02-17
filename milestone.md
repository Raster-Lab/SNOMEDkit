# SNOMEDkit - Development Milestones

This document outlines the complete development plan for SNOMEDkit, organized into phases with clear deliverables and timelines. SNOMEDkit provides a dual-language toolkit (Swift 6.2 and Java) for easy access and integration of SNOMED CT in healthcare applications, with support for country-specific extensions, multi-language descriptions, and RTL script rendering.

---

## Phase 0: Foundation & Planning (Weeks 1-3)

### Goals
Establish project foundation, dual-language architecture, and development infrastructure for both Swift and Java implementations sharing a similar API contract.

### Milestones

#### 0.1 Project Setup & Infrastructure
- [ ] Create GitHub repository structure with dual-language layout (swift/, java/)
- [ ] Define Swift Package Manager structure for the Swift implementation
- [ ] Define Maven/Gradle project structure for the Java implementation
- [ ] Set up CI/CD pipeline (GitHub Actions) for both Swift and Java builds
- [ ] Configure code coverage and quality tools (SwiftLint, Checkstyle/SpotBugs)
- [ ] Set up documentation generation (DocC for Swift, Javadoc for Java)
- [ ] Establish coding standards for both languages

#### 0.2 Architecture Design
- [ ] Define shared API contract between Swift and Java implementations
- [ ] Design memory-efficient SNOMED CT concept storage strategies
- [ ] Plan actor-based concurrency model for Swift 6.2 strict concurrency
- [ ] Plan thread-safe concurrency model for Java (java.util.concurrent)
- [ ] Define error handling strategy for both languages
- [ ] Design logging and debugging infrastructure
- [ ] Create performance benchmarking framework for RF2 import and concept lookup

#### 0.3 SNOMED CT Standards Analysis
- [ ] Deep dive into RF2 (Release Format 2) specification and file structure
- [ ] Analyze RF2 release types: Full, Snapshot, and Delta
- [ ] Document SCTID (SNOMED CT Identifier) structure and check-digit algorithm
- [ ] Study concept model: FSN, Preferred Terms, Synonyms, and Definitions
- [ ] Analyze SNOMED CT hierarchies (Clinical finding, Procedure, Body structure, Organism, Substance, Pharmaceutical/biologic product, Specimen, etc.)
- [ ] Document effectiveTime (YYYYMMDD) and moduleId versioning semantics
- [ ] Evaluate upcoming FSN max length extension from 255 to 4096 characters (July 2026)
- [ ] Create test data sets from publicly available SNOMED CT sample files

#### 0.4 Extension & Localization Analysis
- [ ] Study SNOMED CT International extension mechanism and namespace registry
- [ ] Analyze India Extension module (IN1000189) managed by NRCeS (snomedctnrc.in)
- [ ] Document India Drug Extension (CDCI — Common Drug Codes for India) structure
- [ ] Study Language Reference Set mechanism for multi-language support
- [ ] Analyze RTL (right-to-left) script requirements for Hindi, Arabic, Hebrew descriptions
- [ ] Evaluate DICOMKit (Raster-Lab/DICOMKit) integration requirements for Swift

### Deliverables
- Complete dual-language project skeleton with SPM and Maven/Gradle configuration
- Shared API contract specification document
- Architecture documentation covering both Swift and Java designs
- SNOMED CT standards compliance matrix
- Development guidelines for both languages

---

## Phase 1: Shared API Design & Core Data Model (Weeks 4-8)

### Goals
Define the shared API contract between Swift and Java implementations, and build the core SNOMED CT data model (Concept, Description, Relationship, RefSet) in both languages.

### Milestones

#### 1.1 API Contract Definition (Weeks 4-5)
- [ ] Define shared protocol/interface for SNOMED CT terminology services
- [ ] Specify common method signatures for concept lookup, search, and navigation
- [ ] Design consistent error types and error codes across both languages
- [ ] Define common result types (ConceptResult, SearchResult, HierarchyResult)
- [ ] Create API versioning strategy
- [ ] Document API contract in language-agnostic specification format

**Deliverables**: Language-agnostic API specification document

#### 1.2 Core Concept Model — Swift (Week 5)
- [ ] Implement `SCTConcept` struct with SCTID, active status, moduleId, effectiveTime
- [ ] Implement `SCTDescription` struct with typeId, term, languageCode, caseSignificance
- [ ] Implement `SCTRelationship` struct with sourceId, destinationId, typeId, characteristicType
- [ ] Create `SCTIdentifier` value type with check-digit validation (Verhoeff algorithm)
- [ ] Implement Sendable conformance for all core types (Swift 6.2 strict concurrency)
- [ ] Optimize for value semantics and copy-on-write where appropriate
- [ ] Support FSN lengths up to 4096 characters for forward compatibility

**Deliverables**: Core Swift data model with unit tests

#### 1.3 Core Concept Model — Java (Week 6)
- [ ] Implement `SCTConcept` class with SCTID, active status, moduleId, effectiveTime
- [ ] Implement `SCTDescription` class with typeId, term, languageCode, caseSignificance
- [ ] Implement `SCTRelationship` class with sourceId, destinationId, typeId, characteristicType
- [ ] Create `SCTIdentifier` class with check-digit validation (Verhoeff algorithm)
- [ ] Implement immutable/thread-safe design patterns (final fields, unmodifiable collections)
- [ ] Add equals/hashCode/toString for all model classes
- [ ] Support FSN lengths up to 4096 characters for forward compatibility

**Deliverables**: Core Java data model with unit tests

#### 1.4 Reference Set Model — Swift (Week 7)
- [ ] Implement `SCTRefSet` protocol for generic reference set handling
- [ ] Create `SCTSimpleRefSet` for basic concept membership
- [ ] Implement `SCTLanguageRefSet` for language/dialect preferences
- [ ] Create `SCTAttributeValueRefSet` for concept attribute overrides
- [ ] Implement `SCTAssociationRefSet` for concept associations (REPLACED BY, SAME AS)
- [ ] Add Codable conformance for serialization

**Deliverables**: Complete Swift reference set model with unit tests

#### 1.5 Reference Set Model — Java (Week 7)
- [ ] Implement `SCTRefSet` interface for generic reference set handling
- [ ] Create `SCTSimpleRefSet` for basic concept membership
- [ ] Implement `SCTLanguageRefSet` for language/dialect preferences
- [ ] Create `SCTAttributeValueRefSet` for concept attribute overrides
- [ ] Implement `SCTAssociationRefSet` for concept associations (REPLACED BY, SAME AS)
- [ ] Add Jackson/Gson serialization support

**Deliverables**: Complete Java reference set model with unit tests

#### 1.6 Shared Constants & Metadata (Week 8)
- [ ] Define SNOMED CT metadata constants (root concept 138875005, IS A 116680003, etc.)
- [ ] Create hierarchy top-level concept identifiers for both languages
- [ ] Implement SNOMED CT namespace registry with known namespaces (0 = International, 1000189 = India, etc.)
- [ ] Define description type constants (FSN = 900000000000003001, Synonym = 900000000000013009)
- [ ] Create module identifier constants (International = 900000000000207008, India = IN1000189)
- [ ] Build release metadata model for effectiveTime tracking

**Deliverables**: Shared constants and metadata types for both Swift and Java

---

## Phase 2: RF2 Release File Parser (Weeks 9-14)

### Goals
Build streaming RF2 (Release Format 2) parsers for both Swift and Java, supporting Full, Snapshot, and Delta release types with efficient import pipelines.

### Milestones

#### 2.1 RF2 File Format Handler — Swift (Weeks 9-10)
- [ ] Implement streaming tab-delimited UTF-8 file reader with low memory footprint
- [ ] Create RF2 header parser for column identification and validation
- [ ] Build `RF2ConceptParser` for sct2_Concept files
- [ ] Build `RF2DescriptionParser` for sct2_Description files
- [ ] Build `RF2RelationshipParser` for sct2_Relationship (stated and inferred)
- [ ] Build `RF2RefSetParser` for der2_* reference set files
- [ ] Implement async/await streaming for Swift 6.2 concurrency
- [ ] Add progress reporting and cancellation support

**Deliverables**: Complete Swift RF2 file parser with streaming support

#### 2.2 RF2 File Format Handler — Java (Weeks 10-11)
- [ ] Implement streaming tab-delimited UTF-8 file reader using BufferedReader
- [ ] Create RF2 header parser for column identification and validation
- [ ] Build `RF2ConceptParser` for sct2_Concept files
- [ ] Build `RF2DescriptionParser` for sct2_Description files
- [ ] Build `RF2RelationshipParser` for sct2_Relationship (stated and inferred)
- [ ] Build `RF2RefSetParser` for der2_* reference set files
- [ ] Implement java.util.stream-based streaming for efficient processing
- [ ] Add progress reporting and cancellation support via CompletableFuture

**Deliverables**: Complete Java RF2 file parser with streaming support

#### 2.3 Release Type Processing (Week 12)
- [ ] Implement Full release loading strategy (all historical states)
- [ ] Implement Snapshot release loading strategy (latest state only)
- [ ] Implement Delta release loading strategy (changes since last release)
- [ ] Create release type auto-detection from file naming conventions
- [ ] Build release manifest parser for release package metadata
- [ ] Validate effectiveTime ordering and module consistency

**Deliverables**: Support for all three RF2 release types in both languages

#### 2.4 Import Pipeline — Swift (Week 13)
- [ ] Create `RF2ImportPipeline` actor for orchestrated multi-file import
- [ ] Implement file discovery from release package directory structure
- [ ] Build concept-description-relationship linking during import
- [ ] Create reference set attachment to concept graph
- [ ] Implement import validation with error reporting and recovery
- [ ] Add configurable import filters (module, effectiveTime range)
- [ ] Optimize memory usage with batch processing and release of parsed rows

**Deliverables**: Production-ready Swift RF2 import pipeline

#### 2.5 Import Pipeline — Java (Week 13)
- [ ] Create `RF2ImportPipeline` class for orchestrated multi-file import
- [ ] Implement file discovery from release package directory structure
- [ ] Build concept-description-relationship linking during import
- [ ] Create reference set attachment to concept graph
- [ ] Implement import validation with error reporting and recovery
- [ ] Add configurable import filters (module, effectiveTime range)
- [ ] Optimize memory usage with batch processing and garbage collection hints

**Deliverables**: Production-ready Java RF2 import pipeline

#### 2.6 Delta Processing & Version Management (Week 14)
- [ ] Implement delta merge strategy for incremental updates
- [ ] Create version history tracking per concept using effectiveTime
- [ ] Build module dependency resolution for extension deltas
- [ ] Implement concept inactivation and historical association handling
- [ ] Create rollback capability for failed delta imports
- [ ] Add delta validation against existing Snapshot state

**Deliverables**: Incremental update system for both Swift and Java

---

## Phase 3: Terminology Services (Weeks 15-20)

### Goals
Build core terminology services: concept lookup, hierarchy navigation, search/query, ECL (Expression Constraint Language) evaluation, and subsumption testing.

### Milestones

#### 3.1 Concept Lookup Service (Weeks 15-16)
- [ ] Implement SCTID-based concept retrieval in Swift (actor-isolated, O(1) lookup)
- [ ] Implement SCTID-based concept retrieval in Java (ConcurrentHashMap-backed, O(1) lookup)
- [ ] Create FSN and Preferred Term resolution with language preference
- [ ] Build synonym retrieval for a given concept and language
- [ ] Implement concept active/inactive status checking with historical association follow
- [ ] Add batch concept lookup for bulk operations
- [ ] Create concept detail view with all descriptions, relationships, and reference set memberships

**Deliverables**: Fast concept lookup service in both languages

#### 3.2 Hierarchy Navigation (Weeks 16-17)
- [ ] Implement IS A relationship traversal (parents and children)
- [ ] Build transitive closure computation for ancestor/descendant queries
- [ ] Create depth-first and breadth-first hierarchy walkers
- [ ] Implement concept path-to-root computation
- [ ] Build lowest common ancestor (LCA) algorithm
- [ ] Create hierarchy statistics (depth, width, concept count per subtree)
- [ ] Optimize transitive closure with pre-computed caches

**Deliverables**: Complete hierarchy navigation API in both languages

#### 3.3 Search & Query (Weeks 17-18)
- [ ] Implement description-based text search with tokenization
- [ ] Build prefix search for type-ahead/autocomplete use cases
- [ ] Create fuzzy matching for approximate term lookup
- [ ] Implement search filtering by hierarchy, module, language, and active status
- [ ] Build search result ranking with relevance scoring
- [ ] Add search result pagination and configurable result limits
- [ ] Optimize search with inverted index data structures

**Deliverables**: Full-text search engine for SNOMED CT descriptions in both languages

#### 3.4 Expression Constraint Language (ECL) (Weeks 18-19)
- [ ] Implement ECL lexer/tokenizer for expression parsing
- [ ] Build ECL parser for constraint expressions
- [ ] Implement descendant of (`<`) and self-or-descendant (`<<`) operators
- [ ] Implement ancestor of (`>`) and self-or-ancestor (`>>`) operators
- [ ] Build attribute constraint evaluation (dot notation, refinement)
- [ ] Implement conjunction (AND), disjunction (OR), and exclusion (MINUS) operators
- [ ] Create ECL result set evaluation with lazy iteration
- [ ] Add ECL expression validation and error reporting

**Deliverables**: ECL evaluator conforming to SNOMED CT ECL specification in both languages

#### 3.5 Subsumption Testing (Week 19)
- [ ] Implement `isA(concept, ancestor)` subsumption check
- [ ] Build equivalent concept detection
- [ ] Create subsumption-based concept set filtering
- [ ] Implement classification result comparison
- [ ] Add batch subsumption testing for concept lists
- [ ] Optimize with transitive closure pre-computation

**Deliverables**: Subsumption testing API in both languages

#### 3.6 Terminology Service Façade (Week 20)
- [ ] Create unified `SNOMEDTerminologyService` protocol/interface
- [ ] Wire all sub-services (lookup, hierarchy, search, ECL, subsumption)
- [ ] Implement service lifecycle management (initialization, warm-up, shutdown)
- [ ] Add caching layer with configurable TTL and eviction policies
- [ ] Create health check and diagnostic endpoints
- [ ] Build audit logging for terminology access events

**Deliverables**: Unified terminology service façade in both languages

---

## Phase 4: Country Extensions Framework (Weeks 21-26)

### Goals
Build generic extension loading infrastructure, namespace management, module dependency resolution, and the India Extension (NRCeS) as the first concrete implementation.

### Milestones

#### 4.1 Extension Architecture (Weeks 21-22)
- [ ] Design `SCTExtension` protocol/interface for pluggable country extensions
- [ ] Create extension registry for discovering and managing loaded extensions
- [ ] Implement namespace partitioning to isolate extension content from International
- [ ] Build module dependency graph (extension module → International module)
- [ ] Create extension metadata model (country, authority, release date, version)
- [ ] Implement extension compatibility checking against International Edition versions

**Deliverables**: Generic extension architecture in both languages

#### 4.2 Extension Loading Pipeline (Weeks 22-23)
- [ ] Extend RF2 import pipeline to support extension release packages
- [ ] Implement module-aware concept merging (extension overrides International)
- [ ] Build extension description merging with language reference set priority
- [ ] Create extension relationship handling (new relationships, refinements)
- [ ] Implement reference set merging from extension packages
- [ ] Add extension-specific validation rules (namespace, module consistency)
- [ ] Handle cross-module references between extension and International content

**Deliverables**: Extension-aware RF2 import pipeline in both languages

#### 4.3 Namespace Management (Week 23)
- [ ] Implement SNOMED CT namespace registry (namespace 0 = International, 1000189 = India)
- [ ] Create SCTID namespace extraction and validation
- [ ] Build namespace-scoped queries (find concepts by namespace)
- [ ] Implement namespace isolation for multi-extension environments
- [ ] Create namespace statistics (concept count, description count per namespace)
- [ ] Add namespace metadata display and reporting

**Deliverables**: Namespace management system in both languages

#### 4.4 Module Dependency Resolution (Week 24)
- [ ] Implement module dependency declaration parsing from RF2 metadata
- [ ] Build dependency graph with topological ordering
- [ ] Create module load-order resolution for multi-module environments
- [ ] Implement circular dependency detection and error reporting
- [ ] Build module version compatibility checking
- [ ] Create module activation/deactivation with cascading rules

**Deliverables**: Module dependency resolution engine in both languages

#### 4.5 India Extension — NRCeS (Weeks 25-26)
- [ ] Implement India Extension loader for NRCeS releases (module ID: IN1000189)
- [ ] Parse India-specific concept additions and descriptions
- [ ] Handle Hindi-language descriptions from India Language Reference Set
- [ ] Import India-specific reference sets (simple, attribute value)
- [ ] Create India Extension configuration and metadata (snomedctnrc.in)
- [ ] Build integration tests with sample India Extension data
- [ ] Document India Extension setup and usage

**Deliverables**: Working India Extension support in both languages

#### 4.6 Extension Testing & Validation (Week 26)
- [ ] Create extension conformance test suite
- [ ] Build extension validation against SNOMED International guidelines
- [ ] Implement extension content quality checks (orphan concepts, missing descriptions)
- [ ] Create extension comparison tools (diff between extension versions)
- [ ] Add extension statistics dashboard (coverage, overlap with International)
- [ ] Document extension development guidelines for future country extensions

**Deliverables**: Extension validation and testing framework

---

## Phase 5: India Drug Extension (CDCI) (Weeks 27-32)

### Goals
Implement the India Drug Extension for SNOMED CT (Common Drug Codes for India / CDCI), covering drug models, dose forms, ingredients, brand/generic mapping, and NLEM integration.

### Milestones

#### 5.1 Drug Concept Model (Weeks 27-28)
- [ ] Implement pharmaceutical/biologic product hierarchy model
- [ ] Create `CDCIDrug` model with active ingredient, strength, dose form
- [ ] Build clinical drug vs. branded drug concept distinction
- [ ] Implement drug grouping (Virtual Therapeutic Moiety, Virtual Medicinal Product)
- [ ] Create dose form hierarchy (oral, injectable, topical, etc.)
- [ ] Model unit of presentation and unit of measurement
- [ ] Map CDCI drug model to SNOMED CT pharmaceutical product hierarchy

**Deliverables**: CDCI drug data model in both languages

#### 5.2 Ingredient & Substance Mapping (Weeks 28-29)
- [ ] Implement active ingredient model with substance links
- [ ] Build ingredient strength representation (numerator/denominator, concentration)
- [ ] Create multi-ingredient drug composition model
- [ ] Implement substance hierarchy navigation for ingredient classification
- [ ] Build ingredient equivalence checking (generic vs. brand substance mapping)
- [ ] Create ingredient search and lookup services

**Deliverables**: Ingredient and substance model in both languages

#### 5.3 Brand/Generic Drug Mapping (Weeks 29-30)
- [ ] Implement brand name to generic drug mapping
- [ ] Create generic drug to brand alternatives lookup
- [ ] Build drug formulation comparison (same generic, different brands)
- [ ] Implement manufacturer/market authorization holder model
- [ ] Create drug cost comparison support using CDCI pricing data
- [ ] Add drug availability status tracking

**Deliverables**: Brand/generic mapping service in both languages

#### 5.4 NLEM Integration (Week 30)
- [ ] Implement National List of Essential Medicines (NLEM) concept set
- [ ] Create NLEM membership checking for drug concepts
- [ ] Build NLEM category classification (P, S, T categories)
- [ ] Implement NLEM version tracking (latest NLEM edition support)
- [ ] Create NLEM-filtered drug search and lookup
- [ ] Add NLEM coverage reporting and statistics

**Deliverables**: NLEM integration in both languages

#### 5.5 Government Drug Program Support (Weeks 31-32)
- [ ] Implement Jan Aushadhi Yojana drug list integration
- [ ] Create AMRIT (Affordable Medicines and Reliable Implants for Treatment) mapping
- [ ] Build Telemedicine Practice Guidelines drug list support
- [ ] Implement HIV treatment drug list (ART regimen) mapping
- [ ] Create COVID-19 treatment protocol drug list mapping
- [ ] Add program-specific drug search and filtering
- [ ] Build cross-program drug availability lookup

**Deliverables**: Government drug program integration in both languages

#### 5.6 Drug Extension Testing & Validation (Week 32)
- [ ] Create drug model conformance test suite against CDCI specifications
- [ ] Build drug-ingredient relationship validation
- [ ] Implement dose form hierarchy consistency checking
- [ ] Create drug interaction placeholder framework (future extension point)
- [ ] Add drug data quality reporting (completeness, consistency)
- [ ] Document CDCI integration guide with examples

**Deliverables**: CDCI validation framework and documentation

---

## Phase 6: Multi-Language & RTL Support (Weeks 33-37)

### Goals
Implement multi-language description support, language reference set handling, BiDi (bidirectional) text handling, and RTL script support for Hindi, Arabic, Hebrew, and other right-to-left scripts.

### Milestones

#### 6.1 Language Reference Set Engine (Weeks 33-34)
- [ ] Implement Language Reference Set parser and in-memory store
- [ ] Create language preference configuration (ordered list of preferred languages)
- [ ] Build preferred term resolution using language reference set acceptability
- [ ] Implement fallback chain: preferred language → English (US) → FSN
- [ ] Create language-specific description filtering API
- [ ] Support multiple simultaneous language reference sets (e.g., en-US, en-GB, hi-IN, ar-SA)
- [ ] Handle description acceptability values (PREFERRED, ACCEPTABLE)

**Deliverables**: Language reference set engine in both languages

#### 6.2 Multi-Language Description Support (Weeks 34-35)
- [ ] Create multi-language concept display with configurable language priority
- [ ] Implement description translation pair lookup (concept in language A → language B)
- [ ] Build language coverage analysis (percentage of concepts with descriptions in each language)
- [ ] Create missing translation detection and reporting
- [ ] Implement language-specific search (search within a single language's descriptions)
- [ ] Add language metadata display (language name, script, directionality)

**Deliverables**: Multi-language description handling in both languages

#### 6.3 BiDi Text & RTL Rendering Support — Swift (Week 35)
- [ ] Implement Unicode BiDi algorithm integration for description display
- [ ] Create RTL-aware string formatting for Hindi (Devanagari), Arabic, and Hebrew scripts
- [ ] Build mixed-directionality text handling (LTR codes + RTL descriptions)
- [ ] Implement proper BiDi isolation for SCTID display within RTL text
- [ ] Create RTL-aware search result highlighting
- [ ] Add platform-specific RTL rendering hints for Apple frameworks (NSAttributedString, SwiftUI)

**Deliverables**: RTL text handling for Swift platform

#### 6.4 BiDi Text & RTL Rendering Support — Java (Week 36)
- [ ] Implement Unicode BiDi algorithm integration using java.text.Bidi
- [ ] Create RTL-aware string formatting for Hindi (Devanagari), Arabic, and Hebrew scripts
- [ ] Build mixed-directionality text handling (LTR codes + RTL descriptions)
- [ ] Implement proper BiDi isolation for SCTID display within RTL text
- [ ] Create RTL-aware search result highlighting
- [ ] Add Java Swing / JavaFX RTL layout support utilities

**Deliverables**: RTL text handling for Java platform

#### 6.5 Hindi & Indic Script Support (Week 36)
- [ ] Implement Hindi (Devanagari script) description rendering
- [ ] Handle Devanagari combining characters and ligatures
- [ ] Create transliteration utilities (Devanagari ↔ Latin)
- [ ] Build Hindi-specific search with diacritical normalization
- [ ] Implement Devanagari sort order (Unicode collation)
- [ ] Test with India Extension Hindi descriptions

**Deliverables**: Hindi/Indic script support in both languages

#### 6.6 Localization Testing & Validation (Week 37)
- [ ] Create multi-language test data sets (English, Hindi, Arabic, Hebrew, Spanish)
- [ ] Build automated RTL rendering validation tests
- [ ] Implement character encoding round-trip tests (UTF-8, UTF-16, UTF-32)
- [ ] Create visual regression tests for BiDi text display
- [ ] Add language reference set conformance tests
- [ ] Document multi-language and RTL integration guidelines

**Deliverables**: Multi-language and RTL validation framework

---

## Phase 7: Swift Platform Implementation (Weeks 38-46)

### Goals
Build the Swift 6.2 platform implementation with strict concurrency, Core Data persistence, SPM packaging, Apple framework integration (HealthKit, etc.), DICOMKit integration, and platform conditional compilation for Linux compatibility.

### Milestones

#### 7.1 Swift 6.2 Strict Concurrency (Weeks 38-39)
- [ ] Audit all types for Sendable conformance under strict concurrency checking
- [ ] Convert terminology services to actor-based isolation (`SNOMEDServiceActor`)
- [ ] Implement async/await APIs for RF2 import, search, and concept lookup
- [ ] Create structured concurrency with TaskGroup for parallel import operations
- [ ] Implement AsyncSequence for streaming RF2 parsing results
- [ ] Add `@MainActor` annotations for UI-bound APIs
- [ ] Verify zero data races under complete strict concurrency mode
- [ ] Use typed throws for precise error handling

**Deliverables**: Fully strict-concurrency-compliant Swift implementation

#### 7.2 Core Data Persistence (Weeks 39-41)
- [ ] Design Core Data model for SNOMED CT concepts, descriptions, relationships
- [ ] Implement `NSManagedObject` subclasses for SCTConcept, SCTDescription, SCTRelationship
- [ ] Create Core Data store initialization and migration framework
- [ ] Build batch import using `NSBatchInsertRequest` for RF2 data loading
- [ ] Implement fetch request templates for common queries (concept by SCTID, search by term)
- [ ] Create background context management for concurrent read/write
- [ ] Add persistent store coordinator configuration (SQLite, in-memory for tests)
- [ ] Implement Core Data → model object mapping layer

**Deliverables**: Core Data persistence layer for Apple platforms

#### 7.3 SPM Package Configuration (Week 41)
- [ ] Structure Package.swift with modular targets (SNOMEDCore, SNOMERF2, SNOMEDServices, SNOMEDExtensions, SNOMEDCDCI)
- [ ] Define platform availability annotations (macOS 14+, iOS 17+, visionOS 1+)
- [ ] Create Linux-compatible target conditionals (#if canImport(CoreData), #if canImport(HealthKit))
- [ ] Add dependency declarations (swift-collections, swift-algorithms where needed)
- [ ] Configure test targets with sample RF2 data resources
- [ ] Create package documentation catalog (DocC)
- [ ] Set up cross-platform build verification (macOS + Linux)

**Deliverables**: Published SPM package with modular structure

#### 7.4 Apple Framework Integration — HealthKit (Weeks 42-43)
- [ ] Create HealthKit clinical record mapping from SNOMED CT concepts
- [ ] Implement HKClinicalType to SNOMED CT concept mapping
- [ ] Build SNOMED CT coded diagnosis → HKCondition integration
- [ ] Create medication concept → HKMedicationDosage mapping via CDCI
- [ ] Implement CDA/FHIR clinical document SNOMED CT code extraction (via HealthKit clinical records)
- [ ] Add HealthKit authorization and privacy handling
- [ ] Gate all HealthKit code behind `#if canImport(HealthKit)` for Linux compatibility

**Deliverables**: HealthKit integration on Apple platforms (conditional)

#### 7.5 DICOMKit Integration (Weeks 43-44)
- [ ] Create SNOMED CT coded entry support for DICOM Structured Reports (SR)
- [ ] Implement DICOM SR concept name → SNOMED CT concept resolution
- [ ] Build DICOM coded entry creation from SNOMED CT concepts
- [ ] Create SNOMED CT anatomy concept → DICOM Body Part mapping
- [ ] Implement clinical finding codes for DICOM SR content items
- [ ] Add DICOMKit (Raster-Lab/DICOMKit) package dependency and integration tests
- [ ] Document DICOMKit + SNOMEDkit combined usage patterns

**Deliverables**: DICOMKit integration layer

#### 7.6 Platform Conditional Compilation (Weeks 45-46)
- [ ] Implement `#if canImport(Foundation)` guards for Apple-only Foundation APIs
- [ ] Create `#if canImport(CoreData)` wrapper for persistence layer (Apple vs. file-based fallback)
- [ ] Build `#if os(Linux)` alternative implementations for non-Apple platforms
- [ ] Implement Linux-compatible file I/O using swift-system or POSIX APIs
- [ ] Create Linux-compatible in-memory store as Core Data alternative
- [ ] Add Linux CI/CD pipeline verification (Ubuntu, Amazon Linux)
- [ ] Test full functionality on Linux without Apple framework dependencies
- [ ] Document platform-specific feature availability matrix

**Deliverables**: Cross-platform Swift implementation (macOS/iOS/visionOS + Linux)

---

## Phase 8: Java Platform Implementation (Weeks 47-54)

### Goals
Build the Java platform implementation with Maven/Gradle project structure, JDBC-based persistence, cross-platform compatibility, and Spring Boot integration examples.

### Milestones

#### 8.1 Maven/Gradle Project Setup (Week 47)
- [ ] Create multi-module Maven project (snomedkit-core, snomedkit-rf2, snomedkit-services, snomedkit-extensions, snomedkit-cdci)
- [ ] Configure Gradle build as alternative build system
- [ ] Set up JUnit 5 test framework with Mockito
- [ ] Configure JaCoCo code coverage reporting
- [ ] Add Checkstyle and SpotBugs static analysis
- [ ] Create CI/CD pipeline for Java builds (JDK 17+, JDK 21)
- [ ] Set up Maven Central / Sonatype deployment configuration

**Deliverables**: Production-ready Java build infrastructure

#### 8.2 JDBC Persistence Layer (Weeks 48-49)
- [ ] Design database schema for SNOMED CT concepts, descriptions, relationships, reference sets
- [ ] Implement JDBC-based DAO (Data Access Object) layer with connection pooling (HikariCP)
- [ ] Create batch insert operations for efficient RF2 import (JDBC batch statements)
- [ ] Build prepared statement templates for common queries
- [ ] Implement database schema migration framework (Flyway/Liquibase)
- [ ] Support multiple databases: H2 (embedded), PostgreSQL, MySQL
- [ ] Create in-memory H2 store for testing
- [ ] Add connection pool configuration and monitoring

**Deliverables**: JDBC persistence layer with multi-database support

#### 8.3 Cross-Platform Persistence (Weeks 49-50)
- [ ] Implement file-based persistence using JSON/Binary serialization for portable storage
- [ ] Create Lucene-based full-text search index for concept descriptions
- [ ] Build memory-mapped file support for large terminology sets
- [ ] Implement disk-based cache for RF2 parsed data
- [ ] Create portable export/import format for offline use
- [ ] Add persistence layer abstraction (JDBC vs. file-based switching)

**Deliverables**: Cross-platform persistence options for Java

#### 8.4 Concurrency & Performance (Weeks 50-51)
- [ ] Implement thread-safe terminology services using java.util.concurrent
- [ ] Create ForkJoinPool-based parallel RF2 import
- [ ] Build concurrent search with thread-safe inverted index
- [ ] Implement read-write lock strategy for concurrent access
- [ ] Create object pooling for frequently allocated objects
- [ ] Add JMH (Java Microbenchmark Harness) benchmarks for critical paths
- [ ] Optimize memory usage with compact data structures and off-heap storage
- [ ] Profile and optimize garbage collection behavior

**Deliverables**: High-performance Java implementation with benchmarks

#### 8.5 Spring Boot Integration (Weeks 52-53)
- [ ] Create Spring Boot auto-configuration for SNOMEDkit services
- [ ] Implement Spring Data JPA entities as alternative to raw JDBC
- [ ] Build REST API controller for SNOMED CT terminology services
- [ ] Create Spring Boot Actuator health indicators for terminology service status
- [ ] Implement Spring Cache integration for concept caching
- [ ] Add Spring Security integration for API access control
- [ ] Create Spring Boot starter package (`snomedkit-spring-boot-starter`)
- [ ] Document Spring Boot integration with example application

**Deliverables**: Spring Boot integration module with example application

#### 8.6 Java Platform Testing (Week 54)
- [ ] Create comprehensive integration test suite with embedded H2 database
- [ ] Build cross-platform compatibility tests (Windows, Linux, macOS on JDK 17 and 21)
- [ ] Implement performance benchmark suite comparing to existing tools
- [ ] Create API compatibility tests verifying alignment with Swift API contract
- [ ] Add serialization round-trip tests (JSON, Binary, JDBC)
- [ ] Build multi-threaded stress tests for concurrent terminology access

**Deliverables**: Comprehensive Java test suite

---

## Phase 9: Documentation & Examples (Weeks 55-60)

### Goals
Create comprehensive API documentation (DocC + Javadoc), developer guides, code examples for both Swift and Java, and integration tutorials.

### Milestones

#### 9.1 API Documentation — Swift (Weeks 55-56)
- [ ] Create DocC documentation catalog for all public APIs
- [ ] Write API overview articles for each module (SNOMEDCore, SNOMERF2, SNOMEDServices, etc.)
- [ ] Add inline documentation comments for all public types, methods, and properties
- [ ] Create DocC tutorials with step-by-step walkthroughs
- [ ] Build interactive code snippets for common use cases
- [ ] Generate and publish DocC website
- [ ] Add documentation coverage validation to CI pipeline

**Deliverables**: Complete DocC documentation for Swift implementation

#### 9.2 API Documentation — Java (Weeks 56-57)
- [ ] Create Javadoc documentation for all public APIs
- [ ] Write package-level documentation for each module
- [ ] Add inline documentation comments for all public classes, methods, and fields
- [ ] Create code examples in Javadoc comments
- [ ] Generate and publish Javadoc website
- [ ] Add Javadoc completeness validation to CI pipeline

**Deliverables**: Complete Javadoc documentation for Java implementation

#### 9.3 Developer Guides (Weeks 57-58)
- [ ] Write "Getting Started" guide for both Swift and Java
- [ ] Create "RF2 Import" guide with step-by-step import instructions
- [ ] Write "Terminology Search & Navigation" guide with examples
- [ ] Create "Country Extension Setup" guide using India Extension as example
- [ ] Write "Drug Extension (CDCI)" guide with NLEM and program integration
- [ ] Create "Multi-Language & RTL" setup guide
- [ ] Write "Platform-Specific Features" guide (Core Data, HealthKit, Spring Boot)
- [ ] Create "DICOMKit Integration" guide for medical imaging workflows

**Deliverables**: Comprehensive developer guide collection

#### 9.4 Code Examples (Weeks 58-59)
- [ ] Create Swift example: Basic SNOMED CT concept lookup and display
- [ ] Create Swift example: RF2 import and terminology search
- [ ] Create Swift example: HealthKit integration with SNOMED CT coded conditions
- [ ] Create Swift example: DICOMKit SR with SNOMED CT coded entries
- [ ] Create Java example: Basic SNOMED CT concept lookup and display
- [ ] Create Java example: RF2 import with Spring Boot REST API
- [ ] Create Java example: Drug search with CDCI and NLEM filtering
- [ ] Create Java example: Multi-language concept display with Hindi descriptions

**Deliverables**: Example projects for both Swift and Java

#### 9.5 Integration Tutorials (Weeks 59-60)
- [ ] Write tutorial: Building a diagnosis search component with SNOMEDkit
- [ ] Write tutorial: Integrating SNOMED CT into an EHR application
- [ ] Write tutorial: Setting up India Drug Extension for pharmacy applications
- [ ] Write tutorial: Cross-platform terminology service with Java backend and Swift frontend
- [ ] Write tutorial: Adding RTL language support to a clinical application
- [ ] Create video walkthrough scripts for key workflows

**Deliverables**: Integration tutorial collection

#### 9.6 Architecture & Contribution Documentation (Week 60)
- [ ] Write ARCHITECTURE.md covering dual-language design decisions
- [ ] Create CONTRIBUTING.md with development setup for both Swift and Java
- [ ] Write SECURITY.md with vulnerability reporting and healthcare data handling
- [ ] Create CODE_OF_CONDUCT.md for community guidelines
- [ ] Write MIGRATION_GUIDE.md for upgrading between versions
- [ ] Create CHANGELOG.md template and release note process

**Deliverables**: Project governance and contribution documentation

---

## Phase 10: Testing, Performance & Release (Weeks 61-68)

### Goals
Comprehensive testing across both implementations, performance benchmarking against targets, SNOMED CT conformance validation, beta program, and release preparation.

### Milestones

#### 10.1 Comprehensive Test Suite (Weeks 61-62)
- [ ] Achieve >90% code coverage for Swift core modules
- [ ] Achieve >90% code coverage for Java core modules
- [ ] Create cross-language API parity tests (verify Swift and Java produce identical results)
- [ ] Build edge case tests (inactive concepts, historical associations, large reference sets)
- [ ] Implement fuzz testing for RF2 parser robustness
- [ ] Create property-based tests for SCTID check-digit validation
- [ ] Add snapshot and regression testing for search results

**Deliverables**: Comprehensive test suite with >90% coverage in both languages

#### 10.2 Performance Benchmarking (Weeks 62-63)
- [ ] Benchmark RF2 Full import time (target: International Edition < 5 minutes)
- [ ] Benchmark concept lookup latency (target: < 1ms for SCTID-based lookup)
- [ ] Benchmark description search latency (target: < 50ms for text search across all descriptions)
- [ ] Benchmark memory usage (target: < 2GB for full International Edition in-memory)
- [ ] Benchmark ECL evaluation performance for complex expressions
- [ ] Compare Swift vs. Java performance across all benchmarks
- [ ] Profile and optimize hot paths identified by benchmarks
- [ ] Document performance characteristics and hardware recommendations

**Deliverables**: Performance benchmark report for both languages

#### 10.3 SNOMED CT Conformance Validation (Weeks 63-64)
- [ ] Validate RF2 parser against SNOMED International sample releases
- [ ] Verify concept model constraints (defining vs. qualifying relationships)
- [ ] Validate ECL evaluation against SNOMED International ECL test suite
- [ ] Test subsumption results against known classification outputs
- [ ] Verify reference set loading against reference set specification
- [ ] Validate language reference set handling against known preferred terms
- [ ] Create SNOMED CT conformance status document

**Deliverables**: SNOMED CT conformance certification

#### 10.4 Extension & CDCI Validation (Weeks 64-65)
- [ ] Validate India Extension loading against NRCeS sample releases
- [ ] Verify CDCI drug model completeness against published drug lists
- [ ] Test NLEM membership against published NLEM document
- [ ] Validate government program drug lists against published sources
- [ ] Test multi-language descriptions against India Language Reference Set
- [ ] Create extension conformance report

**Deliverables**: Extension and CDCI validation report

#### 10.5 Beta Program & Community Testing (Weeks 65-67)
- [ ] Publish beta releases for both Swift (SPM) and Java (Maven Central)
- [ ] Create beta program documentation and feedback channels
- [ ] Recruit beta testers from healthcare development community
- [ ] Collect and triage beta feedback
- [ ] Fix critical issues identified during beta
- [ ] Conduct security audit of both implementations
- [ ] Perform accessibility audit for RTL and multi-language support

**Deliverables**: Beta release and community feedback integration

#### 10.6 Release Preparation (Week 68)
- [ ] Final documentation review and update
- [ ] Create release notes for version 1.0.0
- [ ] Prepare migration guides (for beta → release transition)
- [ ] Create marketing materials (CHANGELOG.md, badges, feature comparison in README)
- [ ] Set up community infrastructure (CONTRIBUTING.md, CODE_OF_CONDUCT.md, issue/PR templates)
- [ ] Tag version 1.0.0 release in both Swift and Java repositories
- [ ] Publish to SPM (Swift) and Maven Central (Java)
- [ ] Announce release through healthcare informatics channels

**Deliverables**: Public 1.0.0 release for both Swift and Java

---

## Phase 11: Maintenance & Community (Ongoing)

### Goals
Maintain both implementations with SNOMED CT release updates, community support, and new extension support.

### Milestones

#### 11.1 SNOMED CT Release Updates
- [ ] Track SNOMED International release schedule (January and July editions)
- [ ] Validate compatibility with each new International Edition release
- [ ] Update for FSN length extension to 4096 characters (July 2026 release)
- [ ] Add support for new reference set types as they are published
- [ ] Update ECL evaluator for new ECL specification versions
- [ ] Test and certify against each new release

#### 11.2 Extension Updates
- [ ] Track India Extension (NRCeS) release schedule
- [ ] Update CDCI drug data with new NLEM editions
- [ ] Add support for new country extensions as requested by community
- [ ] Maintain government drug program list mappings
- [ ] Update language reference sets for new language additions

#### 11.3 Community Building
- [ ] Respond to issues and pull requests
- [ ] Build contributor community
- [ ] Create governance model
- [ ] Establish release cadence
- [ ] Community events and presentations at healthcare informatics conferences

#### 11.4 Platform Updates
- [ ] Update Swift implementation for new Swift language versions
- [ ] Update Java implementation for new JDK versions
- [ ] Add support for new Apple frameworks and APIs
- [ ] Update Spring Boot integration for new Spring versions
- [ ] Expand platform support (Android, Windows, web via WASM)

#### 11.5 Extended Features (Future)
- [ ] FHIR Terminology Service ($lookup, $validate-code, $expand) wrapper
- [ ] SNOMED CT post-coordination support
- [ ] Machine learning-assisted concept mapping
- [ ] Cloud-hosted terminology service deployment guides
- [ ] SNOMED CT to ICD-10/ICD-11 cross-mapping support
- [ ] Clinical decision support integration patterns

---

## Technical Considerations

### Swift 6.2 Features to Leverage

1. **Strict Concurrency Checking**
   - Use actors for thread-safe terminology service access
   - Implement async/await for RF2 import and search operations
   - Use Sendable types for safe concurrent concept access
   - Leverage structured concurrency with TaskGroup for parallel imports

2. **Modern Language Features**
   - Result builders for ECL expression DSL creation
   - Property wrappers for SCTID validation and lazy description loading
   - Macros for code generation of reference set types
   - Typed throws for precise SNOMED CT error handling

3. **Performance Features**
   - Copy-on-write for concept graph data structures
   - Value types for SCTID, Description, and Relationship structs
   - Efficient memory layouts for large terminology datasets
   - Inline optimizations for hot-path concept lookups

4. **Cross-Platform Compilation**
   - `#if canImport(CoreData)` for Apple-only persistence
   - `#if canImport(HealthKit)` for health framework integration
   - `#if os(Linux)` for Linux-specific alternative implementations
   - Conditional dependency declarations in Package.swift

### Java Platform Features to Leverage

1. **Modern Java (17+/21+)**
   - Records for immutable data types (SCTConcept, SCTDescription)
   - Sealed classes for closed type hierarchies
   - Pattern matching for type-safe concept processing
   - Virtual threads (JDK 21) for scalable concurrent access

2. **Concurrency & Performance**
   - ConcurrentHashMap for thread-safe concept stores
   - ForkJoinPool for parallel RF2 import
   - CompletableFuture for asynchronous operations
   - Read-write locks for concurrent terminology access

3. **Persistence & Search**
   - JDBC with HikariCP connection pooling
   - Lucene for full-text description search
   - H2 embedded database for portable deployments
   - JPA/Hibernate as optional ORM layer

4. **Spring Boot Integration**
   - Auto-configuration for zero-config setup
   - Actuator health indicators for monitoring
   - Spring Cache for concept caching
   - Spring Data repositories as persistence abstraction

### Apple Platform Optimizations

1. **Foundation Framework**
   - Use native String for Unicode-correct SNOMED CT description handling
   - Leverage DateFormatter caching for effectiveTime parsing
   - Use NSCache for intelligent concept caching with memory pressure handling
   - Utilize FileManager for efficient RF2 file I/O

2. **Core Data**
   - NSBatchInsertRequest for high-performance RF2 import
   - NSFetchedResultsController for reactive concept browsing
   - Background contexts for concurrent read/write operations
   - Lightweight migration for schema evolution across versions
   - NSPersistentCloudKitContainer for iCloud synchronization (optional)

3. **HealthKit**
   - HKClinicalType mapping for SNOMED CT coded clinical records
   - HKFHIRResource integration for FHIR-based SNOMED CT codes
   - Privacy-first design with HealthKit authorization flows
   - Gated behind `#if canImport(HealthKit)` for Linux compatibility

4. **Compression**
   - Native compression APIs for RF2 archive handling
   - Streaming decompression for large release packages
   - Adaptive compression for export/import operations

### Cross-Platform Strategies

1. **API Parity**
   - Language-agnostic API specification as contract between Swift and Java
   - Automated cross-language conformance testing
   - Consistent method naming (language-idiomatic adaptation allowed)
   - Identical error codes and result structures

2. **Data Portability**
   - Shared JSON export/import format for cross-platform data exchange
   - Common RF2 parser behavior (identical import results)
   - Portable terminology snapshots for offline use
   - Cross-platform test data sets

3. **Platform-Specific Optimization**
   - Swift: Actor isolation, Core Data, Apple frameworks
   - Java: Thread pools, JDBC, Spring Boot integration
   - Both: In-memory fallback for testing and lightweight deployments
   - Graceful degradation when platform features are unavailable

### Memory Optimization Strategies

1. **Lazy Loading**
   - Load concept descriptions on demand, not at import time
   - Keep only SCTID index in memory, fetch full concepts from storage
   - Release reference set data when not actively queried
   - Configurable memory vs. speed trade-off settings

2. **Compact Data Structures**
   - Store SCTIDs as long/Int64 instead of String for memory efficiency
   - Use interned strings for repeated values (moduleId, effectiveTime)
   - Compact relationship storage with integer-indexed concept references
   - Bit-packed active/inactive flags

3. **Streaming APIs**
   - Process RF2 files line-by-line without loading entire file
   - Stream search results without materializing full result sets
   - Generator/iterator patterns for hierarchy traversal
   - Chunk-based batch import to control memory pressure

4. **Cache Management**
   - LRU caches with configurable maximum sizes
   - TTL-based eviction for terminology service caches
   - Memory-pressure-aware eviction on Apple platforms (NSCache)
   - WeakReference-based caches in Java for GC-friendly behavior

### SNOMED CT-Specific Considerations

1. **Identifier Management**
   - SCTID check-digit validation using Verhoeff algorithm
   - Namespace extraction from SCTID for extension identification
   - Partition identifier handling (concept, description, relationship)
   - Component identifier uniqueness enforcement

2. **Version & Module Tracking**
   - effectiveTime-based versioning (YYYYMMDD format)
   - Module dependency chains for extension loading order
   - Active/inactive state tracking with historical associations
   - Component-level version history for audit trails

3. **Concept Model Integrity**
   - IS A relationship cycle detection
   - Defining relationship vs. qualifying relationship distinction
   - Concept model constraints validation
   - Reference set member consistency checking

4. **FSN Length Migration**
   - Support current 255-character FSN limit
   - Forward-compatible storage for 4096-character FSNs (July 2026)
   - Database schema designed for extended FSN from the start
   - Validation configurable for current vs. future limits

---

## Success Metrics

### Performance Targets

- **RF2 Import Speed**: Full International Edition imported in < 5 minutes on modern hardware
- **Concept Lookup**: < 1ms latency for SCTID-based concept retrieval
- **Text Search**: < 50ms latency for description search across all loaded descriptions
- **ECL Evaluation**: < 500ms for complex ECL expressions over full International Edition
- **Memory Usage**: < 2GB for full International Edition Snapshot in-memory representation
- **Startup Time**: < 200ms framework initialization with pre-built indexes

### Quality Targets

- **Code Coverage**: >90% for core modules in both Swift and Java
- **Documentation Coverage**: 100% public API documented (DocC + Javadoc)
- **SNOMED CT Conformance**: 100% RF2 parser compliance, >95% ECL specification coverage
- **API Parity**: >95% feature parity between Swift and Java implementations
- **API Stability**: Semantic versioning with clear migration paths

### Adoption Targets

- **Community**: 500+ GitHub stars in first year
- **Usage**: 50+ production deployments
- **Contributors**: 10+ active contributors
- **Integrations**: Support for 3+ country extensions beyond India
- **Healthcare Standards**: Integration examples with HL7kit, DICOMKit, and FHIR servers

---

## Risk Management

### Technical Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| RF2 parser performance insufficient for large editions | High | Streaming architecture, batch processing, early profiling |
| Memory constraints with full International Edition | High | Lazy loading, compact data structures, disk-backed storage |
| ECL specification complexity | Medium | Phased implementation, prioritize common expressions |
| Swift/Java API divergence over time | Medium | Automated cross-language conformance tests, shared specification |
| Swift 6.2 strict concurrency adoption challenges | Medium | Incremental migration, actor isolation boundaries |
| Core Data schema migration complexity | Medium | Lightweight migration, forward-compatible schema design |
| FSN length extension breaking changes | Low | Design for 4096 characters from the start |
| RTL text rendering inconsistencies | Medium | Platform-specific rendering tests, Unicode compliance |

### Project Risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Scope creep from dual-language maintenance | High | Strict API contract, automated parity testing |
| Resource availability for both Swift and Java | Medium | Prioritize Swift, then Java; modular phases |
| SNOMED CT licensing restrictions on test data | Medium | Use sample data, synthetic test sets, member territory access |
| India Extension availability and documentation | Medium | Direct engagement with NRCeS, community contributions |
| Competing tools (Snow Owl, Ontoserver, Snowstorm) | Low | Focus on native integration, dual-language, embedded use |
| SNOMED International specification changes | Medium | Modular design, easy to extend and adapt |
| Healthcare regulatory compliance requirements | Medium | Security-first design, audit logging, HIPAA/DISHA considerations |

---

## Dependencies

### Swift Build Dependencies
- Swift 6.2+ toolchain
- Xcode 16.0+ (for Apple platform development)
- SwiftLint for code quality
- DocC for documentation generation
- swift-collections (Apple, for specialized data structures)
- swift-algorithms (Apple, for efficient algorithms)

### Swift Runtime Dependencies (Native Only)
- Foundation (built-in)
- Core Data (optional, Apple platforms only)
- HealthKit (optional, Apple platforms only)
- Compression (built-in, Apple platforms)
- DICOMKit (Raster-Lab/DICOMKit, optional)

### Java Build Dependencies
- JDK 17+ (minimum), JDK 21 (recommended for virtual threads)
- Maven 3.9+ or Gradle 8+
- JUnit 5 for testing
- Mockito for mocking
- JaCoCo for code coverage
- Checkstyle / SpotBugs for static analysis

### Java Runtime Dependencies
- HikariCP for JDBC connection pooling
- H2 Database (embedded) for portable deployments
- Lucene for full-text search (optional)
- Jackson for JSON serialization
- Spring Boot 3.x (optional, for Spring integration)
- Flyway / Liquibase for database migrations (optional)

### Development Dependencies
- GitHub Actions for CI/CD (Swift on macOS + Linux, Java on Linux + Windows)
- Sample SNOMED CT RF2 data for testing
- India Extension sample data from NRCeS

---

## Timeline Summary

| Phase | Duration | Focus Area | Key Deliverables |
|-------|----------|------------|------------------|
| 0 | Weeks 1-3 | Foundation | Project setup, architecture, standards analysis |
| 1 | Weeks 4-8 | Shared API & Data Model | API contract, core concept model (Swift + Java) |
| 2 | Weeks 9-14 | RF2 Parser | Streaming RF2 parser, import pipeline (Swift + Java) |
| 3 | Weeks 15-20 | Terminology Services | Lookup, search, ECL, subsumption (Swift + Java) |
| 4 | Weeks 21-26 | Country Extensions | Extension framework, India Extension (NRCeS) |
| 5 | Weeks 27-32 | India Drug Extension | CDCI drug model, NLEM, government programs |
| 6 | Weeks 33-37 | Multi-Language & RTL | Language ref sets, BiDi text, Hindi/Arabic/Hebrew |
| 7 | Weeks 38-46 | Swift Platform | Strict concurrency, Core Data, HealthKit, DICOMKit, Linux |
| 8 | Weeks 47-54 | Java Platform | Maven/Gradle, JDBC, Spring Boot, cross-platform |
| 9 | Weeks 55-60 | Documentation | DocC, Javadoc, guides, examples, tutorials |
| 10 | Weeks 61-68 | Testing & Release | Benchmarks, conformance, beta, 1.0.0 release |
| 11 | Ongoing | Maintenance | Release updates, community, new extensions |

**Total Estimated Timeline**: 68 weeks (~17 months) to version 1.0.0

---

## Next Steps

1. Review and approve this comprehensive plan
2. Set up development environments for both Swift and Java
3. Begin Phase 0: Foundation & Planning
4. Recruit core team members or contributors for both language implementations
5. Engage with SNOMED International for member territory access and test data
6. Contact NRCeS for India Extension documentation and sample releases
7. Start implementation following the phased approach

---

*This document is a living roadmap and will be updated as the project evolves.*
