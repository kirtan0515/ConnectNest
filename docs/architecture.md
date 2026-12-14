# ConnectNest — Architecture

ConnectNest is a serverless campus engagement platform for Harrisburg University
students. The frontend is a React single-page app; the entire backend and
infrastructure are defined as code with the AWS CDK and deployed to AWS account
us-east-1. The app is live at **https://connectnestapp.com**.

## Architecture diagram

![ConnectNest AWS architecture](images/architecture.png)

How a request flows (numbers match the diagram):

1. The browser resolves `connectnestapp.com` in Route 53 and reaches CloudFront over HTTPS (ACM certificate), filtered by AWS WAF.
2. CloudFront serves the React app from a private S3 bucket (Origin Access Control).
3. Calls to `/api/*` are forwarded to API Gateway (HTTP API).
4. A Cognito JWT authorizer validates the token, then the matching Lambda runs.
5. The Lambda reads and writes DynamoDB (one table per entity).
6. Images upload to a private S3 bucket through a presigned URL; a Lambda sends them to Rekognition and deletes unsafe ones.
7. Real-time: the browser keeps a WebSocket connection (authenticated with its Cognito token). When a post or event is created, the write Lambda pushes it to connected clients.

Sign-in runs through Cognito (email, Google, Microsoft; OAuth secrets in Secrets Manager). A Cognito custom-message trigger Lambda builds the branded verification email, which SES sends. A CloudFront Function rewrites `/api/*` paths before they reach API Gateway. An EventBridge rule runs a daily Lambda that permanently deletes accounts past their 30-day deletion window. CloudTrail, GuardDuty, IAM, and CloudWatch cover audit, threat detection, permissions, and logs. CloudWatch alarms on CloudFront 5xx, sustained WAF blocking, WAF rate-limit trips, API 5xx and Lambda errors notify the owner through SNS email (alarm state only, no recovery emails). The WAF logs blocked requests only to a private S3 bucket, with authorization and cookie headers redacted and a 30-day expiry. Users can turn on authenticator-app MFA from Settings. Inbound mail to support@ and abuse@connectnestapp.com is received by SES (spam and virus scanning on), stored in a private, encrypted, SSL-only S3 bucket whose raw messages expire after 30 days, and forwarded by a least-privilege Lambda to the owner's inbox from no-reply@connectnestapp.com with Reply-To set to the original sender. The Route 53 zone holds the MX record for it.

In-app notifications are live: RSVPs, comments, likes, group joins and direct messages create a notification for the recipient. Direct messaging (1:1) delivers each message to the two participants' open sockets via a targeted send over the WebSocket API (a `byUser` index on the connections table), not a global broadcast. The dashed "Planned / future" row in the diagram lists work that is not deployed yet: push and email delivery of notifications, a CloudWatch dashboard and access logging, KMS keys and VPC endpoints, organizational Microsoft sign-in, and richer recommendation ranking. Unit tests and a GitHub Actions CI pipeline are already in place.

## High-level diagram (text version)

```
                         Internet (HTTPS)
                              │
                     ┌────────▼─────────┐
                     │    CloudFront    │  ← AWS WAF (managed rules + rate limit)
                     │  connectnestapp  │     TLS via ACM; apex ALIAS in Route 53
                     │      .com        │
                     └───┬──────────┬───┘
            default      │          │   /api/*  (CloudFront Function strips /api)
                         ▼          ▼
                  ┌───────────┐  ┌──────────────────┐
                  │ S3 (SPA)  │  │  API Gateway     │
                  │ private,  │  │  HTTP API v2     │──▶ Cognito JWT authorizer
                  │ OAC only  │  └────────┬─────────┘
                  └───────────┘           │
                                   ┌──────▼──────┐
                                   │   Lambda    │  per-feature handlers
                                   │  handlers   │  (profiles, events, posts,
                                   └──────┬──────┘   groups, files, account)
                                          │
                        ┌─────────────────┼──────────────────┐
                        ▼                 ▼                  ▼
                 ┌────────────┐    ┌────────────┐    ┌──────────────┐
                 │  DynamoDB  │    │     S3     │    │  Rekognition │
                 │ per-entity │    │  uploads   │    │  (image      │
                 │   tables   │    │ (presigned)│    │  moderation) │
                 └────────────┘    └────────────┘    └──────────────┘

   Auth:  Amazon Cognito (email/password + Google + Microsoft via Hosted UI,
          optional TOTP MFA). Branded email via Amazon SES (connectnestapp.com).

   Real-time: API Gateway WebSocket API pushes post.created /
          event.created events to connected clients (no page refresh).

   Account-wide security: CloudTrail (audit) + GuardDuty (threat detection).
```

