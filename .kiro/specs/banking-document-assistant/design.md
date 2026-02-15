# Design Document: Banking Document Pre-Verification Assistant

## Overview

The Banking Document Pre-Verification Assistant is a cloud-native application built on AWS that enables remote document verification for banking operations. The system combines AI-powered document understanding with rule-based policy enforcement to reduce branch visits and document rejections.

The architecture follows a serverless, event-driven design using AWS managed services to ensure scalability, security, and compliance with banking regulations. The system serves two primary user groups: banking customers who submit documents through a web/mobile interface, and bank staff who review and approve submissions through an administrative portal.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Web Application]
        MobileApp[Mobile Application]
    end
    
    subgraph "API Layer"
        APIGateway[Amazon API Gateway]
        Cognito[Amazon Cognito]
    end
    
    subgraph "Application Layer"
        Lambda1[User Service Lambda]
        Lambda2[Document Service Lambda]
        Lambda3[Case Service Lambda]
        Lambda4[Notification Service Lambda]
        Lambda5[Staff Portal Lambda]
    end
    
    subgraph "AI/ML Layer"
        Textract[Amazon Textract]
        Bedrock[Amazon Bedrock]
        Comprehend[Amazon Comprehend]
    end
    
    subgraph "Data Layer"
        DynamoDB[(DynamoDB)]
        S3[(S3 Document Store)]
        RDS[(RDS Audit DB)]
    end
    
    subgraph "Integration Layer"
        EventBridge[Amazon EventBridge]
        SQS[Amazon SQS]
        SNS[Amazon SNS]
    end
    
    WebApp --> APIGateway
    MobileApp --> APIGateway
    APIGateway --> Cognito
    APIGateway --> Lambda1
    APIGateway --> Lambda2
    APIGateway --> Lambda3
    APIGateway --> Lambda5
    
    Lambda2 --> Textract
    Lambda2 --> Bedrock
    Lambda3 --> Bedrock
    Lambda3 --> Comprehend
    
    Lambda1 --> DynamoDB
    Lambda2 --> DynamoDB
    Lambda2 --> S3
    Lambda3 --> DynamoDB
    Lambda5 --> DynamoDB
    
    Lambda1 --> EventBridge
    Lambda2 --> EventBridge
    Lambda3 --> EventBridge
    Lambda5 --> EventBridge
    
    EventBridge --> SQS
    SQS --> Lambda4
    Lambda4 --> SNS
    
    Lambda1 --> RDS
    Lambda2 --> RDS
    Lambda3 --> RDS
    Lambda5 --> RDS
```

### Architecture Principles

1. **Serverless-First**: Use AWS Lambda for compute to minimize operational overhead and enable automatic scaling
2. **Event-Driven**: Decouple services using Amazon EventBridge for asynchronous processing
3. **Security by Design**: Encrypt data at rest and in transit, use IAM for fine-grained access control
4. **Audit-First**: Log all actions to immutable audit trail for compliance
5. **AI-Augmented**: Leverage AWS AI services for document understanding and policy reasoning

### AWS Service Selection Rationale

- **Amazon API Gateway**: RESTful API with built-in throttling, caching, and request validation
- **Amazon Cognito**: User authentication with OTP via SMS, session management
- **AWS Lambda**: Serverless compute for all business logic
- **Amazon DynamoDB**: NoSQL database for user profiles, cases, and real-time data with single-digit millisecond latency
- **Amazon S3**: Object storage for documents with versioning and lifecycle policies
- **Amazon RDS (PostgreSQL)**: Relational database for immutable audit logs with ACID guarantees
- **Amazon Textract**: Document text extraction with table and form detection
- **Amazon Bedrock**: LLM for policy reasoning, form generation, and natural language understanding
- **Amazon Comprehend**: Entity extraction and PII detection
- **Amazon EventBridge**: Event bus for decoupled service communication
- **Amazon SQS**: Message queue for reliable notification delivery
- **Amazon SNS**: SMS notifications to users
- **AWS KMS**: Encryption key management for data at rest
- **Amazon CloudWatch**: Monitoring, logging, and alerting

## Components and Interfaces

### 1. User Service

**Responsibility**: Handle user registration, authentication, and profile management

**Key Operations**:
- `registerUser(mobileNumber)`: Initiate registration with OTP
- `verifyOTP(mobileNumber, otp)`: Validate OTP and create session
- `updateProfile(userId, profileData)`: Update user profile information
- `getSession(sessionToken)`: Validate and retrieve session

**Data Model**:
```typescript
interface User {
  userId: string;
  mobileNumber: string;
  profileData: {
    name?: string;
    email?: string;
    preferredLanguage?: string;
  };
  createdAt: timestamp;
  updatedAt: timestamp;
}

