# ConnectNest

ConnectNest is a campus engagement platform that connects students with events,
groups, and each other. It is a React single-page app on a fully serverless AWS
backend, with all infrastructure defined as code using the AWS CDK.

Live site: **https://connectnestapp.com**

Built as a Harrisburg University senior capstone project (Project II).

ConnectNest is an independent student project. It is not affiliated with,
sponsored by, or endorsed by Harrisburg University.

![ConnectNest landing page](docs/images/landing.png)

## What this project demonstrates

- **Cloud architecture as code.** The whole platform (CDN, WAF, API, compute,
  data, auth, email, DNS, audit) is defined in AWS CDK across nine stacks and
  deploys with one command.
- **Serverless design.** Lambda, API Gateway, DynamoDB, and S3, with one table
  per entity, access-pattern-driven indexes, and a least-privilege IAM role per
  function.
- **Authentication and authorization.** Cognito with Google and Microsoft
  federation, JWT authorizers on every route, a token-verifying Lambda
  authorizer for WebSockets, and server-side membership checks. User identity
  always comes from the verified token.
- **Real-time features.** An API Gateway WebSocket API with a broadcast path
  from the write Lambdas to connected clients.
- **Trust and safety.** Text moderation plus Rekognition image scanning.
- **Production concerns.** Custom domain with TLS, branded transactional email
  with DKIM, audit logging, threat detection, and secrets kept out of source
  control.

## Features

- **Profiles:** major, interests, bio, avatar.
- **Events:** a month calendar (click an event to RSVP, click a date to create
  an event) alongside an event list, plus create, edit, delete, RSVP, and
  attendee lists.
- **Groups:** create and join groups, a group detail page with member list and
  its own feed. Posting to a group is restricted to members, enforced on the
  server.
- **Social feed:** posts with likes and comments (edit or delete your own), plus
  image attachments shown at their natural aspect ratio.
- **Messaging and notifications:** one-to-one direct messages and in-app
  notifications for RSVPs, comments, likes, and group joins.
- **Recommendations:** an explainable, rule-based "recommended for you" list of
  upcoming events.
- **Activity view:** a campus-wide digest of upcoming events, recent posts, and
  new groups.
- **Real-time updates:** new posts and events are pushed to connected clients
  over an API Gateway WebSocket API.
- **Sign-in:** email and password, Google, and Microsoft, with optional
  authenticator-app MFA that users turn on in Settings. Email sign-up requires
  a checkbox confirming the user is 18 or older and agrees to the Terms and
  Privacy Policy. Google and Microsoft sign-in show a consent line under the
  buttons and an onboarding checkbox for new accounts.
- **Trust and safety:** server-side text moderation and automatic image scanning
  with Amazon Rekognition.
- **Account lifecycle:** deactivate, delete with a 30-day grace period, and a
  scheduled purge, with an audit log. The purge removes the user's rows and
  Cognito account, deletes their uploads from S3, deletes their conversations
  once no other participant remains, and replaces the content of messages they
  sent in remaining conversations with a placeholder.
- **Legal pages and reporting:** Terms and Privacy pages that describe what the
  app actually does. Content can be reported by email to
  abuse@connectnestapp.com (general questions go to support@connectnestapp.com).
  There is no in-app report button.
- **No third-party requests for fonts or avatars:** fonts are self-hosted and
  default avatars are drawn locally from the user's initials.

## Architecture

![ConnectNest AWS architecture](docs/images/architecture.png)

How a request flows (numbers match the diagram):

1. The browser resolves `connectnestapp.com` in Route 53 and reaches CloudFront over HTTPS (ACM certificate), filtered by AWS WAF.
2. CloudFront serves the React app from a private S3 bucket (Origin Access Control).
3. Calls to `/api/*` are forwarded to API Gateway (HTTP API).
4. A Cognito JWT authorizer validates the token, then the matching Lambda runs.
5. The Lambda reads and writes DynamoDB (one table per entity).
6. Images upload to a private S3 bucket through a presigned URL; a Lambda sends them to Rekognition and deletes unsafe ones.
7. Real-time: the browser keeps a WebSocket connection (authenticated with its Cognito token). When a post or event is created, the write Lambda pushes it to connected clients.

