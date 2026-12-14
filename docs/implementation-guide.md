# ConnectNest: Implementation and Documentation Guide

This guide explains what ConnectNest is, what it is built with, how to use the
running application, and how to build, test, and deploy it from source. It was
written for the Harrisburg University capstone submission "Final Implementation
& Documentation".

- Live application: https://connectnestapp.com
- Source code: https://github.com/kirtan0515/ConnectNest
- Contact: support@connectnestapp.com

Contents:

1. [Overview](#1-overview)
2. [Languages and stack](#2-languages-and-stack)
3. [Repository layout](#3-repository-layout)
4. [Using the live application](#4-using-the-live-application)
5. [Prerequisites and libraries](#5-prerequisites-and-libraries)
6. [Running the frontend locally](#6-running-the-frontend-locally)
7. [Running the tests](#7-running-the-tests)
8. [Deploying your own copy](#8-deploying-your-own-copy)
9. [Known limitations](#9-known-limitations)

## 1. Overview

ConnectNest is a campus engagement web application. Students create a profile,
find and RSVP to events, join groups, post to a shared feed, send direct
messages, and receive in-app notifications. The front end is a React
single-page app. The back end is serverless on AWS (Lambda, API Gateway,
DynamoDB, Cognito, S3, CloudFront), and all infrastructure is defined as code
with the AWS CDK.

ConnectNest was designed and built by one student as a senior capstone project
(Project II) at Harrisburg University. It is not affiliated with, endorsed by,
or operated by Harrisburg University.

## 2. Languages and stack

Versions below come from the `package.json` files and the CDK code in this
repository.

| Area | Technology | Version or detail |
|---|---|---|
| Front end language | JavaScript (JSX) | ES modules, built with Vite |
| Front end framework | React, React DOM | 18.3 (`^18.3.1`) |
| Front end routing | react-router-dom | `^7.1.5` |
| Front end build and dev server | Vite, `@vitejs/plugin-react` | Vite 7.3.7, plugin 5.2.0 |
| Front end libraries | amazon-cognito-identity-js, framer-motion, gsap, lenis, lucide-react, moment, qrcode | see `frontend/package.json` |
| Front end tests | Vitest, jsdom, Testing Library | Vitest 5.1.0, jsdom 28.0.0 |
| Back end language | TypeScript, run as Node.js ES modules | TypeScript `^5.6.3` |
| Back end runtime | AWS Lambda on Node.js 22 (`NODEJS_22_X`) | AWS SDK for JavaScript v3 |
| Back end tests | Vitest | 5.1.0 |
| Infrastructure as code | AWS CDK v2 in TypeScript | `aws-cdk-lib ^2.170.0`, `aws-cdk ^2.170.0` |
| Lambda bundling | esbuild | 0.25.12 (root and `infra/`) |
| End-to-end test | Python 3 script that calls the AWS CLI | tested with Python 3.12 |
| Data | Amazon DynamoDB | one table per entity, on-demand billing |
| Authentication | Amazon Cognito | email and password, Google, Microsoft, optional TOTP MFA |
| API | Amazon API Gateway | HTTP API with JWT authorizer, plus a WebSocket API |
| Hosting | CloudFront, private S3 bucket, AWS WAF, Route 53, ACM | region `us-east-1` |
| Other services | SES, Rekognition, CloudWatch, CloudTrail, GuardDuty, SNS, Secrets Manager, EventBridge | see `docs/aws-services.md` |
| CI | GitHub Actions | Node.js 22 |

## 3. Repository layout

```
connectnest/
├── backend/        Lambda handlers (TypeScript, Node ESM) and shared helpers
│   └── handlers/   activity, auth, email, events, files, groups, messages,
│                   notifications, posts, profiles, realtime
├── frontend/       React single-page app (Vite)
│   └── src/        auth/, api/, realtime/, pages/, components/, styles/
├── infra/          AWS CDK app
│   ├── bin/app.ts  composes the stacks
│   ├── lib/        one file per stack (data, auth, api, realtime, hosting,
│   │               email, dns, security, monitoring)
│   └── cdk.context.example.json   template for deploy-time settings
├── scripts/
│   └── e2e-test.py End-to-end test against a deployed stack
├── docs/           architecture, data model, AWS services, transition plan
├── .github/workflows/   ci.yml (checks) and deploy.yml (manual deploy)
├── package.json    root package; provides esbuild for Lambda bundling
└── README.md
```

## 4. Using the live application

This is the quickest way to evaluate ConnectNest. Nothing needs to be
installed.

> **Note for graders:** demo account credentials, if needed, are provided
> separately by the owner. No passwords or credentials are included in this
> document or in the source code. You can also create your own account as
> described below.

### Signing up and signing in

1. Open https://connectnestapp.com in a current desktop or mobile browser.
2. Choose **Sign up**. Enter your full name, major, interests, an email
   address, and a password that meets the listed rules (8 or more characters,
   with an uppercase letter, a number, and a symbol), and tick the box confirming that you are 18 or older and agree to the Terms and
   Privacy Policy.
3. Cognito emails a six-digit verification code. Enter it to confirm the
   account, then sign in.
4. Alternatively, use the **Google** or **Microsoft** button on the login
   page. Microsoft sign-in works for personal
   Microsoft accounts only (see section 9).
5. Users who sign in with Google or Microsoft for the first time are asked
   for a major and interests on an onboarding page.

### Features

| Page | What to try |
|---|---|
| Dashboard (`/dashboard`) | Overview of upcoming events, your groups, and quick actions. Includes the "recommended for you" events, each with the reason it was suggested. |
| Events (`/events`) | A month calendar of events and an event list. Create an event, open an event, edit or delete your own events, and RSVP as going or interested. The event page shows the attendee list. |
| Groups (`/groups`) | Browse and create groups, and join one. A group page shows its members and its own feed. Only members can post to a group, and the server enforces this. |
| Posts and feed | Create posts (with an optional image), like, comment, and delete your own posts and comments. New posts appear for other signed-in users without a refresh. Text and images are checked by moderation before they are saved. |
| Activity (`/activity`) | A campus-wide digest of upcoming events, recent posts, and new groups. |
| Messages (`/chat`) | Search the user directory and send direct one-to-one messages. Only the two participants can read a thread. |
| Notifications | The bell icon in the signed-in header lists RSVPs, comments, likes, and group joins, and updates in real time. |
| Files (`/files`) | Upload and view images through short-lived presigned URLs. |
| Profile (`/profile`) | Edit your major, interests, bio, and avatar. |
| Settings (`/settings`) | Turn two-step verification (authenticator app, TOTP) on or off, deactivate the account, or delete it. A deleted account has a 30-day grace period before it is purged. The purge also deletes the user's uploads and conversations, and anonymizes messages they sent in conversations that remain. |

## 5. Prerequisites and libraries

To build, test, or deploy from source you need the following.

| Requirement | Version | Used for |
|---|---|---|
| Node.js | 22 recommended (CI and the Lambda runtime use 22; the README states 20 or later) | everything except the e2e script |
| npm | the version bundled with Node.js | installing packages |
| AWS CLI | v2 | deploying, and the e2e test |
| AWS CDK CLI | 2.170 or later (installed locally by `npm ci` in `infra/`, run with `npx cdk`) | deploying |
| Python | 3 (tested with 3.12) | `scripts/e2e-test.py` |
| AWS account | with credentials configured (`aws configure`) | deploying and the e2e test only |

Docker is not required. Lambda code is bundled locally with esbuild.

Install the libraries from the repository root. `npm ci` installs the exact
versions in each `package-lock.json`.

```bash
git clone https://github.com/kirtan0515/ConnectNest.git
cd ConnectNest

npm ci                       # repository root: esbuild, used to bundle Lambdas
(cd frontend && npm ci)      # React, Vite, Vitest, and the other front end libraries
(cd backend  && npm ci)      # AWS SDK v3 clients, TypeScript, Vitest
(cd infra    && npm ci)      # AWS CDK, ts-node, TypeScript
```

If you downloaded the source zip instead of cloning, the folder is named
`ConnectNest` and the same commands apply.

## 6. Running the frontend locally

The local front end can talk to a deployed back end. That is the live one if
you have its values, or your own copy after section 8.

1. Copy the template: `cp frontend/.env.example frontend/.env`
2. Fill in the values from the CDK stack outputs (`npx cdk deploy` prints them,
   or run `aws cloudformation describe-stacks`). The variable names are:

| Variable | Source |
|---|---|
| `REACT_APP_AWS_REGION` | AWS region of the stacks (`us-east-1`) |
| `REACT_APP_USER_POOL_ID` | `ConnectNest-Auth` output `UserPoolId` |
| `REACT_APP_USER_POOL_CLIENT_ID` | `ConnectNest-Auth` output `UserPoolClientId` |
| `REACT_APP_API_URL` | `ConnectNest-Api` output `ApiUrl` |
| `REACT_APP_WS_URL` | `ConnectNest-Realtime` output `WebSocketUrl` (optional; blank disables live updates) |
| `REACT_APP_HOSTED_UI_DOMAIN` | `ConnectNest-Auth` output `HostedUiDomain` (optional; blank hides the Google and Microsoft buttons) |
| `REACT_APP_OAUTH_REDIRECT_URI` | optional; defaults to `<origin>/auth/callback` |

Then start the dev server and open http://localhost:3000:

```bash
cd frontend
npm run dev
```

`npm run build` creates a production build in `frontend/build/`, and
`npm run preview` serves it locally. The values are inlined at build time and
are public identifiers only; no secrets belong in `frontend/.env`.

Note that sign-in against an environment only works if `http://localhost:3000`
is in that environment's allowed callback and CORS origins
(`appCallbackUrls` and `appCorsOrigins` in the CDK context, section 8). The
template includes it.

## 7. Running the tests

### Unit tests (no AWS account needed)

```bash
(cd backend  && npm test)    # moderation, recommendation scoring, handlers (43 tests)
(cd frontend && npm test)    # API client, components, calendar utilities (24 tests)
```

Type checks and builds that CI also runs:

```bash
(cd backend  && npx tsc --noEmit)
(cd infra    && npx tsc --noEmit && npx cdk synth --quiet)
(cd frontend && npm run build)
```

`cdk synth` needs `npm ci` to have been run in the root, `backend/`, and
`infra/` directories. It does not contact AWS.

### End-to-end test (needs a deployed stack)

```bash
python3 scripts/e2e-test.py
```

The script finds the deployed Lambda functions by name through the AWS CLI and
invokes them with a synthetic authenticated event. It checks events and RSVPs,
posts, likes, comments, recommendations, notifications, groups, the activity
digest, profiles, moderation, pagination, direct messages, and upload URLs. It
runs 38 checks, prints PASS or FAIL for each, and exits non-zero if any fail.

Requirements and cautions:

- The AWS CLI must be configured with credentials for the account and region
  that hold the stacks.
- The script writes real test records (an event, a post, a group, messages, and
  similar) under the user id `e2e-test`. Run it against a development or demo
  stack, and delete those records afterwards. The script prints the ids of the
  event, post, and group it created.

## 8. Deploying your own copy

Deploying creates real AWS resources that cost money until they are destroyed.
Use a dedicated AWS account or a clean region if possible. This section
describes the intended order; a deployment to a brand-new account was not
repeated while writing this guide.

### 1. Configure the CDK context

```bash
cp infra/cdk.context.example.json infra/cdk.context.json
```

`infra/cdk.context.json` is ignored by git and must never be committed. It
holds these keys (names only; use your own values):

| Key | Meaning |
|---|---|
| `googleClientId`, `googleClientSecret` | Google OAuth client for social sign-in |
| `msClientId`, `msClientSecret` | Microsoft app registration for social sign-in |
| `msIssuer` | Microsoft OIDC issuer URL |
| `hostedUiPrefix` | Prefix for the Cognito Hosted UI domain (must be unique in the region) |
| `siteDomains` | Comma-separated domain names served by CloudFront |
| `appCallbackUrls`, `appLogoutUrls` | Allowed OAuth redirect and logout URLs |
| `appUploadOrigins`, `appCorsOrigins` | Allowed origins for uploads and the API |

The Google and Microsoft keys are only needed for social sign-in. When they are
absent, the social providers are skipped and email and password still work.

The domain `connectnestapp.com` is written directly into
`infra/lib/email-stack.ts`, `infra/lib/dns-stack.ts`, and
`infra/lib/auth-stack.ts` (sender address and SES identity). To deploy under a
different domain you must change it in those files and own that domain's DNS.

### 2. Bootstrap

```bash
cd infra
npx cdk bootstrap          # once per account and region
```

### 3. Deploy in the required order

The stacks are `ConnectNest-Security`, `-Email`, `-Dns`, `-Data`, `-Auth`,
`-Realtime`, `-Api`, `-Hosting`, and `-Monitoring`. CDK works out most
dependencies from references. These parts of the order matter:

1. **Email, then DKIM DNS, then Auth.** Deploy `ConnectNest-Email` first. It
   outputs DKIM CNAME records. Add them at your DNS provider and wait until SES
   shows the domain as verified. Only then deploy `ConnectNest-Auth`, which
   sends mail through that identity. A new SES account also starts in sandbox
   mode; request production access to email unverified addresses.
2. **Data and Realtime before Api.** `ConnectNest-Api` takes the tables from
   `ConnectNest-Data` and the WebSocket API from `ConnectNest-Realtime`.
3. **Wait for new global secondary indexes.** DynamoDB builds indexes in the
   background and allows only one index to be added to a table per update. If
   a deploy adds indexes to an existing table and fails on that limit, wait for
   the index status to be `ACTIVE` and deploy again.
4. **Hosting after the frontend is built.** Fill `frontend/.env` (or
   `frontend/.env.production`) from the stack outputs, run
   `cd frontend && npm run build`, then deploy `ConnectNest-Hosting`. It
   uploads `frontend/build/` to the S3 bucket if the folder exists.
5. **Monitoring with an alert address.** The address is passed at deploy time
   so it is never stored in git.

```bash
cd infra
npx cdk deploy ConnectNest-Email
# add the DKIM records from the stack output to DNS, wait for SES verification
npx cdk deploy ConnectNest-Dns ConnectNest-Security
npx cdk deploy ConnectNest-Data ConnectNest-Realtime ConnectNest-Auth ConnectNest-Api
(cd ../frontend && npm run build)
npx cdk deploy ConnectNest-Hosting
npx cdk deploy ConnectNest-Monitoring -c alertEmail=you@example.com
```

`ConnectNest-Dns` creates a Route 53 hosted zone. After it deploys, set the
four name servers it outputs at your domain registrar. To receive mail sent to
`support@` and `abuse@`, deploy Email and Dns with
`-c inboundForwardTo=you@example.com`; without it those two pieces are skipped.

The repository also contains a manually triggered GitHub Actions workflow,
`.github/workflows/deploy.yml`, which does the same through an AWS role
(repository secret `AWS_ROLE_ARN`).

### 4. Tear down

```bash
cd infra
npx cdk destroy --all
```

Some resources may be retained by design or need manual cleanup. Check the
CloudFormation console and the S3 and DynamoDB consoles afterwards. The Route
53 hosted zone and any registered domain are billed separately until removed.

### Cost

Lambda, API Gateway, and on-demand DynamoDB cost little at demo traffic. The
steady charges come from the services that bill by the month regardless of use:
AWS WAF (web ACL and rules) is the main one. The Route 53 hosted zone,
GuardDuty, CloudTrail storage, and CloudWatch alarms add smaller amounts. Check the AWS
pricing pages and set a billing alarm before leaving a copy running. Running
`cdk destroy --all` when you are finished stops these charges.

## 9. Known limitations

- There is one user role. Every signed-in user has the same permissions;
  there are no separate administrator, faculty, or organizer roles.
- Sign-up is open. Anyone with an email address can register; the only gate is
  a checkbox confirming age (18 or older) and agreement to the Terms. There is
  no check that a user belongs to Harrisburg University.
- There is no in-app report button. Reports are made by email to
  support@connectnestapp.com or abuse@connectnestapp.com.
- Microsoft sign-in works for personal Microsoft accounts only. Organizational
  (university) accounts would need an app registration in the university's
  Microsoft Entra tenant.
- There is a single production environment. There is no separate staging
  stack, so the end-to-end test and any new deployment target the same account
  you point the AWS CLI at.
- Moderation is a server-side text block list plus Rekognition image scanning.
  It reduces unwanted content but does not catch everything.
- Notifications are in-app only. Browser push and email notifications are not
  built.
- The events and groups lists are paginated scans, which is adequate at
  capstone scale but would need indexes for heavy traffic.
- Planned but not built: Canvas integration and group (multi-person) messaging.

More detail is in [architecture.md](architecture.md),
[data-model.md](data-model.md), [aws-services.md](aws-services.md), and
[transition-plan.md](transition-plan.md).
