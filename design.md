# Design Document: Scheme Helper

## Overview

Scheme Helper is a voice-first RAG-based government policy navigator designed to help rural Indian citizens discover and apply for government schemes through natural language conversations in regional languages. The system leverages AWS AI services including Bedrock, Bhashini API, and Step Functions to create an intelligent, scalable, and multilingual platform.

The architecture follows a multi-agent orchestration pattern where specialized AI agents collaborate to understand citizen needs, match relevant schemes, and guide through application processes. The system is designed to handle 10,000+ concurrent users across rural India while maintaining sub-3-second response times and supporting offline capabilities.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[Voice Interface]
        WEB[Web Interface]
        API[REST API Gateway]
    end
    
    subgraph "Language Processing"
        BHASHINI[Bhashini API]
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
    end
    
    subgraph "AI Orchestration Layer"
        SF[AWS Step Functions]
        PLANNER[Planner Agent]
        EXECUTOR[Executor Agent]
        CHECKER[Fact-Checker Agent]
    end
    
    subgraph "AI Services"
        BEDROCK[AWS Bedrock Claude 3.5]
        KB[Bedrock Knowledge Base]
        GUARDRAILS[Bedrock Guardrails]
    end
    
    subgraph "Data Layer"
        S3[Amazon S3]
        DYNAMO[DynamoDB]
        VECTOR[Vector Store]
    end
    
    subgraph "External Integrations"
        AADHAAR[Aadhaar API]
        DIGILOCKER[DigiLocker API]
        GOV[Government Portals]
    end
    
    UI --> BHASHINI
    WEB --> API
    BHASHINI --> STT
    BHASHINI --> TTS
    API --> SF
    SF --> PLANNER
    SF --> EXECUTOR
    SF --> CHECKER
    PLANNER --> BEDROCK
    EXECUTOR --> BEDROCK
    CHECKER --> BEDROCK
    BEDROCK --> KB
    BEDROCK --> GUARDRAILS
    KB --> VECTOR
    VECTOR --> S3
    SF --> DYNAMO
    SF --> AADHAAR
    SF --> DIGILOCKER
    SF --> GOV
```

### Multi-Agent System Architecture

```mermaid
graph LR
    subgraph "Agent Orchestration"
        SUPERVISOR[Supervisor Agent]
        
        subgraph "Specialized Agents"
            PLANNER[Planner Agent<br/>- Analyze user needs<br/>- Match schemes<br/>- Create action plan]
            EXECUTOR[Executor Agent<br/>- Guide applications<br/>- Form filling<br/>- Document collection]
            CHECKER[Fact-Checker Agent<br/>- Validate information<br/>- Compliance check<br/>- Quality assurance]
        end
    end
    
    SUPERVISOR --> PLANNER
    SUPERVISOR --> EXECUTOR
    SUPERVISOR --> CHECKER
    PLANNER --> EXECUTOR
    EXECUTOR --> CHECKER
    CHECKER --> PLANNER
```

### Data Flow Architecture

```mermaid
sequenceDiagram
    participant User
    participant VoiceInterface
    participant StepFunctions
    participant PlannerAgent
    participant ExecutorAgent
    participant FactChecker
    participant KnowledgeBase
    participant GovernmentPortal
    
    User->>VoiceInterface: Voice query in regional language
    VoiceInterface->>StepFunctions: Processed text query
    StepFunctions->>PlannerAgent: Analyze user needs
    PlannerAgent->>KnowledgeBase: Search relevant schemes
    KnowledgeBase-->>PlannerAgent: Matched schemes with scores
    PlannerAgent-->>StepFunctions: Recommended schemes
    StepFunctions->>ExecutorAgent: Guide application process
    ExecutorAgent->>FactChecker: Validate user information
    FactChecker-->>ExecutorAgent: Validation results
    ExecutorAgent->>GovernmentPortal: Submit application
    GovernmentPortal-->>ExecutorAgent: Application confirmation
    ExecutorAgent-->>StepFunctions: Process complete
    StepFunctions-->>VoiceInterface: Response in user language
    VoiceInterface-->>User: Voice response