## CDK stacks (deployed)

| Stack | Contents |
|---|---|
| `ConnectNest-Data` | DynamoDB tables (one per entity) + GSIs, on-demand billing |
| `ConnectNest-Auth` | Cognito user pool, Hosted UI domain, Google + Microsoft IdPs, optional MFA, SES-backed branded email + custom-message Lambda trigger |
| `ConnectNest-Api` | HTTP API v2, Cognito JWT authorizer, Lambda handlers, least-privilege IAM, S3 uploads bucket, Rekognition image moderation, scheduled account purge |
| `ConnectNest-Hosting` | CloudFront + private S3 SPA (OAC), `/api/*` proxy behavior, CloudFront Function prefix strip, CLOUDFRONT-scoped WAF, ACM cert + apex/www aliases, security response headers (HSTS, nosniff, frame deny, referrer, permissions) |
| `ConnectNest-Security` | CloudTrail (multi-region audit trail → private S3) + GuardDuty detector |
| `ConnectNest-Monitoring` | CloudWatch alarms (CloudFront 5xx rate, WAF blocked requests > 1,000 / 15 min, WAF rate-limit tripped, HTTP API 5xx, Lambda errors) → SNS email topic |
| `ConnectNest-Email` | Amazon SES domain identity (connectnestapp.com) with Easy DKIM; inbound receipt rule set (support@, abuse@), S3 bucket for raw mail (30-day expiry), forwarding Lambda (needs `-c inboundForwardTo=...`) |
| `ConnectNest-Dns` | Route 53 public hosted zone for connectnestapp.com (apex ALIAS → CloudFront, DKIM/SPF/ACM records, inbound MX) |
| `ConnectNest-Realtime` | API Gateway WebSocket API ($connect JWT authorizer, $disconnect, $default), Connections DynamoDB table; createPost/createEvent broadcast new items |

## Services

| Layer | Service | Responsibility |
|---|---|---|
| DNS | Amazon Route 53 | Authoritative DNS for connectnestapp.com (apex ALIAS to CloudFront) |
| Edge / CDN | Amazon CloudFront + AWS WAF | Global HTTPS delivery; single public entry; managed-rule + rate-limit protection |
| TLS | AWS Certificate Manager | Certificate for connectnestapp.com / www |
| Hosting | Amazon S3 (private, OAC) | React SPA static assets, reachable only via CloudFront |
| Auth | Amazon Cognito | Sign-up/in, tokens, Google + Microsoft federation, optional TOTP MFA |
| Email | Amazon SES | Branded transactional email (verification / password reset) from the domain; inbound mail for support@ and abuse@ stored in S3 (30 days) and forwarded |
| API | API Gateway (HTTP API v2) | Public REST entry; validates the Cognito JWT before routing |
| Real-time | API Gateway (WebSocket API) | Push post/event updates to connected clients |
| Compute | AWS Lambda (Node 22, ARM64, ESM) | Stateless business logic per feature |
| Data | Amazon DynamoDB | Profiles, events, RSVPs, posts, comments, likes, groups, members, audit log, connections, notifications, conversations, messages |
| Storage | Amazon S3 | User image uploads via presigned POST (image allowlist + size cap) |
| Trust & Safety | Amazon Rekognition | Auto-moderates uploaded images (nudity/violence → deleted) |
| Secrets | AWS Secrets Manager | Google OAuth client secret (dynamic reference, not in template) |
| Observability / Audit | CloudTrail + GuardDuty + CloudWatch | Account-wide audit trail, threat detection, logs/metrics |
| Identity | IAM | Least-privilege role per Lambda |

