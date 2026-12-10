# effective-disco
Our ETL pipeline, such as it is, needs a lot of refactoring. LLM tools can help, but we need to have a robust issue and milestone tracking system we can point them at to keep the work coherent and reduce context drift in our prompts.


Excel/OData Development Workflow

Purpose

This repository provides version control, issue tracking, milestones, and development continuity for an Excel-based data ingestion application using VBA and Power Query.

Development environment

Excel remains the authoritative development and execution environment.
VBA and Power Query code is edited and tested within Excel.
GitHub stores sanitized, plain-text copies of approved source code.
Production workbooks and operational data are not uploaded.

Source code onboarding

Identify an existing VBA module or Power Query query.
Review its complete source code for credentials, confidential information, and sensitive identifiers.
Sanitize the source without changing its functional behavior.
Verify that the sanitized version is suitable for repository storage.
Upload the approved source as a plain-text file.

Change management

Create a development branch for the intended changes.
Identify and record which queries or modules are being modified.
Make changes within Excel.
Test the changes in Excel.
Export the updated source code.
Review the exported code for sensitive information.
Manually upload the changed files to the development branch.
Review the differences against the existing repository versions.
Commit the changes.
Merge the branch through a pull request.

Development continuity

At the beginning of each development session:

Review this README.
Identify the current development branch.
Review open issues and milestones.
Identify the modules and queries currently under development.
Review relevant changes from the previous session.
Resume development in Excel.

At the end of each session:

Record completed work.
Update relevant issues.
Document unresolved problems and next steps.
Identify any source files changed in Excel but not yet committed.
Update the active development branch when appropriate.

Security boundary

Only reviewed, sanitized source code and non-confidential development documentation may be uploaded.

Financial data, personnel records, authentication credentials, production workbooks, and query results remain outside the repository.

Copilot collaboration

When beginning a new Copilot conversation, provide the repository URL and request a review of the README, current development branch, open issues, and relevant source files.

Copilot should use the repository's documented workflow as development context, while treating the current Excel implementation as authoritative whenever repository copies are not synchronized.