Sign-in runs through Cognito (email, Google, Microsoft). SES sends the branded verification email. CloudTrail, GuardDuty, IAM, and CloudWatch cover audit, threat detection, permissions, and logs, and CloudWatch alarms email the owner on error spikes or unusual WAF blocking.

| CDK stack | Contents |
|---|---|
| `ConnectNest-Data` | DynamoDB tables and indexes |
| `ConnectNest-Auth` | Cognito user pool, Hosted UI, Google and Microsoft providers, MFA, custom-message email trigger |
| `ConnectNest-Api` | HTTP API, JWT authorizer, Lambda handlers, uploads bucket, image moderation, scheduled purge |
| `ConnectNest-Hosting` | CloudFront, private S3 SPA bucket, WAF (with blocked-request logging), ACM certificate, security response headers |
| `ConnectNest-Realtime` | WebSocket API, connections table, connect/disconnect/authorizer Lambdas |
| `ConnectNest-Email` | SES domain identity with DKIM, plus inbound mail: receipt rule for support@ and abuse@, private encrypted S3 bucket (raw messages expire after 30 days), forwarding Lambda |
| `ConnectNest-Dns` | Route 53 hosted zone and records (including the inbound MX record and SES SPF) |
| `ConnectNest-Security` | CloudTrail and GuardDuty |
| `ConnectNest-Monitoring` | CloudWatch alarms (CloudFront 5xx, sustained WAF blocks, WAF rate-limit trips, API 5xx, Lambda errors) with SNS email alerts |

New to the project? The [implementation guide](docs/implementation-guide.md)
covers the stack, how to use the app, how to run the tests, and how to deploy.

More detail: [docs/architecture.md](docs/architecture.md),
[docs/data-model.md](docs/data-model.md), and
[docs/aws-services.md](docs/aws-services.md).

## Repository layout

```
connectnest/
├── infra/       AWS CDK app (TypeScript): bin/app.ts composes the stacks in lib/
├── backend/     Lambda handlers (Node ESM, AWS SDK v3) and shared helpers
│   └── handlers/  profiles, events, posts, groups, activity, files, auth, realtime
├── frontend/    React SPA (Vite)
│   └── src/       auth/, api/, realtime/, pages/, components/, styles/
├── docs/        implementation guide, architecture, data model, AWS services
└── package.json root scripts (esbuild is used to bundle Lambdas)
```

## Getting started

### Prerequisites

- Node.js 20 or later
- An AWS account with the AWS CLI configured (`aws configure`)
- Docker is not required. Lambda bundling runs locally with esbuild.

### Install

```bash
npm install
(cd backend  && npm install)
(cd infra    && npm install)
(cd frontend && npm install)
```

### Configuration

Environment-specific values and secrets are passed to the CDK through
`infra/cdk.context.json`, which is gitignored and must never be committed. Copy
the template and fill in your own values:

```bash
cp infra/cdk.context.example.json infra/cdk.context.json
```

It covers the Google and Microsoft OAuth credentials, the site domain, and the
allowed callback, logout, upload, and CORS origins. The Google client secret is
stored in AWS Secrets Manager at deploy time and referenced dynamically.

For the frontend, copy `frontend/.env.example` to `frontend/.env` (and
`frontend/.env.production` for production builds) and set the Cognito pool ID,
client ID, Hosted UI domain, API URL, and WebSocket URL from your stack outputs.

### Verify without deploying

```bash
(cd backend  && npx tsc --noEmit)
(cd infra    && npx tsc --noEmit && npx cdk synth)
(cd frontend && npm run build)
```

### Deploy

