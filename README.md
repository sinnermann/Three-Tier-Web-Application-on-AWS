# AWS Project: Serverless Three-Tier Web Application on AWS

This repository documents an end-to-end **Three-Tier Serverless Web Application** built on **Amazon Web Services (AWS)**. Dividing an application into independent **Presentation**, **Logic**, and **Data** tiers decouples the user interface from backend compute and database storage—allowing each layer to scale, update, and enforce security policies independently.

![Complete Three-Tier Architecture](images/architecture-complete.png)

---

## Architecture & Core Concepts

| Tier                     | AWS Services                            | Architecture Role & Key Concepts                                                                                                                                                                                                                                                                                                                                                                                            |
| :----------------------- | :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Presentation Tier** | **Amazon S3** + **Amazon CloudFront**   | Hosts frontend assets (`website/index.html`, `website/styles.css`, `website/script.js`) inside a private S3 bucket (`three-tier-project-four-bucket`). **CloudFront** acts as a global Content Delivery Network (CDN), caching copies of static assets at edge locations worldwide for low-latency HTTPS delivery (`dhj0r7ngkt1ia.cloudfront.net`) while restricting S3 access exclusively to CloudFront via bucket policy. |
| **2. Logic Tier**        | **Amazon API Gateway** + **AWS Lambda** | Unlike a static website (which only executes client-side browser code), a dynamic web app executes server-side logic. **API Gateway** exposes a regional REST API (`UserRequestAPI`, `/users` `GET` method, `prod` stage) acting as the managed front door to a serverless **Node.js 24.x Lambda** function (`ProjectFourThreeTierProject`) via **Lambda Proxy Integration**.                                               |
| **3. Data Tier**         | **Amazon DynamoDB** + **AWS IAM**       | Stores user records in a serverless NoSQL table (`UserData`) partitioned by `userId` (`String`) for single-digit millisecond key-value lookups. Lambda authenticates to DynamoDB using an IAM execution role scoped to **`AmazonDynamoDBReadOnlyAccess`** (least privilege).                                                                                                                                                |

---

## Repository Contents

- **[`WALKTHROUGH.md`](WALKTHROUGH.md)** — Complete, unabridged step-by-step build guide covering every AWS configuration, architectural concept, screenshot, and browser DevTools debugging step.
- **`website/`** — Frontend source files (`index.html`, `script.js`, `styles.css`).
- **`images/`** — Annotated screenshots from the AWS Management Console and browser Developer Tools.

---

## Challenges, Errors & Solutions

1. **API Gateway `{"message": "Missing Authentication Token"}` Error:**
   - _Error / Challenge:_ Opening the base `prod` stage Invoke URL (`.../prod`) directly in the browser returned `Missing Authentication Token` because no method exists on the root `/` path and the DynamoDB table had not yet been created.
   - _Solution:_ Provisioned the `UserData` DynamoDB table, seeded test record `userId = "1"`, and invoked the full resource path with query string (`/prod/users?userId=1`).
2. **Frontend `HTTP 403` & `JSON.parse` SyntaxError (`[YOUR-PROD-API-URL]`):**
   - _Error / Challenge:_ Clicking **Get User Data** on the CloudFront website produced no output. Inspecting **Browser DevTools (`F12` → Console)** showed `Failed to fetch user data: SyntaxError: JSON.parse: unexpected character at line 1 column 1` because `fetch()` was hitting `https://cloudfront.net[YOUR-PROD-API-URL]/users?userId=1` and receiving a CloudFront `403` XML/HTML error page instead of JSON.
   - _Solution:_ Replaced `[YOUR-PROD-API-URL]` in `website/script.js` with the live API Gateway `prod` Invoke URL and re-uploaded `script.js` to S3.
3. **Cross-Origin Resource Sharing (CORS) Browser Block:**
   - _Error / Challenge:_ Even after updating `script.js`, browser security blocked cross-origin `fetch()` requests from the CloudFront origin (`https://cloudfront.net`) to the API Gateway domain (`https://amazonaws.com`).
   - _Solution:_ Enabled CORS (`GET` + `OPTIONS` preflight) on `/users` in API Gateway scoped specifically to `https://cloudfront.net`, redeployed the `prod` stage, **and** added `'Access-Control-Allow-Origin'` directly to the Lambda function's return `headers` (required when using **Lambda Proxy Integration**).
4. **Least-Privilege IAM Scoping (`ReadOnly` vs. `FullAccess`):**
   - _Challenge:_ Granting `AmazonDynamoDBFullAccess` would allow a compromised Lambda function to modify or delete tables.
   - _Solution:_ Attached `AmazonDynamoDBReadOnlyAccess` to the Lambda execution role (`ProjectFourThreeTierProject-role-zogpuial`), restricting permissions strictly to read operations.
