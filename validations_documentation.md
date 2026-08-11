# Codebase Validations Documentation

This document summarizes the server-side input validations applied across different DTOs (Data Transfer Objects) and entities in the **LegacyLoop Lite** system.

---

## 1. User & Authentication Validations
Located in: [UserDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/user-service/src/main/java/com/legacyloop/user/dto/UserDtos.java) & [AuthDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/user-service/src/main/java/com/legacyloop/user/dto/AuthDtos.java)

| Request Object | Field Name | Validation Annotations | Description / Rules |
| :--- | :--- | :--- | :--- |
| **`RegisterRequest`** | `email` | `@NotBlank`, `@Email`, `@Size(max = 180)` | Must be a valid email format under 180 characters. |
| | `password` | `@NotBlank`, `@Size(min = 8, max = 64)` | Passwords must be between 8 and 64 characters. |
| | `firstName` | `@NotBlank`, `@Size(min = 2, max = 60)` | Name must be between 2 and 60 characters. |
| | `lastName` | `@NotBlank`, `@Size(min = 1, max = 60)` | Last name must be between 1 and 60 characters. |
| | `role` | `@NotBlank` | Role string is mandatory. |
| | `institutionId` | `@NotNull` | Every user must belong to an institution. |
| **`VerifyOtpRequest`**| `otp` | `@NotBlank`, `@Pattern(regexp = "^\\d{6}$")`| Verification code must be exactly 6 digits. |

---

## 2. Profiles (Student & Alumni)
Located in: [ProfileDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/user-service/src/main/java/com/legacyloop/user/dto/ProfileDtos.java)

| Profile Type | Field Name | Validation Annotations | Description / Rules |
| :--- | :--- | :--- | :--- |
| **`StudentProfile`** | `cgpa` | `@DecimalMin("0.0")`, `@DecimalMax("10.0")`| CGPA must be a decimal value between 0.0 and 10.0. |
| | `tenthPercentage` | `@DecimalMin("0.0")`, `@DecimalMax("100.0")`| Tenth standard percentage cap. |
| | `twelfthPercentage`| `@DecimalMin("0.0")`, `@DecimalMax("100.0")`| Twelfth standard percentage cap. |
| | `graduationYear` | `@Min(1950)`, `@Max(2100)` | Expected graduation year bounds. |
| | `backlogs` | `@Min(0)`, `@Max(50)` | Current active backlogs count. |
| | `headline` | `@Size(max = 160)` | Max character limit for resume headline. |
| | `about` | `@Size(max = 2000)` | Max character limit for profile bio. |
| | `linkedinUrl` / `githubUrl` | `@Size(max = 300)` | Max length for external profile links. |
| **`AlumniProfile`** | `totalExperienceMonths`| `@Min(0)`, `@Max(720)` | Work experience capped up to 60 years. |

---

## 3. Institutions & Academic Units
Located in: [InstitutionDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/user-service/src/main/java/com/legacyloop/user/dto/InstitutionDtos.java)

| Request Object | Field Name | Validation Annotations | Description / Rules |
| :--- | :--- | :--- | :--- |
| **`InstitutionRequest`**| `code` | `@NotBlank`, `@Size(max = 32)`, `@Pattern(regexp = "^[A-Z][A-Z0-9_-]{1,31}$")` | Institution unique code must be uppercase alphanumeric and start with a letter. |
| | `name` | `@NotBlank`, `@Size(max = 160)` | Max name length. |
| | `identifierPattern`| `@Size(max = 200)` | RegEx pattern matching the student roll number format. |

---

## 4. Jobs & Companies
Located in: [JobDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/career-service/src/main/java/com/legacyloop/career/dto/JobDtos.java) & [CompanyDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/career-service/src/main/java/com/legacyloop/career/dto/CompanyDtos.java)

| Request Object | Field Name | Validation Annotations | Description / Rules |
| :--- | :--- | :--- | :--- |
| **`JobRequest`** | `title` | `@NotBlank`, `@Size(max = 160)` | Job title limit. |
| | `description` | `@NotBlank`, `@Size(max = 8000)` | Complete detailed job specification length. |
| | `companyId` | `@NotNull` | Target company selection is required. |
| | `jobType` / `workMode` | `@NotBlank` | Enforced categorization constraints. |
| | `salaryMin` / `salaryMax`| `@DecimalMin("0.0")` | Non-negative compensation package limits. |
| | `minCgpa` | `@DecimalMin("0.0")`, `@DecimalMax("10.0")`| Minimum eligible CGPA. |
| | `maxBacklogs` | `@Min(0)` | Maximum allowed backlogs cutoff parameter. |
| **`CompanyRequest`** | `name` | `@NotBlank`, `@Size(max = 120)` | Company name character bounds. |

---

## 5. Billing & Subscription Plans
Located in: [BillingDtos.java](file:///d:/Latest%20LegacyLoop/Leagacy%20Loop/legacyloop-lite/backend/user-service/src/main/java/com/legacyloop/user/dto/BillingDtos.java)

| Request Object | Field Name | Validation Annotations | Description / Rules |
| :--- | :--- | :--- | :--- |
| **`PlanRequest`** | `code` | `@NotBlank`, `@Size(max = 48)`, `@Pattern(regexp = "^[A-Z][A-Z0-9_]{2,47}$")` | Uppercase alphanumeric code. |
| | `amountPaise` | `@NotNull`, `@Min(100)` | Billed amount must be at least 1.00 INR (100 paise). |
| | `durationDays` | `@NotNull`, `@Min(1)` | Plan duration must be at least 1 day. |