Deploying creates real AWS resources that incur (small) charges until destroyed.

```bash
cd infra
npx cdk bootstrap          # one time per account and region
npx cdk deploy --all
```

The Email stack must be deployed first, and its DKIM records added to your DNS,
before `ConnectNest-Auth` can send mail through SES. After the first deploy, put
the stack outputs into the frontend env files, then build and publish the SPA:

```bash
(cd frontend && npm run build)
(cd infra && npx cdk deploy ConnectNest-Hosting)
```

Inbound mail to `support@` and `abuse@connectnestapp.com` is received by SES,
stored in S3 for 30 days and forwarded by a Lambda to the address you pass as
CDK context. Without the context, synth works and the forwarder and receipt rule
are skipped:
```bash
(cd infra && npx cdk deploy ConnectNest-Email ConnectNest-Dns -c inboundForwardTo=you@example.com)
```
Deploy `ConnectNest-Email` before `ConnectNest-Dns` so the rule set is active
when the MX record goes live. Forwarded copies come from `no-reply@connectnestapp.com`
with Reply-To set to the original sender.

Run the frontend locally with `cd frontend && npm run dev` (Vite, http://localhost:3000).

To receive alarm emails, pass an address when deploying the monitoring stack
(it is a deploy-time value, so it never lands in the repository):

```bash
(cd infra && npx cdk deploy ConnectNest-Monitoring -c alertEmail=you@example.com)
```

### Tear down

```bash
cd infra && npx cdk destroy --all
```

## API

The API has 38 routes. All require a Cognito JWT (`Authorization: Bearer <idToken>`). The user
identity always comes from the verified token, never from the request body.

| Method | Path | Purpose |
|---|---|---|
| GET, PUT | `/profiles/me` | Get or update the current profile |
| GET | `/profiles/{userId}` | Get a user's profile |
| POST | `/account/deactivate`, `/account/reactivate`, `/account/delete` | Account lifecycle |
| GET, POST | `/events` | List or create events |
| GET, PUT, DELETE | `/events/{eventId}` | Get, update, or delete an event (owner only for writes) |
| POST | `/events/{eventId}/rsvp` | RSVP or cancel |
| GET | `/events/{eventId}/rsvps` | Attendee list |
| GET | `/me/rsvps` | Events the current user RSVP'd to |
| GET | `/me/recommendations` | Suggested upcoming events, each with reasons |
| GET | `/profiles` | User directory (`?q=` name/major search) |
| GET | `/me/notifications` | The current user's in-app notifications |
| POST | `/me/notifications/read` | Mark notifications as read |
| POST | `/messages` | Send a direct message (`{ to, content }`) |
| GET | `/me/conversations` | The current user's DM threads |
| GET | `/me/conversations/{conversationId}/messages` | Messages in a thread |
| GET, POST | `/posts` | List posts (global feed; `?groupId=`, `?authorId=`, `?limit=`, `?nextToken=`) or create a post |
| DELETE | `/posts/{postId}` | Delete own post |
| POST | `/posts/{postId}/like` | Toggle like |
| GET, POST | `/posts/{postId}/comments` | List or add comments |
| PUT, DELETE | `/posts/{postId}/comments/{commentId}` | Edit or delete own comment |
| GET, POST | `/groups` | List or create groups |
| GET | `/groups/{groupId}` | Get one group |
| POST | `/groups/{groupId}/join` | Join a group |
| GET | `/groups/{groupId}/members` | List group members |
| GET | `/me/groups` | Groups the current user belongs to |
| GET | `/activity` | Campus activity digest |
| POST | `/uploads/presign` | Presigned image upload |
| GET | `/uploads/url` | Presigned image download URL |

## Testing

Unit tests (run locally and in CI, no AWS needed):

```bash
(cd backend && npm test)    # moderation, recommendation scoring, purge helpers (43 tests)
(cd frontend && npm test)   # API client, components, calendar utilities (24 tests; Vitest + jsdom)
```

End-to-end test against a deployed stack: `scripts/e2e-test.py` invokes
the deployed Lambda handlers with a synthetic authenticated event and checks the
main flows: events and RSVP, posts, likes, comments (edit + delete),
recommendations, notifications, groups, the activity digest, profiles, content
moderation, pagination, direct messaging, and upload URLs (38 checks). It needs the AWS CLI configured for the
target account and writes a few test records, so run it against a development or
demo stack.

```bash
python3 scripts/e2e-test.py
```

## Continuous integration and deployment

GitHub Actions runs on every push and pull request
([.github/workflows/ci.yml](.github/workflows/ci.yml)): it type-checks the
backend and infra, runs the backend and frontend unit tests, builds the SPA, and
synthesizes the CDK templates. CI never touches AWS.

Deployment is a separate, manually triggered workflow
([.github/workflows/deploy.yml](.github/workflows/deploy.yml)) run from the
Actions tab. It builds the SPA and runs `cdk deploy`, assuming an AWS role via
GitHub OIDC (set the `AWS_ROLE_ARN` repository secret). Deploys stay manual on
purpose, since they change live infrastructure.

## Security

ConnectNest uses defense in depth. No single control is treated as sufficient.

- CloudFront with AWS WAF managed rules and rate limiting at the edge.
- A Cognito JWT authorizer on every API route; the WebSocket `$connect` route
  verifies the Cognito token in a Lambda authorizer.
- Least-privilege IAM, one role per Lambda.
- Private S3 buckets (public access blocked, encrypted). Uploads use short-lived
  presigned URLs restricted to an image allowlist and a size cap.
- Group-scoped writes verify membership on the server.
- Text moderation on user content and Rekognition scanning of uploaded images.
- CloudTrail audit logging and GuardDuty threat detection.
- OAuth secrets live in AWS Secrets Manager and the gitignored CDK context, never
  in the repository or the frontend bundle.

## Project status

Implemented: authentication, profiles, events (month calendar) and RSVP, posts with likes and
comments (author edit and delete), event recommendations, in-app notifications,
groups with member-gated posting, image upload and display with moderation, the
activity view, direct messaging, real-time push, self-service MFA, CloudWatch alarms, a CI
pipeline with unit tests, and the production deployment.

Real-time updates and in-app notifications are live over an API Gateway
WebSocket API (new posts/events, plus RSVP, comment, like and group-join
notifications). Delivering those beyond the app — browser push or email — is
roadmap, not built.

Roadmap:

- **Canvas (LMS) integration** to auto-populate study groups from a student's
  real course schedule. Highest-value institutional feature; needs Canvas
  API/LTI credentials from the university.
- **Organizational Microsoft sign-in** for `@harrisburgu.edu` identities. Needs
  the app registered in the university's Microsoft Entra tenant.
- **Push / email delivery** of notifications (in-app notifications already work).
- **Group messaging** — direct 1:1 messaging is built; multi-person threads and
  typing indicators are the next step.
- **Event and group indexes** — the events and groups lists are paginated
  scans; date/status indexes (and DAX/ElastiCache at real traffic) are the next
  step. The posts feed is already an indexed, paginated Query. CloudFront caching
  of API responses is deliberately not used: a cache hit would skip the Cognito
  authorizer.
- **Prerendered landing page** so first paint and SEO don't depend on JS (the
  app itself stays a React SPA).
- **Richer recommendation ranking** (for example a learned model); today's scoring
  is transparent and rule-based.

Handing the project off? See the
[transition & operations plan](docs/transition-plan.md).

## Credits and license

Code is released under the [MIT License](LICENSE).

The Harrisburg skyline photo on the landing page is by Jeffrey Hayes, licensed
CC BY 2.0, via Wikimedia Commons. The other campus photos are used for this
academic project and remain the property of their respective owners; they are
not covered by the MIT license.