```

## Components and Interfaces

### Voice Interface Component

**Purpose**: Handles multilingual voice interactions using Bhashini API

**Key Interfaces**:
- `processVoiceInput(audioData: Buffer, language: string): Promise<string>`
- `generateVoiceResponse(text: string, language: string): Promise<Buffer>`
- `detectLanguage(audioData: Buffer): Promise<string>`
- `cacheResponse(key: string, audioData: Buffer): void`

**Implementation Details**:
- Integrates with Bhashini API for 12+ Indian languages
- Implements local caching for offline scenarios
- Handles noise reduction and audio preprocessing
- Supports language switching mid-conversation

### Scheme Matcher Component

**Purpose**: Intelligent matching of user needs to government schemes using RAG

**Key Interfaces**:
- `matchSchemes(userProfile: UserProfile, query: string): Promise<SchemeMatch[]>`
- `extractDemographics(conversationText: string): Promise<Demographics>`
- `rankSchemes(schemes: Scheme[], userContext: UserContext): SchemeMatch[]`
- `explainEligibility(scheme: Scheme, userProfile: UserProfile): string`

**Implementation Details**:
- Uses AWS Bedrock Knowledge Base for vector similarity search
- Implements semantic search with confidence scoring
- Supports multi-criteria matching (age, income, location, occupation)
- Provides explainable AI for scheme recommendations

### Multi-Agent Orchestrator

**Purpose**: Coordinates specialized agents using AWS Step Functions

**Agent Definitions**:

**Planner Agent**:
- Analyzes user demographics and needs
- Searches knowledge base for relevant schemes
- Creates prioritized action plans
- Estimates application complexity and timeline

**Executor Agent**:
- Guides users through application processes
- Handles form filling and document collection
- Integrates with government portals
- Manages application submissions

**Fact-Checker Agent**:
- Validates user-provided information
- Checks eligibility criteria compliance
- Verifies document authenticity
- Ensures data consistency

**Key Interfaces**:
- `orchestrateWorkflow(userRequest: UserRequest): Promise<WorkflowResult>`
- `delegateToAgent(agentType: AgentType, task: Task): Promise<AgentResponse>`
- `aggregateResults(agentResponses: AgentResponse[]): WorkflowResult`
- `handleFailures(failedTasks: Task[]): Promise<RecoveryPlan>`

### Knowledge Base Manager

**Purpose**: Manages government scheme documents and enables RAG retrieval

**Key Interfaces**:
- `indexDocument(document: Document, metadata: DocumentMetadata): Promise<void>`
- `searchSimilar(query: string, filters: SearchFilters): Promise<SearchResult[]>`
- `updateSchemeInfo(schemeId: string, updates: SchemeUpdate): Promise<void>`
- `getSchemeDetails(schemeId: string): Promise<SchemeDetails>`

**Implementation Details**:
- Uses AWS Bedrock Knowledge Base with vector embeddings
- Supports incremental updates and versioning
- Implements metadata filtering for targeted search
- Maintains scheme deadline and status information

### User Profile Manager

**Purpose**: Manages user demographics, preferences, and application history

**Key Interfaces**:
- `createProfile(demographics: Demographics): Promise<UserProfile>`
- `updateProfile(userId: string, updates: ProfileUpdate): Promise<void>`
- `getApplicationHistory(userId: string): Promise<Application[]>`
- `trackApplicationStatus(applicationId: string): Promise<ApplicationStatus>`

**Implementation Details**:
- Stores data in DynamoDB with encryption at rest
- Implements data retention policies per Indian regulations
- Supports profile-based personalization
- Maintains application state across sessions

### Government Portal Integrator

**Purpose**: Interfaces with external government systems and APIs

**Key Interfaces**:
- `authenticateWithAadhaar(aadhaarNumber: string, otp: string): Promise<AadhaarProfile>`
- `fetchFromDigiLocker(documentType: string, userId: string): Promise<Document>`
- `submitApplication(portalId: string, applicationData: ApplicationData): Promise<SubmissionResult>`
- `checkApplicationStatus(portalId: string, applicationId: string): Promise<ApplicationStatus>`

**Implementation Details**:
- Implements OAuth 2.0 for secure API access
- Handles rate limiting and retry logic
- Maintains audit trails for all interactions
- Supports fallback mechanisms for portal failures

## Data Models

### Core Data Models

```typescript
interface UserProfile {
  userId: string;
  demographics: Demographics;
  preferences: UserPreferences;
  applicationHistory: Application[];
  createdAt: Date;
  updatedAt: Date;
}

