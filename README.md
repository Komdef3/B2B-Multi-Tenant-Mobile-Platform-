# B2B-Multi-Tenant-Mobile-Platform-
B2B Multi-Tenant Mobile Platform: Trail

Problem:
Academic institutions across Cameroon and sub-Saharan Africa face a persistent
administrative bottleneck in the issuance and verification of official student transcripts. The
traditional process is largely paper-based, time-consuming, and prone to fraud. A student who
has graduated from the University of Buea and is now based in Douala seeking employment or
graduate admission abroad faces a daunting multi-step process: physically visiting the
institution, paying unclear fees at a cashier, waiting weeks for a manually produced document,
and still having no mechanism by which the recipient can independently verify that the
document is authentic.
This creates a triple problem: the student faces delays and financial costs associated with travel,
the institution struggles with workload and paper-based records management, and the verifying
organisation, a foreign university or employer, has no reliable way to confirm document
authenticity. Transcript fraud is rampant under these conditions, eroding trust in academic
credentials from the region.
There is therefore a clear gap in last-mile digital delivery and cryptographic verification of
official academic documents between higher-education institutions and their stakeholders.

Solution:
Trail resolves this problem by providing a multi-tenant app that digitalises the entire lifecycle
of a transcript request, from student submission and mobile payment through to
cryptographically signed PDF generation and QR-based authenticity verification.
The platform connects students to their institution through a secure invite-based onboarding
system. Students submit requests from their mobile devices, pay using MTN Mobile Money or
Orange Money, and receive a professionally generated transcript PDF embedded with a
tamper-proof QR code. Administrators review, approve, and dispatch documents through a
dedicated dashboard. A verifier, be it an admissions officer or employer, simply scans the QR
code to instantly confirm the document's authenticity against the platform's verification
endpoint, without needing to contact the institution directly.
Trail's multi-tenant architecture means a single deployment serves multiple institutions
simultaneously, each with complete data isolation, branded documents, and independent
workflows.

Methods: Tools and Technology Stack
The platform is built on a carefully selected toolchain, with each tool serving a specific and
well-defined purpose in the system. Node.js provides the backend runtime environment, while
Express.js serves as the REST API framework. Prisma ORM manages database access and
schema versioning against a MySQL relational database. Vercel hosts the Express API as
serverless functions, and Vercel Blob provides secure storage for generated PDF transcripts.
Firebase Cloud Messaging and Expo Push Notifications handle push notification delivery
across mobile platforms. MTN Mobile Money and Orange Money APIs are integrated for
payment processing, while jsonwebtoken and the qrcode library handle QR token generation
and embedding. PDF generation with embedded QR codes and institution branding is
implemented using pdf-lib and PDFKit. Zod provides schema-based input validation at all API
boundaries. Security hardening is layered across Helmet, bcrypt, and AES-256 encryption. Jest
and Supertest cover the testing layer, Docker and GitHub Actions handle containerisation, and
the CI/CD pipeline, and ESLint with Prettier enforce code quality and formatting. Swagger and
OpenAPI provide comprehensive API documentation.
Trail is built on a clean three-tier architecture: a presentation layer comprising mobile clients
consuming the REST API; an application layer implemented as an Express.js server with
modular services and middleware; and a data layer accessing MySQL through Prisma ORM.
This clean separation of concerns ensures that changes to any one tier do not propagate
unpredictably into the others. The architecture follows a modular monolith pattern, with the
codebase organised into domain-specific modules under /src/modules. Each module owns its
controller, service, repository, routes, and validation schemas — a layout that mirrors the
bounded contexts of the business domain and makes the system both navigable and
independently testable.
