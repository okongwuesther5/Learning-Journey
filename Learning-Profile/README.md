# Academic Achievement Tracker Smart Contract

A decentralized platform for managing educational courses, student enrollments, achievements, and certifications with instructor verification and progress tracking on the Stacks blockchain.

## Overview

The Academic Achievement Tracker is a comprehensive smart contract system that enables educational institutions, instructors, and students to manage courses, track progress, issue certificates, and maintain academic records in a transparent and verifiable manner on the blockchain.

## Features

### Core Functionality

- **Course Management**: Create, modify, and manage educational courses
- **Student Enrollment**: Register students for courses with prerequisite verification
- **Progress Tracking**: Monitor student progress and completion status
- **Achievement System**: Gamified learning with achievement templates and rewards
- **Digital Certificates**: Issue and verify academic certificates
- **Instructor Profiles**: Professional profiles with verification system
- **Course Reviews**: Student feedback and rating system
- **Platform Administration**: Maintenance mode and fee management

### Key Components

1. **Course Catalog**: Comprehensive course information storage
2. **Enrollment System**: Student registration and progress management
3. **Achievement Registry**: Template-based achievement system
4. **Certificate Management**: Digital certificate issuance and verification
5. **User Profiles**: Academic and professional profile management
6. **Evaluation System**: Course rating and feedback mechanism

## Smart Contract Structure

### Constants

- Error codes for comprehensive error handling (1000-1009)
- Platform configuration (max lengths, passing grades, etc.)
- Platform administrator address

### Data Variables

- Course, achievement, and certificate ID counters
- Platform maintenance mode status
- Enrollment cost configuration

### Data Maps

- `educational-course-catalog`: Course information storage
- `student-course-registrations`: Enrollment and progress tracking
- `achievement-template-registry`: Achievement definitions
- `student-earned-achievements`: Individual achievement records
- `issued-digital-certificates`: Certificate issuance and verification
- `learner-academic-profiles`: Student profile management
- `educator-professional-profiles`: Instructor verification system
- `student-course-evaluations`: Course feedback system

## Public Functions

### Course Management

#### `establish-new-educational-course`
Creates a new course with detailed information.

**Parameters:**
- `course-title` (string-ascii 100): Course title
- `course-description` (string-ascii 500): Detailed description
- `credit-value` (uint): Credit hours for the course
- `difficulty-classification` (string-ascii 20): Difficulty level
- `prerequisite-course-list` (list 10 uint): Required prerequisite courses
- `maximum-student-enrollment` (uint): Maximum enrollment capacity

**Returns:** Course identifier (uint)

#### `modify-existing-course-details`
Updates existing course information (instructor only).

**Parameters:**
- `course-identifier` (uint): Target course ID
- `updated-title` (string-ascii 100): New course title
- `updated-description` (string-ascii 500): New description
- `active-status` (bool): Course active status

### Student Enrollment

#### `register-student-for-course`
Enrolls a student in a course with prerequisite and capacity checks.

**Parameters:**
- `target-course-id` (uint): Course to enroll in

**Requirements:**
- Platform operational status
- Course active and has capacity
- Student meets prerequisites
- Sufficient STX balance for enrollment fee

#### `update-student-course-progress`
Updates student progress (instructor only).

**Parameters:**
- `target-student` (principal): Student account
- `course-identifier` (uint): Course ID
- `new-progress-percentage` (uint): Progress percentage (0-100)

### Achievement System

#### `create-new-achievement-template`
Creates a new achievement template (administrator only).

**Parameters:**
- `achievement-name` (string-ascii 100): Achievement name
- `achievement-description` (string-ascii 500): Description
- `achievement-category` (string-ascii 50): Category classification
- `point-reward` (uint): Reward points value
- `completion-requirements` (string-ascii 300): Requirements description

#### `grant-achievement-to-student`
Awards an achievement to a student.

**Parameters:**
- `recipient-student` (principal): Student account
- `achievement-identifier` (uint): Achievement ID
- `performance-score` (uint): Performance score (0-100)
- `additional-notes` (optional string-ascii 200): Optional notes

### Certificate Management

#### `issue-completion-certificate`
Issues a completion certificate (instructor only).