interface Demographics {
  age: number;
  gender: string;
  occupation: string;
  annualIncome: number;
  location: Location;
  familySize: number;
  category: string; // SC/ST/OBC/General
  disabilities?: string[];
}

interface Location {
  state: string;
  district: string;
  block: string;
  village: string;
  pincode: string;
}

interface UserPreferences {
  preferredLanguage: string;
  communicationChannel: string; // voice/text/both
  notificationSettings: NotificationSettings;
}

interface Scheme {
  schemeId: string;
  name: string;
  description: string;
  eligibilityCriteria: EligibilityCriteria;
  benefits: string[];
  applicationProcess: ApplicationStep[];
  documents: RequiredDocument[];
  deadlines: SchemeDeadline[];
  contactInfo: ContactInfo;
}

interface EligibilityCriteria {
  ageRange?: { min: number; max: number };
  incomeRange?: { min: number; max: number };
  gender?: string[];
  occupation?: string[];
  location?: LocationCriteria;
  category?: string[];
  otherCriteria?: string[];
}

interface Application {
  applicationId: string;
  userId: string;
  schemeId: string;
  status: ApplicationStatus;
  submittedData: ApplicationData;
  documents: SubmittedDocument[];
  timeline: ApplicationEvent[];
  createdAt: Date;
  updatedAt: Date;
}

interface SchemeMatch {
  scheme: Scheme;
  matchScore: number;
  eligibilityStatus: EligibilityStatus;
  missingRequirements: string[];
  explanation: string;
}
```

### Agent Communication Models

```typescript
interface AgentTask {
  taskId: string;
  agentType: AgentType;
  input: any;
  context: TaskContext;
  priority: number;
  timeout: number;
}

interface AgentResponse {
  taskId: string;
  agentType: AgentType;
  result: any;
  confidence: number;
  errors?: string[];
  nextActions?: string[];
}