interface Session {
  sessionToken: string;
  userId: string;
  createdAt: timestamp;
  expiresAt: timestamp;
}

interface OTPRecord {
  mobileNumber: string;
  otp: string;
  attempts: number;
  createdAt: timestamp;
  expiresAt: timestamp;
}
```

**External Dependencies**:
- Amazon Cognito for OTP delivery
- DynamoDB for user and session storage
- EventBridge for publishing user events

### 2. Task Service

**Responsibility**: Manage task types and generate personalized questionnaires

**Key Operations**:
- `listTaskTypes()`: Return available banking tasks
- `getTaskDetails(taskType)`: Return task description and requirements
- `generateQuestionnaire(taskType)`: Create task-specific questions
- `getNextQuestion(caseId, previousAnswers)`: Return adaptive next question

**Data Model**:
```typescript
interface TaskType {
  taskId: string;
  name: string;
  description: string;
  estimatedTime: number;
  baseRequiredDocuments: string[];
}

interface Question {
  questionId: string;
  text: string;
  type: 'text' | 'number' | 'choice' | 'date';
  options?: string[];
  validation: ValidationRule;
  conditionalLogic?: ConditionalRule;
}

interface QuestionnaireResponse {
  caseId: string;
  responses: Map<questionId, answer>;
  completedAt?: timestamp;
}
```

**External Dependencies**:
- DynamoDB for task definitions
- Amazon Bedrock for adaptive question generation

### 3. Document Service

**Responsibility**: Handle document upload, classification, extraction, and validation

**Key Operations**:
- `uploadDocument(caseId, file, metadata)`: Store document securely
- `classifyDocument(documentId)`: Identify document type using AI
- `extractFields(documentId)`: Extract key information from document
- `validateDocument(documentId)`: Check expiry, legibility, completeness
- `replaceDocument(documentId, newFile)`: Archive old version and upload new

**Data Model**:
```typescript
interface Document {
  documentId: string;
  caseId: string;
  s3Key: string;
  documentType: string;
  classificationConfidence: number;
  status: 'uploaded' | 'classified' | 'extracted' | 'validated' | 'flagged';
  uploadedAt: timestamp;
  version: number;
}

interface ExtractedData {
  documentId: string;
  fields: Map<fieldName, FieldValue>;
  confidence: number;
  extractedAt: timestamp;
}

interface FieldValue {
  value: string;
  confidence: number;
  boundingBox?: BoundingBox;
}

interface ValidationResult {
  documentId: string;
  isValid: boolean;
  issues: ValidationIssue[];
  validatedAt: timestamp;
}

interface ValidationIssue {
  type: 'expired' | 'illegible' | 'incomplete' | 'mismatch';
  severity: 'error' | 'warning';
  message: string;
  field?: string;
}
```

**External Dependencies**:
- Amazon S3 for document storage
- Amazon Textract for text extraction
- Amazon Comprehend for entity detection
- Amazon Bedrock for document classification and validation logic
- DynamoDB for document metadata
- EventBridge for document processing events

### 4. Case Service

**Responsibility**: Manage case lifecycle, apply policy rules, generate checklists and reports

**Key Operations**:
- `createCase(userId, taskType)`: Initialize new case
- `updateCase(caseId, data)`: Update case with questionnaire responses or documents
- `applyPolicyRules(caseId)`: Determine required documents based on rules
- `generateChecklist(caseId)`: Create personalized document checklist
- `generatePreVerificationReport(caseId)`: Create readiness report
- `calculateReadinessScore(caseId)`: Compute case completeness score
- `submitCase(caseId)`: Submit case for staff review

**Data Model**:
```typescript
interface Case {
  caseId: string;
  userId: string;
  taskType: string;
  status: 'draft' | 'in_progress' | 'submitted' | 'under_review' | 'pre_approved' | 'needs_correction' | 'completed';
  questionnaireResponses: Map<questionId, answer>;
  requiredDocuments: string[];
  uploadedDocuments: string[];
  readinessScore: number;
  createdAt: timestamp;
  updatedAt: timestamp;
  submittedAt?: timestamp;
}

interface Checklist {
  caseId: string;
  items: ChecklistItem[];
  generatedAt: timestamp;
}