**Parameters:**
- `certificate-recipient` (principal): Student account
- `completed-course-id` (uint): Course ID
- `final-examination-score` (uint): Final score (must be >= 60)
- `letter-grade` (string-ascii 10): Letter grade

**Returns:** Certificate identifier (uint)

#### `revoke-issued-certificate`
Revokes a previously issued certificate.

**Parameters:**
- `certificate-identifier` (uint): Certificate to revoke

### Course Evaluation

#### `submit-course-evaluation`
Submits course evaluation (completed students only).

**Parameters:**
- `evaluated-course-id` (uint): Course ID
- `student-rating` (uint): Rating (1-5 scale)
- `written-review` (optional string-ascii 300): Optional written feedback

### Platform Administration

#### `activate-maintenance-mode` / `deactivate-maintenance-mode`
Controls platform maintenance status (administrator only).

#### `adjust-enrollment-fee`
Updates enrollment fee amount (administrator only).

**Parameters:**
- `new-fee-amount` (uint): New fee in microSTX

#### `verify-instructor-credentials`
Verifies instructor credentials (administrator only).

**Parameters:**
- `instructor-to-verify` (principal): Instructor account

## Read-Only Functions

### Data Retrieval

- `retrieve-course-information(course-identifier)`: Get course details
- `retrieve-student-enrollment-details(student, course-id)`: Get enrollment info
- `retrieve-achievement-template(achievement-id)`: Get achievement template
- `retrieve-student-achievement-record(student, achievement-id)`: Get achievement record
- `retrieve-certificate-details(certificate-id)`: Get certificate information
- `retrieve-student-academic-profile(student)`: Get student profile
- `retrieve-instructor-professional-profile(instructor)`: Get instructor profile
- `retrieve-course-evaluation(student, course-id)`: Get course evaluation
- `retrieve-platform-configuration-information()`: Get platform settings

### Verification

#### `verify-certificate-authenticity`
Verifies certificate authenticity and returns details.

**Parameters:**
- `certificate-identifier` (uint): Certificate ID to verify

**Returns:** Certificate authenticity information including holder, course, grade, and verification hash

## Error Codes

- `1000`: Unauthorized access
- `1001`: Resource not found
- `1002`: Duplicate entry exists
- `1003`: Invalid input data
- `1004`: Insufficient balance
- `1005`: Course inactive
- `1006`: Prerequisites not met
- `1007`: Achievement disabled
- `1008`: Score out of range
- `1009`: Enrollment capacity reached

## Configuration

### Platform Settings

- **Maximum course title length**: 100 characters
- **Maximum description length**: 500 characters
- **Minimum passing grade**: 60 points
- **Maximum possible score**: 100 points
- **Default enrollment cost**: 1,000,000 microSTX

### Academic Level System

Points-based leveling system:
- Level 1: 0-499 points
- Level 2: 500-1,999 points
- Level 3: 2,000-4,999 points
- Level 4: 5,000-9,999 points
- Level 5: 10,000+ points

## Usage Examples

### Creating a Course

```clarity
(contract-call? .academic-tracker establish-new-educational-course
  "Introduction to Blockchain"
  "A comprehensive course covering blockchain fundamentals"
  u3
  "Beginner"
  (list)
  u50
)
```

### Enrolling in a Course

```clarity
(contract-call? .academic-tracker register-student-for-course u1)
```

### Issuing a Certificate

```clarity
(contract-call? .academic-tracker issue-completion-certificate
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM
  u1
  u85
  "B+"
)
```

## Security Features

- **Access Control**: Role-based permissions for administrators, instructors, and students
- **Input Validation**: Comprehensive validation for all user inputs
- **Prerequisite Verification**: Automated checking of course prerequisites
- **Certificate Verification**: Cryptographic hash-based certificate authenticity
- **Duplicate Prevention**: Protection against duplicate enrollments and achievements

## Deployment

The contract is designed for deployment on the Stacks blockchain. The deploying address becomes the platform administrator with full administrative privileges.

### Prerequisites

- Stacks CLI installed
- Sufficient STX for deployment
- Testnet or mainnet access

### Post-Deployment Setup

1. Set appropriate enrollment fees
2. Create initial achievement templates
3. Verify instructor accounts
4. Configure platform parameters as needed