interface WorkflowState {
  workflowId: string;
  currentStep: string;
  userContext: UserContext;
  agentStates: Map<AgentType, AgentState>;
  completedTasks: AgentTask[];
  pendingTasks: AgentTask[];
}
```

Now I need to use the prework tool to analyze the acceptance criteria before writing the Correctness Properties section:

<function_calls>
<invoke name="prework">
<parameter name="featureName">gram-nyaya

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, I've identified several key properties that can be combined for comprehensive testing while eliminating redundancy:

### Property 1: Multilingual Voice Processing Accuracy
*For any* supported Indian language and any valid speech input, the Voice_Interface should convert speech to text with at least 95% accuracy and convert text responses back to natural speech in the user's preferred language.
**Validates: Requirements 1.1, 1.2**

### Property 2: Language Switching Continuity
*For any* conversation where the user switches languages mid-conversation, the Voice_Interface should maintain conversation context and continue seamlessly in the new language.
**Validates: Requirements 1.3**

### Property 3: Offline Resilience
*For any* network connectivity issue, the system should provide cached responses for common queries and store user inputs locally, syncing automatically when connectivity is restored.
**Validates: Requirements 1.4, 10.1, 10.2, 10.5**

### Property 4: Error Handling and Clarification
*For any* unclear, noisy, or invalid input, the system should request clarification in the user's preferred language and provide clear error messages with alternative options.
**Validates: Requirements 1.5, 6.5**

### Property 5: Demographic Extraction and Scheme Matching
*For any* natural language description of user situation, the Scheme_Matcher should extract demographic parameters and return relevant schemes ranked by eligibility probability with confidence scores.
**Validates: Requirements 2.1, 2.2, 2.3, 4.3**

### Property 6: Knowledge Base Round-Trip Consistency
*For any* scheme information stored in the Knowledge_Base, retrieving and then re-indexing the same information should produce equivalent search results and maintain source document references.
**Validates: Requirements 4.1, 4.4**

### Property 7: Multi-Agent Workflow Orchestration
*For any* user application request, the Application_Orchestrator should activate appropriate agent workflows, validate all inputs, flag inconsistencies, and provide confirmation upon successful completion.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 8: User Profile Data Integrity
*For any* user demographic information or application data, the User_Profile should store it with proper encryption, maintain accurate status tracking, and provide personalized recommendations based on history.
**Validates: Requirements 5.1, 5.2, 5.4**

### Property 9: Government Portal Integration Reliability
*For any* government portal interaction, the system should use official APIs, maintain audit trails, synchronize status updates, and authenticate users properly through Aadhaar and DigiLocker.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 10: Security and Compliance Enforcement
*For any* user data processing, the system should encrypt data in transit and at rest, implement content safety guardrails, comply with Indian data localization requirements, and handle data deletion requests within 30 days.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 11: Proactive Notification System
*For any* scheme deadline, status change, or new scheme announcement, the system should send timely notifications through preferred channels, schedule appropriate reminders, and track completion of follow-up actions.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 12: System Fault Tolerance
*For any* system component failure, the system should implement graceful degradation, maintain core functionality, and optimize performance based on network conditions.
**Validates: Requirements 7.4, 10.3, 10.4**

## Error Handling

### Voice Processing Errors
- **Speech Recognition Failures**: Implement confidence thresholds and request re-recording for low-confidence transcriptions
- **Language Detection Errors**: Provide language selection fallback when automatic detection fails
- **Audio Quality Issues**: Apply noise reduction and audio enhancement before processing

### AI Service Errors
- **Bedrock API Failures**: Implement exponential backoff retry logic with circuit breaker patterns
- **Knowledge Base Unavailability**: Fall back to cached scheme information for common queries
- **Agent Orchestration Failures**: Implement checkpoint recovery to resume workflows from last successful state

### External Integration Errors
- **Government Portal Downtime**: Provide alternative submission methods and queue requests for retry
- **Aadhaar/DigiLocker Failures**: Allow manual document upload with verification workflows
- **Network Connectivity Issues**: Enable offline mode with local data storage and sync capabilities

### Data Consistency Errors
- **Profile Synchronization Conflicts**: Implement last-write-wins with user confirmation for critical changes
- **Application Status Mismatches**: Reconcile status differences through periodic sync jobs
- **Cache Invalidation Issues**: Implement TTL-based cache expiration with manual refresh options

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit testing for specific scenarios with property-based testing for comprehensive coverage:

**Unit Testing Focus**:
- Specific examples of successful voice interactions in different languages
- Edge cases like network failures and portal downtime
- Integration points between AWS services
- Error conditions and recovery scenarios
- Specific government scheme matching examples

**Property-Based Testing Focus**:
- Universal properties that hold across all inputs and languages
- Comprehensive input coverage through randomization
- System behavior under various failure conditions
- Data consistency across different user scenarios
- End-to-end workflow validation with generated test data

### Property-Based Testing Configuration

**Framework Selection**: Use Hypothesis for Python-based services and fast-check for TypeScript/JavaScript components

**Test Configuration**:
- Minimum 100 iterations per property test to ensure statistical significance
- Each property test references its corresponding design document property
- Tag format: **Feature: scheme-helper, Property {number}: {property_text}**

**Test Data Generation**:
- Generate realistic Indian demographic data (names, locations, occupations)
- Create synthetic government scheme documents for testing
- Generate multilingual conversation flows
- Simulate various network conditions and failure scenarios

**Coverage Requirements**:
- All 12 correctness properties must have corresponding property-based tests
- Unit tests should cover at least 90% of code paths
- Integration tests should validate all external API interactions
- Performance tests should verify scalability requirements under load

### Testing Infrastructure

**AWS Testing Environment**:
- Use AWS CDK for infrastructure as code testing
- Implement blue-green deployment for safe testing
- Use AWS X-Ray for distributed tracing during tests
- Leverage AWS CloudWatch for monitoring test execution

**Continuous Integration**:
- Run property-based tests on every commit
- Execute full integration tests on pull requests
- Perform load testing on staging environment
- Validate security compliance through automated scans

**Test Data Management**:
- Use synthetic data generation for privacy compliance
- Implement test data cleanup procedures
- Maintain separate test databases for isolation
- Use AWS Secrets Manager for test credentials

This comprehensive testing strategy ensures that Scheme Helper meets its reliability, performance, and correctness requirements while maintaining compliance with Indian data protection regulations.