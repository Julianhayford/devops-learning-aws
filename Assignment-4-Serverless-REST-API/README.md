# Assignment 4 – AWS Serverless REST API

## Objective

Design, deploy, secure and test a serverless REST API
using AWS services to store and retrieve student records
without managing traditional server infrastructure.

## AWS Services Used

- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- AWS Identity and Access Management (IAM)
- Amazon CloudWatch
- AWS Web Application Firewall (WAF)

## Additional Technologies Used

- Python
- Boto3
- PowerShell
- JSON
- REST API
- HTTPS
- curl

## Tasks Completed

### 1. DynamoDB Configuration

- Created a DynamoDB table named students.
- Configured the partition key as id with a String data type.
- Configured on-demand capacity mode.
- Learnt how DynamoDB stores and retrieves NoSQL data.
- Verified that student records were successfully inserted into the table.

### 2. AWS Lambda Function

- Created a Lambda function named students-lambda.
- Used Python as the runtime.
- Used the Boto3 library to interact with DynamoDB.
- Generated unique student IDs using UUID.
- Generated UTC timestamps for each student record.
- Stored student information as structured JSON data.
- Implemented error handling using try and except statements.
- Configured logging for successful and unsuccessful operations.
- Returned structured HTTP responses.

### 3. API Gateway REST API

- Created a REST API named students-api.
- Created a POST /submit endpoint.
- Configured Lambda proxy integration.
- Enabled Cross-Origin Resource Sharing (CORS).
- Deployed the API to the dev stage.
- Generated an HTTPS endpoint for external API requests.
- Tested API connectivity using PowerShell and curl.

### 4. IAM Permissions

- Configured a Lambda execution role.
- Granted DynamoDB PutItem permissions.
- Granted DynamoDB Scan permissions.
- Configured basic Lambda logging permissions.
- Restricted DynamoDB permissions to the students table.
- Learnt the importance of least-privilege IAM policies.
- Avoided unrestricted administrative permissions.

### 5. CloudWatch Logging and Monitoring

- Configured Lambda execution logging.
- Reviewed CloudWatch logs for successful requests.
- Used logging to identify application errors.
- Learnt how CloudWatch supports application monitoring
  and troubleshooting.

### 6. POST Endpoint

- Configured POST /submit to accept JSON payloads.
- Generated a unique ID for each submitted record.
- Generated a timestamp for each submission.
- Stored the submitted payload in DynamoDB.
- Returned HTTP 201 Created for successful submissions.
- Implemented error handling for invalid requests.

### 7. GET Endpoint

- Created a GET /students endpoint.
- Extended the existing Lambda function to support
  both GET and POST requests.
- Used the DynamoDB Scan operation to retrieve records.
- Implemented pagination using LastEvaluatedKey.
- Returned student records and the total record count.
- Returned HTTP 200 OK for successful requests.
- Updated CORS headers to support GET, POST and OPTIONS.
- Tested the endpoint through Lambda, API Gateway
  and PowerShell.

### 8. API Keys

- Created an API key named students-api-key.
- Enabled API key requirements on both API endpoints.
- Configured requests to use the x-api-key HTTP header.
- Verified that requests without an API key were rejected.
- Verified that requests with a valid API key were accepted.
- Learnt that API keys support usage tracking and
  consumption controls rather than user authentication.

### 9. Usage Plans and Throttling

- Created a usage plan named students-usage-plan.
- Associated the usage plan with the dev API stage.
- Associated the API key with the usage plan.
- Configured request throttling and monthly quotas.

| Setting | Value |
|---|---|
| Rate | 10 requests per second |
| Burst | 20 requests |
| Monthly quota | 1,000 requests |

- Learnt how API Gateway manages API consumption.
- Verified API key requirements through external testing.
- Recognised that usage plan limits are enforced on
  a best-effort basis.

### 10. AWS WAF Configuration

- Created a regional Web ACL named students-waf.
- Associated the Web ACL with the API Gateway dev stage.
- Created a custom rate-based rule.
- Configured source IP address aggregation.
- Configured the rule to inspect all incoming requests.
- Configured the Block action for excessive requests.

| Setting | Value |
|---|---|
| Web ACL | students-waf |
| Rule name | students-rate-limit |
| Rule type | Rate-based |
| Rate limit | 100 requests |
| Evaluation window | 5 minutes |
| Aggregation | Source IP address |
| Action | Block |

### 11. AWS WAF Testing

- Used PowerShell to send 150 HTTP GET requests.
- Verified that legitimate requests returned HTTP 200.
- Observed HTTP 403 responses from request 140 onwards.
- Reviewed the AWS WAF dashboard.
- Confirmed that excessive requests were blocked.
- Learnt that AWS WAF rate limiting is approximate
  rather than an exact request counter.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /submit | Store a student record |
| GET | /students | Retrieve student records |
| OPTIONS | /submit | CORS preflight |
| OPTIONS | /students | CORS preflight |

## HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Successful retrieval |
| 201 | Student record created |
| 400 | Invalid request |
| 403 | Forbidden request |
| 405 | Method not allowed |
| 429 | Too many requests |
| 500 | Internal server error |

## Lambda Function

The following is a sanitised version of the Python Lambda
function used to process GET and POST requests.

```python
import json
import uuid
import logging
from datetime import datetime, timezone

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger()
logger.setLevel(logging.INFO)

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table("students")

CORS_HEADERS = {
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Headers": "Content-Type,X-Api-Key",
    "Access-Control-Allow-Methods": "GET,POST,OPTIONS",
    "Content-Type": "application/json"
}


def lambda_handler(event, context):
    try:
        method = event.get("httpMethod", "POST")

        if method == "GET":
            response = table.scan()
            students = response.get("Items", [])

            while "LastEvaluatedKey" in response:
                response = table.scan(
                    ExclusiveStartKey=response["LastEvaluatedKey"]
                )
                students.extend(response.get("Items", []))

            logger.info(
                "Retrieved %s student records", len(students)
            )

            return {
                "statusCode": 200,
                "headers": CORS_HEADERS,
                "body": json.dumps({
                    "message": "Students retrieved successfully",
                    "count": len(students),
                    "students": students
                }, default=str)
            }

        if method == "OPTIONS":
            return {
                "statusCode": 200,
                "headers": CORS_HEADERS,
                "body": ""
            }

        if method != "POST":
            return {
                "statusCode": 405,
                "headers": CORS_HEADERS,
                "body": json.dumps({
                    "error": "Method not allowed"
                })
            }

        payload = event.get("body", event)

        if isinstance(payload, str):
            payload = json.loads(payload)

        if not isinstance(payload, dict):
            return {
                "statusCode": 400,
                "headers": CORS_HEADERS,
                "body": json.dumps({
                    "error": "Payload must be a JSON object"
                })
            }

        item = {
            "id": str(uuid.uuid4()),
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "payload": payload
        }

        table.put_item(Item=item)

        logger.info(
            "Student record created: %s", item["id"]
        )

        return {
            "statusCode": 201,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "message": "Student record stored successfully",
                "item": item
            })
        }

    except (json.JSONDecodeError, TypeError):
        logger.warning("Invalid JSON request")

        return {
            "statusCode": 400,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "error": "Invalid JSON payload"
            })
        }

    except ClientError:
        logger.exception("DynamoDB operation failed")

        return {
            "statusCode": 500,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "error": "DynamoDB operation failed"
            })
        }

    except Exception:
        logger.exception("Unexpected Lambda error")

        return {
            "statusCode": 500,
            "headers": CORS_HEADERS,
            "body": json.dumps({
                "error": "Internal server error"
            })
        }
```

## Example IAM Policy

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:PutItem",
                "dynamodb:Scan"
            ],
            "Resource": "arn:aws:dynamodb:eu-north-1:ACCOUNT_ID:table/students"
        }
    ]
}
```

Basic Lambda logging permissions are provided separately
through the Lambda execution role.

## Example JSON Payload

```json
{
    "name": "Test Student",
    "course": "Cloud DevOps",
    "status": "Active"
}
```

## Example DynamoDB Record

```json
{
    "id": "GENERATED-UUID",
    "timestamp": "2026-12-04T18:35:00Z",
    "payload": {
        "name": "Test Student",
        "course": "Cloud DevOps",
        "status": "Active"
    }
}
```

## API Testing Using PowerShell

### GET Request

```powershell
$headers = @{
    "x-api-key" = $env:STUDENTS_API_KEY
}

$uri = "https://API-ID.execute-api.eu-north-1.amazonaws.com/dev/students"

Invoke-RestMethod `
    -Uri $uri `
    -Method Get `
    -Headers $headers
```

### POST Request

```powershell
$headers = @{
    "x-api-key" = $env:STUDENTS_API_KEY
}

$body = @{
    name = "Test Student"
    course = "Cloud DevOps"
    status = "Active"
} | ConvertTo-Json

Invoke-RestMethod `
    -Method Post `
    -Uri "https://API-ID.execute-api.eu-north-1.amazonaws.com/dev/submit" `
    -ContentType "application/json" `
    -Headers $headers `
    -Body $body
```

### AWS WAF Rate-Limiting Test

The following test was performed against my own
development API.

```powershell
$uri = "https://API-ID.execute-api.eu-north-1.amazonaws.com/dev/students"

$headers = @{
    "x-api-key" = $env:STUDENTS_API_KEY
}

