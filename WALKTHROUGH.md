# Complete Step-by-Step Walkthrough: Serverless Three-Tier Web Application

This walkthrough documents building, integrating, and troubleshooting a **Three-Tier Web Application** on AWS using **Amazon S3**, **Amazon CloudFront**, **AWS Lambda**, **Amazon API Gateway**, **Amazon DynamoDB**, and **AWS IAM**.

![Three-Tier Architecture](images/architecture-1.0.png)

---

## Architectural Concept: Static Website vs. Three-Tier Web App

- **Static Website:** Runs code exclusively on the client side (in the user's browser) without communicating with backend databases or compute services.
- **Three-Tier Web Application:** Divides the system into three decoupled layers:
  1. **Presentation Tier (S3 + CloudFront):** Delivers `index.html` (structure), `styles.css` (visual layout), and `script.js` (client-side interactivity) to users globally.
  2. **Logic Tier (API Gateway + Lambda):** Executes server-side application logic on demand without managing servers.
  3. **Data Tier (DynamoDB):** Persists and retrieves application records at scale.

---

## Step 1: Setting Up the Presentation Tier (S3 + CloudFront)

### 1.1 Create an Amazon S3 Bucket

Amazon S3 (Simple Storage Service) provides durable object storage for our frontend assets. Bucket names must be **globally unique** across all AWS accounts because they form part of AWS's global namespace.

1. Log in to the AWS Management Console as your IAM Admin user and select your closest region (**Frankfurt `eu-central-1`**).
2. Open the **S3 Console** and click **Create bucket**.
3. Enter a globally unique bucket name (`three-tier-project-four-bucket`), keep all default settings (including **Block all public access**), and click **Create bucket**.

![Created S3 Bucket](images/createdBucket.png)

---

### 1.2 Upload Frontend Website Files

1. Open `three-tier-project-four-bucket` in S3.
2. Click **Upload** → **Add files**, select `index.html`, `styles.css`, and `script.js` from the `website/` folder, and click **Upload**.

![Frontend UI Preview](images/mine.png)

![Website Files Uploaded to S3](images/ourWebsiteFilesUploaded.png)

---

### 1.3 Create a CloudFront Distribution

**Amazon CloudFront** is a Content Delivery Network (CDN) that accelerates content delivery by **caching** copies of files across global edge locations close to end users, reducing latency compared to fetching directly from a single regional S3 origin.

1. Open the **CloudFront Console** and click **Create a CloudFront distribution**.
2. In **Distribution options**, enter **`Three-Tier-Project-Four-Distro`** as the distribution name and select **Single website or app**, then click **Next**.

![CloudFront Distribution Options](images/creatingDistro.png)

3. Under **Specify origin**, select **Amazon S3**, click **Browse S3** to choose your S3 bucket, and set the origin path / root object to `index.html`.

![Specify S3 Origin](images/specifyingOrigin.png)

4. Under **Web Application Firewall (WAF)**, select **Do not enable security protections** (a WAF protects against malicious traffic patterns and IP threats, but is disabled here to avoid extra charges during testing).
5. Review the settings and click **Create distribution**.

![WAF Security Settings](images/enableSec.png)

![Created CloudFront Distribution](images/createdDistro.png)

---

### 1.4 Update the S3 Bucket Policy & Verify CloudFront Delivery

Because the S3 bucket keeps **Block all public access** enabled, CloudFront requires an explicit S3 bucket policy allowing the `https://amazonaws.com` service principal to read objects (`s3:GetObject`) on behalf of this specific distribution.

1. On the CloudFront distribution banner, click **Copy policy** and follow the link to your S3 bucket's **Permissions** tab.
2. Under **Bucket policy**, click **Edit**, paste the copied JSON policy, and click **Save changes**.

![S3 Bucket Policy for CloudFront](images/policy.png)

3. Return to the CloudFront console, copy the **Distribution domain name** (`dhj0r7ngkt1ia.cloudfront.net`), and open it in a browser to verify the frontend loads over HTTPS.

![Distribution Domain Name](images/distDomainName.png)

![Live CloudFront Website](images/site.png)

---

## Step 2: Setting Up the Logic Tier (AWS Lambda + API Gateway)

![Logic Tier Architecture](images/lambda.png)

### 2.1 Create & Deploy the AWS Lambda Function

**AWS Lambda** is a serverless compute service that executes code in response to events (such as HTTP requests) without server provisioning, idle charges, or manual scaling.

1. Open the **Lambda Console** and click **Create function** → **Author from scratch**.
2. Enter **`ProjectFourThreeTierProject`** as the **Function name**, select **Node.js 24.x** as the **Runtime**, and click **Create function**.

![Create Lambda Function](images/creatingLambdaFunction.png)

![Created Lambda Function](images/CreatedLambdaFunc.png)

3. Scroll down to **Code source** (`index.mjs`), paste the AWS SDK v3 DynamoDB `GetCommand` handler (replacing `YOUR_REGION` with `eu-central-1` to query the `UserData` table by `userId`), and click **Deploy**.

![Deploy Lambda Function](images/deployFunction.png)

---

### 2.2 Create a REST API in Amazon API Gateway

**Amazon API Gateway** acts as the managed "front door" between the user's browser and backend Lambda functions. API Gateway supports **REST** (standard HTTP methods), **HTTP**, and **WebSocket** (real-time bidirectional) APIs. Using a **Regional** endpoint optimizes latency for clients in the same region.

1. Open the **API Gateway Console**, locate **REST API**, and click **Build**.

![API Gateway Console](images/APIGW.png)

2. Select **New API**, enter **`UserRequestAPI`** as the **API name**, set **API endpoint type** to **Regional**, and click **Create API**.

![Create REST API](images/CreateRestAPI.png)

![Created REST API](images/CreatedAPI.png)

---

### 2.3 Create the `/users` Resource & `GET` Method (Lambda Proxy Integration)

- **Resources** represent URL paths/entities in your API (e.g., `/users`).
- **Methods** represent HTTP actions (`GET` to retrieve, `POST` to create, `PUT` to update, `DELETE` to delete).
- **Lambda Proxy Integration** forwards the entire raw HTTP request (including query string parameters like `?userId=1`) directly to Lambda as a structured `event` object and returns Lambda's formatted HTTP response directly to the client.

1. Under **Resources**, click **Create resource**, enter `users` as the **Resource name**, and click **Create resource**.

![Create Users Resource](images/createResourse.png)

![Created Users Resource](images/createdResourse.png)

2. Select `/users` and click **Create method**:
   - **Method type:** `GET`
   - **Integration type:** `Lambda function`
   - **Lambda proxy integration:** Toggle **On**
   - **Lambda function:** Select `eu-central-1` and `ProjectFourThreeTierProject`
   - Click **Create method**.

![Create GET Method](images/createMethod.png)

![GET Method Created](images/methodCreated.png)

---

### 2.4 Deploy the API to the `prod` Stage

A **Stage** (`prod`, `dev`, `test`) is a named snapshot of your API deployment lifecycle.

1. Click **Deploy API**, select **`*New stage*`**, enter `prod` as the **Stage name**, and click **Deploy**.

![Deploy API to Prod Stage](images/deploy.png)

![Prod Stage Invoke URL](images/deploedAPI.png)

2. Copy the `prod` **Invoke URL** and open it directly in a browser tab. You will see:
   ```json
   { "message": "Missing Authentication Token" }
   ```
   _Why this happens:_ No method is defined at the root `/` path (`GET` is defined on `/users`), and the `UserData` DynamoDB table has not been created yet.

![Missing Authentication Token Message](images/message.png)

---

## Step 3: Setting Up the Data Tier (DynamoDB + IAM)

### 3.1 Create the `UserData` DynamoDB Table & Seed Data

**Amazon DynamoDB** is a fully managed NoSQL key-value/document database. The **Partition Key** (`userId`) determines how DynamoDB hashes and distributes items across physical storage partitions for fast lookups.

1. Open the **DynamoDB Console** and click **Create table**.
2. Set **Table name** to `UserData`, set **Partition key** to `userId` (`String`), keep default settings, and click **Create table**.

![Create DynamoDB Table](images/createTables.png)

![Created DynamoDB Table](images/createdTable.png)

3. Once the table status becomes **Active**, select `UserData` → **Actions** → **Explore table items** → **Create item**.
4. Switch to **JSON view** and toggle **View DynamoDB JSON** **off** (standard JSON omits explicit type descriptors like `{"S": "1"}`), paste the record below, and click **Create item**:

```json
{
  "userId": "1",
  "name": "Wednesday Addams",
  "email": "wandina@addams.com"
}
```

![Explore Table Items](images/explore.png)

![Switch to JSON View](images/switchToJson.png)

![Seeded User Record in DynamoDB](images/WednesdayUser.png)

---

### 3.2 Grant Least-Privilege DynamoDB Read Access to Lambda

Following the **Principle of Least Privilege**, Lambda should only receive read permissions (`AmazonDynamoDBReadOnlyAccess`) rather than `AmazonDynamoDBFullAccess` so the function cannot alter or delete table data.

1. Open **`ProjectFourThreeTierProject`** in the Lambda console → **Configuration** → **Permissions**, and click the execution role name (`ProjectFourThreeTierProject-role-zogpuial`).

![Lambda Configuration Permissions](images/configTab.png)

![Lambda Execution Role](images/link.png)

2. In the IAM console, click **Add permissions** → **Attach policies**, search for **`AmazonDynamoDBReadOnlyAccess`**, check it, and click **Add permissions**.

![Attach DynamoDB Read-Only Policy](images/policyAdded.png)

---

---

## Step 4: Integrating All Three Tiers & Debugging Frontend Errors

### 4.1 Verify API Gateway + Lambda + DynamoDB Integration

Append `/users?userId=1` to your `prod` Invoke URL and open it in your browser. Confirm the JSON record for `Wednesday Addams` is returned from DynamoDB.

![API Gateway JSON Response](images/user.png)

---

### 4.2 Troubleshoot Frontend Placeholder URL via Browser DevTools (`F12`)

1. Open your CloudFront URL (`dhj0r7ngkt1ia.cloudfront.net`), enter `1`, and click **Get User Data**. Initially, nothing appears on screen.

![Frontend Before API URL Update](images/websiteImg.png)

2. Press **`F12`** to open **Browser Developer Tools** → **Console** and refresh the page. The console reveals:
   - `XHR GET https://cloudfront.net[YOUR-PROD-API-URL]/users?userId=1 [HTTP/2 403]`
   - `Failed to fetch user data: SyntaxError: JSON.parse: unexpected character at line 1 column 1 of the JSON data`
   - _Root Cause:_ `website/script.js` still contains the unreplaced `[YOUR-PROD-API-URL]` placeholder, causing the browser to request a relative path on CloudFront and receive an HTML/XML `403` response instead of JSON.

![Browser DevTools Placeholder URL Error](images/error.png)

3. Open `website/script.js`, replace `[YOUR-PROD-API-URL]` with your API Gateway `prod` Invoke URL, save the file, and re-upload `script.js` to your S3 bucket (`three-tier-project-four-bucket`).

![Updating API URL in script.js](images/jsFile.png)

![Re-Uploading Updated script.js](images/uploaded.png)

---

## Step 5: Resolving CORS & Final End-to-End Verification

### 5.1 Diagnose Cross-Origin Resource Sharing (CORS) Block

Refreshing the CloudFront page after updating `script.js` produces a browser **CORS** error. Because the frontend (`dhj0r7ngkt1ia.cloudfront.net`) and backend API (`https://amazonaws.com`) are hosted on different origins, the browser's Same-Origin Policy blocks the response unless the backend explicitly returns `Access-Control-Allow-Origin`.

![Browser DevTools CORS Error](images/error2.png)

---

### 5.2 Enable CORS in API Gateway & Lambda Proxy Response

1. In **API Gateway**, select the `/users` resource and click **Enable CORS**.

![Enable CORS Button](images/enableCORS.png)

2. Check **`GET`** (alongside `OPTIONS` for browser preflight checks), set **Access-Control-Allow-Origin** to your CloudFront URL (`https://cloudfront.net`), and click **Save**.

![CORS Configuration Settings](images/enableCORS2.png)

![CORS Enabled Confirmation](images/CORSEnabled.png)

3. Click **Deploy API**, select the **`prod`** stage, and click **Deploy** so the updated CORS configuration takes effect.
4. Because **Lambda Proxy Integration** requires the Lambda function itself to return HTTP headers, update `index.mjs` in the Lambda console to include `'Access-Control-Allow-Origin': 'https://cloudfront.net'` inside the `headers` object (restricting access strictly to your CloudFront domain rather than wildcard `*`), and click **Deploy**.

---

### 5.3 Final End-to-End Test

Refresh your CloudFront website (`dhj0r7ngkt1ia.cloudfront.net`), enter `1` in the **User ID** input box, and click **Get User Data**. The user record from DynamoDB renders cleanly on the page—confirming full end-to-end integration across all three tiers.

![End-to-End Working Three-Tier Web App](images/success.png)

![Complete Three-Tier Architecture](images/architecture-complete.png)