interface ChecklistItem {
  itemId: string;
  description: string;
  type: 'document' | 'action' | 'information';
  required: boolean;
  completed: boolean;
  documentType?: string;
}

interface PreVerificationReport {
  caseId: string;
  readinessScore: number;
  status: 'ready' | 'needs_work';
  completedItems: string[];
  pendingItems: string[];
  identifiedIssues: Issue[];
  preFilledForms: FormDraft[];
  generatedAt: timestamp;
}

interface FormDraft {
  formType: string;
  fields: Map<fieldName, value>;
  confidence: number;
}

interface PolicyRule {
  ruleId: string;
  condition: string;
  action: 'require_document' | 'mark_optional' | 'flag_for_review';
  parameters: Map<string, any>;
}
```

**External Dependencies**:
- DynamoDB for case storage
- Amazon Bedrock for policy reasoning and form generation
- EventBridge for case status events

### 5. Staff Portal Service

**Responsibility**: Provide bank staff interface for case review and approval

**Key Operations**:
- `listPendingCases(filters)`: Return cases awaiting review
- `getCaseDetails(caseId)`: Return complete case information
- `approveCase(caseId, staffId)`: Mark case as pre-approved
- `requestCorrections(caseId, staffId, comments)`: Request user corrections
- `addComment(caseId, staffId, comment)`: Add staff comment to case
- `generateReferenceNumber(caseId)`: Create branch visit reference

**Data Model**:
```typescript
interface StaffUser {
  staffId: string;
  name: string;
  role: 'reviewer' | 'senior_reviewer' | 'admin';
  branchCode: string;
}

interface StaffAction {
  actionId: string;
  caseId: string;
  staffId: string;
  actionType: 'view' | 'approve' | 'request_correction' | 'comment';
  details: string;
  timestamp: timestamp;
}

interface CorrectionRequest {
  requestId: string;
  caseId: string;
  staffId: string;
  comments: string;
  specificIssues: string[];
  requestedAt: timestamp;
}

interface BranchVisitReference {
  referenceNumber: string;
  caseId: string;
  branchCode: string;
  validUntil: timestamp;
  generatedAt: timestamp;
}
```

**External Dependencies**:
- DynamoDB for staff data and actions
- RDS for audit logging
- EventBridge for staff action events

### 6. Notification Service

**Responsibility**: Send notifications to users via SMS

**Key Operations**:
- `sendOTP(mobileNumber, otp)`: Send authentication OTP
- `sendStatusUpdate(userId, caseId, status)`: Notify case status change
- `sendCorrectionRequest(userId, caseId, details)`: Notify correction needed
- `sendReminder(userId, caseId)`: Send incomplete case reminder
- `sendApproval(userId, caseId, referenceNumber)`: Send pre-approval notification

**Data Model**:
```typescript
interface Notification {
  notificationId: string;
  userId: string;
  type: 'otp' | 'status_update' | 'correction_request' | 'reminder' | 'approval';
  message: string;
  sentAt: timestamp;
  deliveryStatus: 'pending' | 'sent' | 'failed';
}
```

**External Dependencies**:
- Amazon SQS for notification queue
- Amazon SNS for SMS delivery
- DynamoDB for notification tracking

### 7. Audit Service

**Responsibility**: Maintain immutable audit logs for compliance

**Key Operations**:
- `logEvent(eventType, userId, details)`: Record audit event
- `generateAuditReport(startDate, endDate, filters)`: Create compliance report
- `verifyLogIntegrity()`: Check for tampering

**Data Model**:
```typescript
interface AuditLogEntry {
  logId: string;
  timestamp: timestamp;
  eventType: string;
  userId?: string;
  staffId?: string;
  caseId?: string;
  documentId?: string;
  action: string;
  beforeValue?: string;
  afterValue?: string;
  ipAddress: string;
  userAgent: string;
  hash: string; // For tamper detection
}
```

**External Dependencies**:
- Amazon RDS (PostgreSQL) for audit log storage
- AWS KMS for log signing

### 8. Policy Engine

**Responsibility**: Evaluate business rules and determine document requirements

**Key Operations**:
- `evaluateRules(caseId, context)`: Apply all relevant policy rules
- `determineRequiredDocuments(taskType, responses)`: Calculate document list
- `checkSpecialApprovalNeeded(caseId)`: Flag cases needing senior review

**Implementation Approach**:
The Policy Engine uses a hybrid approach:
1. **Rule-based logic** for deterministic policies (claim amount thresholds, document expiry)
2. **LLM-based reasoning** via Amazon Bedrock for complex policy interpretation

**Data Model**:
```typescript
interface PolicyContext {
  taskType: string;
  claimAmount?: number;
  relationship?: string;
  accountType?: string;
  questionnaireResponses: Map<string, any>;
}