for ($i = 1; $i -le 150; $i++) {
    try {
        $response = Invoke-WebRequest `
            -Uri $uri `
            -Method Get `
            -Headers $headers `
            -UseBasicParsing `
            -ErrorAction Stop

        Write-Host "Request $i - $($response.StatusCode)" `
            -ForegroundColor Green
    }
    catch {
        if ($_.Exception.Response) {
            $status = [int]$_.Exception.Response.StatusCode

            Write-Host "Request $i - $status" `
                -ForegroundColor Red
        }
        else {
            Write-Host $_.Exception.Message `
                -ForegroundColor Red

            break
        }
    }

    Start-Sleep -Milliseconds 500
}
```

## Application Architecture

```text
                Client / PowerShell
                         |
                       HTTPS
                         |
                     AWS WAF
              IP-Based Rate Limiting
                         |
                Amazon API Gateway
                API Keys / Usage Plans
                         |
               ---------------------
               |                   |
          POST /submit        GET /students
               |                   |
               ---------------------
                         |
                    AWS Lambda
                    Python/Boto3
                         |
               ---------------------
               |                   |
         Amazon DynamoDB     Amazon CloudWatch
         Student Records      Execution Logs
```

## Testing and Validation

| Test | Result |
|---|---|
| POST without API key | 403 Forbidden |
| POST with valid API key | Successful |
| GET without API key | 403 Forbidden |
| GET with valid API key | 200 OK |
| DynamoDB record insertion | Successful |
| DynamoDB record retrieval | Successful |
| Student count increased from 7 to 8 | Verified |
| WAF normal request test | 200 OK |
| WAF excessive request test | 403 Forbidden |
| WAF dashboard verification | Successful |

## AWS WAF Monitoring Results

| Metric | Result |
|---|---|
| Total requests | 207 |
| Allowed requests | 196 |
| Blocked requests | 11 |
| Rate-limiting test | Successful |

The 11 blocked requests matched the HTTP 403 responses
observed during the PowerShell rate-limiting test.

## Troubleshooting

### Missing Authentication Token

- Encountered an HTTP 403 response after creating
  the GET endpoint.
- Identified that the updated API had not been
  deployed to the dev stage.
- Redeployed the API and verified successful connectivity.

### API Key Header Error

- Encountered HTTP 403 responses when submitting
  an incorrectly formatted API key header.
- Corrected the header to use x-api-key.
- Verified successful API access.

### PowerShell Header Configuration

- Encountered an error when passing the API key
  directly into the Headers parameter.
- Configured a PowerShell hashtable containing
  the correct HTTP header name and value.
- Successfully retrieved API responses.

### PowerShell Variable Error

- Encountered an error caused by an undefined URI variable.
- Updated the testing script to define all required variables.
- Improved error handling to display HTTP status codes
  and underlying exceptions.

### AWS WAF Duplicate Rule Priority

- Encountered a duplicate rule priority error.
- Refreshed the AWS WAF console.
- Verified that the original rate-based rule had
  already been created.
- Avoided creating unnecessary duplicate rules.

## Security Considerations

- Applied least-privilege IAM permissions.
- Used HTTPS for API communication.
- Configured API keys and usage plans.
- Implemented IP-based rate limiting using AWS WAF.
- Used synthetic student records for testing.
- Excluded credentials and API key values from documentation.
- Recognised that API keys are not a replacement for
  authentication and authorisation.
- Recognised that unrestricted CORS should be limited
  to trusted origins in production.

## Key Concepts Learnt

- Serverless cloud architecture.
- REST API development.
- API Gateway and Lambda integration.
- Python Lambda functions.
- Boto3 and AWS SDK operations.
- JSON request and response handling.
- DynamoDB NoSQL databases.
- DynamoDB PutItem and Scan operations.
- DynamoDB pagination.
- UUID generation.
- IAM roles and least-privilege permissions.
- CloudWatch logging and monitoring.
- CORS configuration.
- HTTP methods and status codes.
- API keys and usage plans.
- API throttling and quotas.
- AWS WAF Web ACLs.
- IP-based rate limiting.
- Automated API testing using PowerShell.
- Application security and troubleshooting.

## Future Improvements

- Configure a custom API domain using ACM.
- Implement authentication using Amazon Cognito.
- Provision the infrastructure using Terraform.
- Automate deployments using GitHub Actions.
- Implement automated integration tests.
- Configure CloudWatch alarms.
- Introduce client-side pagination for GET requests.
- Validate incoming JSON payloads against a schema.
- Test API Gateway throttling and quota enforcement.
- Implement additional AWS WAF security rules.

## Outcome

Successfully designed, deployed and tested a serverless
REST API using API Gateway, Lambda and DynamoDB.

Implemented IAM permissions, CloudWatch logging, API keys,
usage plans and AWS WAF rate limiting.

Verified successful student record creation and retrieval,
rejection of requests without API keys and blocking of
excessive requests using AWS WAF.

## Skills Developed

- AWS Cloud Engineering
- Serverless Computing
- Python Programming
- REST API Development
- NoSQL Databases
- IAM Administration
- Cloud Security
- API Security
- AWS WAF
- Infrastructure Monitoring
- PowerShell Scripting
- Application Testing
- Cloud Troubleshooting