## Security principles

- Authentication delegated to Cognito — no custom password/JWT handling.
- Every protected HTTP route sits behind a Cognito JWT authorizer; the WebSocket
  `$connect` validates the Cognito id token via a Lambda authorizer.
- Handlers derive the user id from the verified JWT claim
  (`event.requestContext.authorizer.jwt.claims.sub`), never from the request body.
  Owner-only mutations verify `ownerId === userId`; group-scoped writes verify
  GroupMembers membership.
- Each Lambda receives only the table/bucket permissions it needs via CDK
  `grant*` calls (least privilege).
- Private S3 buckets (BLOCK_ALL public access, SSE); uploads via short-lived
  presigned POST constrained to an image allowlist and size cap.
- Secrets live in Secrets Manager / gitignored CDK context — never in the repo
  or the frontend bundle.
- Defense-in-depth at the edge (WAF), identity (Cognito + MFA), content
  (text block-list + Rekognition), and detection (CloudTrail + GuardDuty).

## Content moderation

- **Text** (posts, comments, events, groups): a server-side block-list rejects
  profanity / slurs / offensive content with a 400 before storage;
  obfuscation-tolerant.
- **Images**: Amazon Rekognition scans each upload on an S3 ObjectCreated event
  and deletes any with explicit/violent content so it can never be served.

## Account lifecycle

Deactivate / soft-delete (30-day grace) / scheduled hard-purge across all tables
+ Cognito, with an AuditLog table recording actions. Logging in reactivates a
deactivated or pending-deletion account. The purge also deletes the user's S3
uploads (`avatars/`, `posts/`, `files/` under their id), deletes conversations
(and their messages) once no other participant remains, and replaces the
content of messages the user sent in remaining conversations with
"[message removed]", with the sender name set to "Deleted user".

## Frontend integration

- `amazon-cognito-identity-js` handles Cognito flows, isolated in
  `frontend/src/auth/auth.js`. OAuth (Google/Microsoft) uses the Cognito Hosted
  UI redirect flow (`frontend/src/auth/oauth.js`).
- `AuthContext` exposes the signed-in user and auth actions.
- `api/client.js` attaches the Cognito id token as a Bearer credential and points
  at the API base (same-origin `/api` in production via CloudFront).
- In production the SPA calls the API same-origin through CloudFront's `/api/*`
  behavior, so there is no CORS and no cross-origin exposure.
- Real-time: a WebSocket client connects with the Cognito id token
  and applies pushed post/event updates live; it degrades gracefully to
  fetch-on-load if the socket is unavailable.

## Notification and comment endpoints
- `GET /me/notifications` lists the current user's notifications (newest first)
  and `POST /me/notifications/read` marks them read.
- `PUT /posts/{postId}/comments/{commentId}` edits a comment; only its author
  can do this, alongside the existing author-only delete.
## Events calendar
The Events page shows a month calendar built on `GET /events` and
`GET /me/rsvps`. Clicking an event opens it so the user can RSVP; clicking a
date opens that day, where a new event can be created. The calendar is front-end only
and adds no routes.
## Group and activity endpoints

- `GET /groups/{groupId}` returns a single group (read-only Lambda with read
  access to the Groups table only). The group detail page pairs it with
  `GET /groups/{groupId}/members` and `GET /posts?groupId=` to render a group's
  own feed. Posting into a group is still gated server-side on GroupMembers
  membership.
- `GET /activity` is a read-only aggregator Lambda that reads Events and Groups
  (paginated scans) and queries the newest global posts via the `byGroup` index,
  in parallel. It returns upcoming events (soonest first), the newest posts, and
  the newest groups in one response, so the Activity page needs a single request.