interface RuleEvaluationResult {
  appliedRules: string[];
  requiredDocuments: string[];
  optionalDocuments: string[];
  specialApprovalNeeded: boolean;
  reasoning: string;
}
```

**External Dependencies**:
- Amazon Bedrock for complex rule reasoning
- DynamoDB for rule definitions

## Data Models

### DynamoDB Table Design

**Users Table**
- Partition Key: `userId`
- Attributes: `mobileNumber`, `profileData`, `createdAt`, `updatedAt`
- GSI: `mobileNumber-index` for lookup by phone

**Sessions Table**
- Partition Key: `sessionToken`
- TTL: `expiresAt`
- Attributes: `userId`, `createdAt`

**Cases Table**
- Partition Key: `caseId`
- Attributes: `userId`, `taskType`, `status`, `questionnaireResponses`, `requiredDocuments`, `uploadedDocuments`, `readinessScore`, timestamps
- GSI: `userId-status-index` for user's case listing
- GSI: `status-submittedAt-index` for staff portal filtering

**Documents Table**
- Partition Key: `documentId`
- Attributes: `caseId`, `s3Key`, `documentType`, `classificationConfidence`, `status`, `version`, timestamps
- GSI: `caseId-index` for case document listing

**ExtractedData Table**
- Partition Key: `documentId`
- Attributes: `fields`, `confidence`, `extractedAt`

**Notifications Table**
- Partition Key: `notificationId`
- Attributes: `userId`, `type`, `message`, `sentAt`, `deliveryStatus`
- GSI: `userId-sentAt-index` for user notification history

**StaffUsers Table**
- Partition Key: `staffId`
- Attributes: `name`, `role`, `branchCode`

### RDS Schema (PostgreSQL)

**audit_logs Table**
```sql
CREATE TABLE audit_logs (
  log_id UUID PRIMARY KEY,
  timestamp TIMESTAMPTZ NOT NULL,
  event_type VARCHAR(100) NOT NULL,
  user_id VARCHAR(100),
  staff_id VARCHAR(100),
  case_id VARCHAR(100),
  document_id VARCHAR(100),
  action VARCHAR(255) NOT NULL,
  before_value TEXT,
  after_value TEXT,
  ip_address INET,
  user_agent TEXT,
  hash VARCHAR(64) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_user ON audit_logs(user_id);
CREATE INDEX idx_audit_case ON audit_logs(case_id);
CREATE INDEX idx_audit_event_type ON audit_logs(event_type);
```

### S3 Bucket Structure

```
banking-docs-{environment}/
├── documents/
│   ├── {caseId}/
│   │   ├── {documentId}_v1.pdf
│   │   ├── {documentId}_v2.pdf
│   │   └── ...
├── generated-forms/
│   └── {caseId}/
│       └── {formType}.pdf
└── reports/
    └── {caseId}/
        └── pre-verification-report.pdf
```

**S3 Configuration**:
- Server-side encryption with AWS KMS
- Versioning enabled
- Lifecycle policy: Archive to Glacier after 90 days, retain for 7 years
- Access logging enabled

## Error Handling

### Error Categories

1. **Validation Errors** (4xx)
   - Invalid input format
   - Missing required fields
   - Business rule violations
   - Response: Return specific error message with field-level details

2. **Authentication Errors** (401, 403)
   - Invalid or expired session token
   - Insufficient permissions
   - Response: Return error code and require re-authentication

3. **Resource Not Found** (404)
   - Case, document, or user not found
   - Response: Return error with resource type

4. **Rate Limiting** (429)
   - Too many OTP requests
   - Too many API calls
   - Response: Return retry-after header

5. **Service Errors** (5xx)
   - AWS service failures (Textract, Bedrock)
   - Database connection issues
   - Response: Return generic error, log details, trigger alert

### Error Handling Strategy

**Retry Logic**:
- Exponential backoff for transient AWS service errors
- Maximum 3 retries for idempotent operations
- Dead letter queue for failed async operations

**Circuit Breaker**:
- Implement circuit breaker for external service calls
- Open circuit after 5 consecutive failures
- Half-open state after 30 seconds

**Graceful Degradation**:
- If Bedrock is unavailable, fall back to rule-based policy engine only
- If Textract fails, allow manual data entry
- If SNS fails, queue notifications for retry

**Error Logging**:
- Log all errors to CloudWatch with correlation IDs
- Include request context and stack traces
- Set up CloudWatch alarms for error rate thresholds

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for universal correctness properties.

### Unit Testing

Unit tests focus on:
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, expired documents)
- Error conditions (invalid OTP, missing documents, policy violations)
- Integration points between services
- AWS service mock responses

**Testing Framework**: Jest for TypeScript/Node.js Lambda functions

**Coverage Target**: Minimum 80% code coverage

### Property-Based Testing

Property-based tests verify universal properties across randomized inputs using a PBT library.

**Testing Framework**: fast-check for TypeScript

**Configuration**: Minimum 100 iterations per property test

**Test Tagging**: Each property test must include a comment referencing the design document property:
```typescript
// Feature: banking-document-assistant, Property 1: OTP validation consistency
```

### Integration Testing

- Test complete workflows end-to-end
- Use LocalStack for local AWS service emulation
- Test event-driven flows through EventBridge

### Security Testing

- Penetration testing for API endpoints
- Encryption verification for data at rest and in transit
- IAM policy validation
- OWASP Top 10 vulnerability scanning

### Performance Testing

- Load testing with 1000 concurrent users
- Document processing latency under 15 seconds
- API response time under 500ms for 95th percentile


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: OTP Validation Time Window

*For any* valid OTP and timestamp, if the OTP is verified within 5 minutes of generation, the system should create or authenticate a session.

**Validates: Requirements 1.2**

### Property 2: OTP Retry Limit Enforcement

*For any* mobile number and sequence of incorrect OTP attempts, after 3 failed attempts, the system should block further authentication attempts for that mobile number.

**Validates: Requirements 1.3, 1.4**

### Property 3: Session Token Expiry

*For any* session token, if the token's expiry time is in the past, the system should reject authentication and require re-authentication.

**Validates: Requirements 1.5, 1.6**

### Property 4: Profile Update Round Trip

*For any* valid profile data update, persisting the update and then retrieving the profile should return the updated values.

**Validates: Requirements 1.7**

### Property 5: Task Selection Creates Case

*For any* task type, when a user confirms task selection, the system should create a new case with that task type associated.

**Validates: Requirements 2.4**

### Property 6: Incomplete Case Resumption

*For any* case with status "draft" or "in_progress", the system should allow the user to resume that case from the task selection screen.

**Validates: Requirements 2.5**

### Property 7: Questionnaire First Question

*For any* task type, when a case is created, the system should return the first question relevant to that task type.

**Validates: Requirements 3.1**

### Property 8: Question Response Validation

*For any* question and answer pair, the system should validate the response format according to the question's validation rules before accepting it.

**Validates: Requirements 3.2**

### Property 9: High-Value Claim Policy

*For any* death claim case where the claim amount exceeds 500,000 INR, the system should include succession certificate in the required documents list.

**Validates: Requirements 3.3, 9.1**

### Property 10: Low-Value Family Claim Policy

*For any* death claim case where the relationship is "spouse" or "child" and the claim amount is below 500,000 INR, the system should mark succession certificate as optional.

**Validates: Requirements 3.4, 9.2**

### Property 11: Complete Questionnaire Generates Checklist

*For any* case where all required questions have been answered, the system should generate a personalized document checklist.

**Validates: Requirements 3.5**

### Property 12: Questionnaire Progress Round Trip

*For any* case with saved questionnaire responses, retrieving the case should return all previously saved responses unchanged.

**Validates: Requirements 3.6**

### Property 13: Navigation Preserves Answers

*For any* sequence of forward and backward navigation through the questionnaire, previously entered answers should remain unchanged.

**Validates: Requirements 3.7**

### Property 14: File Upload Format Validation

*For any* uploaded file, the system should accept the file if and only if it is in JPEG, PNG, or PDF format and is 10MB or smaller.

**Validates: Requirements 4.1**

### Property 15: Document Storage Encryption

*For any* uploaded document, the stored file in S3 should be encrypted using AES-256 encryption.

**Validates: Requirements 4.2, 10.4**

### Property 16: Document Classification Returns Type

*For any* uploaded document, the AI classification should return a valid document type from the supported types list.

**Validates: Requirements 4.3, 4.4**

### Property 17: Classification Confirmation Updates Checklist

*For any* document classification confirmation, the corresponding document type should be marked as provided in the case checklist.

**Validates: Requirements 4.5**

### Property 18: Document Versioning on Replacement

*For any* document replacement upload, the previous version should be archived (version incremented) and the new document should become the active version.

**Validates: Requirements 4.7**

### Property 19: Complete Documents Enable Submission

*For any* case where all required documents from the checklist have been uploaded, the submission review step should be enabled.

**Validates: Requirements 4.8**

### Property 20: Document Field Extraction Completeness

*For any* document of a known type (death certificate, PAN, Aadhaar), the extraction should identify all required fields for that document type.

**Validates: Requirements 5.2, 5.3**

### Property 21: Document Expiry Validation

*For any* document with an expiry date field, if the expiry date is in the past, the system should flag the document as expired.

**Validates: Requirements 5.4**

### Property 22: Low Confidence Flagging

*For any* document extraction where the confidence score is below 70%, the system should flag the document as requiring manual review.

**Validates: Requirements 5.5**

### Property 23: Data Discrepancy Detection

*For any* extracted field value that differs from the corresponding user-provided value, the system should highlight the discrepancy.

**Validates: Requirements 5.6**

### Property 24: Form Population from Extracted Data

*For any* case where all documents are validated, the generated form drafts should contain field values populated from the extracted document data.

**Validates: Requirements 5.8, 6.2**

### Property 25: Pre-Verification Report Completeness

*For any* generated pre-verification report, it should include document completeness status, identified issues list, and a readiness score.

**Validates: Requirements 6.5**

### Property 26: Readiness Score Status Determination

*For any* case with a readiness score above 80%, the case status should be marked as "ready for branch visit"; for scores below 80%, the system should provide a list of specific actions needed.

**Validates: Requirements 6.6, 6.7**

### Property 27: Staff Case List Sorting

*For any* staff portal query for pending cases, the returned cases should be sorted by submission date in ascending order (oldest first).

**Validates: Requirements 7.1**

### Property 28: Case Approval Workflow

*For any* case approval action by bank staff, the case status should update to "pre-approved for visit" and a notification should be triggered to the user.

**Validates: Requirements 7.3**

### Property 29: Staff Action Audit Logging

*For any* action taken by bank staff (view, approve, comment, request correction), an audit log entry should be created with the staff identifier, timestamp, and action details.

**Validates: Requirements 7.6, 10.2**

### Property 30: Pre-Approval Generates Reference Number

*For any* case that is pre-approved, the system should generate a unique reference number for branch visit.

**Validates: Requirements 7.7**

### Property 31: Status Change Triggers Notification

*For any* case status change, a notification should be sent to the user's mobile number.

**Validates: Requirements 8.1**

### Property 32: User Dashboard Shows Active Cases

*For any* user, viewing the dashboard should return all cases belonging to that user with status "draft", "in_progress", "submitted", "under_review", or "needs_correction".

**Validates: Requirements 8.2**

### Property 33: Status History Completeness

*For any* case, the status history should contain an entry for every status transition that has occurred, with timestamps in chronological order.

**Validates: Requirements 8.6**

### Property 34: Policy Rule Application Consistency

*For any* case and task type, applying the policy rules should produce the same required documents list given the same questionnaire responses.

**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 35: Policy Rule Temporal Consistency

*For any* case, the policy rules applied should be the rules that were active at the time the case was created, not the current rules.

**Validates: Requirements 9.6**

### Property 36: Document Upload Audit Logging

*For any* document upload, an audit log entry should be created containing the user identifier, timestamp, document type, and document identifier.

**Validates: Requirements 10.1**

### Property 37: Data Modification Audit Trail

*For any* data modification operation, an audit log entry should be created containing the before value, after value, timestamp, and user/staff identifier.

**Validates: Requirements 10.3**

### Property 38: Audit Log Immutability

*For any* audit log entry, once created, it should not be modifiable or deletable (immutable).

**Validates: Requirements 10.6**

### Property 39: Compliance Report Date Range Accuracy

*For any* compliance report request with a specified date range, the report should include all and only audit log entries with timestamps within that range.

**Validates: Requirements 10.7**

### Property 40: Data Anonymization Preserves Audit Integrity

*For any* user data deletion request, personal data fields should be anonymized while audit log entries remain intact and unchanged.

**Validates: Requirements 10.9**
