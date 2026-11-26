# One Door — Church Edition
A GGI Solutions product. One link. Your entire ministry.

## Approved scope
Connect: public church page, service information, giving and streaming links, QR codes, digital bulletin, events and visitor connection.
Community: authenticated member portal, church announcements, ministry channels and notifications.
Studio: church onboarding, branding, page editing, membership and role administration.
Central: platform administration, subscriptions, support and organizational licensing.

## Architecture decisions
Use a single database-backed application with stable church slugs and explicit draft/published states. Publishing updates data, not deployments. Use durable authenticated identities and tenant-scoped authorization enforced in the database and server. Separate public page data from member records. All commercial resources must be provisioned under company ownership. No legacy storage or credentials are migrated automatically. Preserve the existing application and its production branch. Use isolated development and staging resources before production.

## Initial data model
Churches, church memberships, public pages, ministry groups, group memberships, announcements, events and audit events. Each private record must have a church identifier. Roles: owner, administrator, ministry leader, member. Group access is explicit. No client-controlled role escalation. Public reads limited to explicitly published content. Fellowship access will require explicit church authorization and will not grant blanket access to private member data.

## Delivery order
1. Verify dependencies, authentication, legacy rendering and publishing behavior. Establish commercial development resources.
2. Implement and test tenant isolation, registration and church onboarding.
3. Implement public page editor and publishing, QR codes and church bulletin.
4. Implement member invitations, announcements and ministry channels.
5. Add subscriptions, operational monitoring and pilot onboarding.

## Acceptance gates
Cross-tenant read/write attempts fail; anonymous users cannot read private content; members cannot promote themselves; draft pages are inaccessible publicly; published links remain stable across updates; input validation and rate limits are enforced; accessibility and mobile layout verified; backups and recovery tested. No live deployment before staging verification. SEO: canonical URLs, unique metadata, Open Graph, structured data, sitemap and robots directives; private routes excluded from indexing. No sensitive pastoral records or children's messaging in initial release. Giving and streaming are links to existing providers.

## Audit findings (2026-11-26)
Legacy source uses cookie-based card ownership, remote/local file storage and a deployment-per-card publishing flow. Existing documentation is partly stale. Reuse validation, QR generation, visual design and preview concepts after testing. Replace storage and publishing for the church edition. Current build, security and live runtime have not yet been verified.
