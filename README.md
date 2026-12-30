# business_internship-04
acceptance criteria matrix
BUSINESS ANALYST INTERNSHIP
Task 04: Present Acceptance Criteria
Organization: Swynex Technologies
Project: Order Fulfillment Process Analysis
Prepared by:Vavila Aravind
Contact: varavindu124@gmail.com
Phone number: +91 7207595648

1. Introduction
This report documents the acceptance criteria for the simulated order fulfillment improvement project as part of the Swynex Business Analyst Internship Task 04.
The purpose of this assignment is to convert business requirements into clear, measurable and testable acceptance criteria using the Given–When–Then format.
The project focuses on defining expected system behaviour for order identification, fulfillment stages, elapsed time, exception handling, ownership and order completion.
2. Project Objectives
The main objectives of this assignment are:
Identify business requirements for the order fulfillment process.
Convert business requirements into Given–When–Then acceptance criteria.
Prepare a structured acceptance criteria matrix.
Define validation scenarios for testing business rules.
Compare expected and observed results.
Document validation evidence.
Establish a reproducible original-to-output workflow.
Document assumptions and limitations.
3. Dataset Description
The supplied practice dataset,used as the input for this assignment.
Based on the previous project analysis, the dataset contains 160 records and five fields.
The fields are:
Order_ID: Unique identifier assigned to each order.
Stage: Current order fulfillment stage.
Elapsed_Hours: Time recorded for the order in hours.
Owner: Person or team responsible for the order.
Exception: Exception associated with the order.
The four fulfillment stages identified in the previous analysis are:
Received
Processing
Shipped
Complete
Tools Used:
Microsoft Excel – Preparing business requirements and acceptance criteria matrices.
Google Docs  – Preparing the final report.
GitHub – Maintaining project deliverables and documentation.
The original CSV file is preserved, and a separate working copy is used for analysis and validation.
4. Business Requirements


5. Acceptance Criteria
Acceptance criteria describe the conditions that must be satisfied for a business requirement to be considered acceptable.
The Given–When–Then format was used.
Given – Describes the initial condition.
When – Describes the action or event.
Then – Describes the expected outcome.
5.1 Acceptance Criteria Matrix

AC ID
Requirement ID
Given
When
Then
AC01
BR01
A unique Order ID is provided.
The order is submitted.
The system should accept the order.
AC02
BR01
An Order ID already exists.
A duplicate order is submitted.
The system should reject the duplicate ID.
AC03
BR02
A valid fulfillment stage is provided.
The order stage is checked.
The system should accept the valid stage.
AC04
BR02
An invalid fulfillment stage is provided.
The order is submitted.
The system should reject the invalid stage.
AC05
BR03
A valid elapsed time is provided.
The elapsed time is checked.
The system should accept a non-negative numeric value.
AC06
BR03
A negative elapsed time is provided.
The order is submitted.
The system should reject the invalid value.
AC07
BR04
An order contains an exception.
The record is reviewed.
The exception should be identified and recorded.
AC08
BR05
An order has an assigned owner.
The record is checked.
The system should accept the record.
AC09
BR05
An order does not have an assigned owner.
The record is checked.
The missing owner should be flagged.
AC10
BR06
An order is marked as completed.
The fulfillment stage is checked.
The stage should be Complete.

6. Validation Plan
Validation testing is performed to determine whether the proposed acceptance criteria are clear, measurable and testable.
The following validation scenarios are defined.
 Validation Test Cases


 Validation Evidence
Validation evidence will be maintained through Microsoft Excel screenshots and test result records.
T01:

T02:

T03:


7. Assumptions
The following assumptions were considered:
The supplied dataset represents a fictional order fulfillment process.
Order IDs are expected to be unique.
Valid fulfillment stages are Received, Processing, Shipped and Complete.
Elapsed time must be a non-negative numeric value.
Every order should have an assigned owner.
Exception information should be recorded whenever applicable.
Additional invalid test records are synthetic examples created for validation.
8. Limitations
The project is based on a fictional practice dataset.
No real order management system was accessed.
No production application or database was used to execute system-level tests.
Acceptance criteria represent proposed business rules.
Actual system behaviour cannot be confirmed without access to an implementation.
Validation results must be supported by actual Excel test evidence.
9. Conclusion
This assignment helped translate business requirements into structured and measurable acceptance criteria using the Given–When–Then approach.
An acceptance criteria matrix was prepared to define the expected behaviour of the simulated order fulfillment process.
Validation scenarios were also defined to verify important business rules, including unique order identification, valid fulfillment stages, elapsed time and ownership information.
The assignment demonstrates the importance of clear business requirements, testable acceptance criteria and documented validation procedures in business analysis.




