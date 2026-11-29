# AWS Serverless Microservice: Performance & Cost Optimization

A hands-on workshop to build a DynamoDB-backed API, benchmark Lambda memory settings, and validate API performance with Postman.

## Results from my experiment

| Lambda memory | Mean duration | Estimated compute cost / million invocations |
|---|---:|---:|
| 128 MB | 2,084.05 ms | $4.38 |
| 256 MB | 178.54 ms | $0.75 |
| 512 MB | 65.49 ms | $0.56 |
| 1024 MB | 50.96 ms | $0.87 |

512 MB was the lowest estimated compute cost among the tested settings: about 87% less cost and 97% shorter duration than 128 MB. These are benchmark estimates, not total AWS bills.

| Postman metric | 128 MB | 512 MB |
|---|---:|---:|
| Requests/sec | 20.64 | 53.33 |
| Average response | 314 ms | 102 ms |
| P95 | 401 ms | 129 ms |
| Requests sent | 2,502 | 6,460 |
| Error rate | 0% | 0% |

![Postman comparison](images/postman-comparison.png)

## Architecture

```mermaid
flowchart LR
 P[Postman] -->|HTTPS POST| A[API Gateway REST API]
 A --> L[AWS Lambda]
 L -->|DynamoDB Scan| D[(DynamoDB)]
 I[IAM execution role] -.-> L
 T[Lambda Power Tuning / Step Functions] -->|Direct invocations| L
```

## Prerequisites

AWS sandbox account, permissions to create IAM roles, Lambda, DynamoDB, API Gateway and deploy the tuning application; Postman desktop; one AWS region for all resources. AWS charges may apply. Use synthetic data only. Do not expose an unauthenticated write API or publish credentials.

## Phase 1 — Build with CloudFormation (recommended)

1. Open AWS CloudFormation in your chosen region. Create stack with new resources, upload [template.yaml](cloudformation/template.yaml), and choose a stack name. Keep LambdaMemory at 128.
2. Acknowledge IAM resource creation and create the stack. Wait for CREATE_COMPLETE. Fixed resource names require a clean sandbox region/account without conflicting resources or log groups.
3. Copy InvokeUrl and LambdaArn from Outputs. Grant your test identity execute-api:Invoke on InvokeResourceArn. In Postman use AWS Signature authorization (service execute-api, stack region, temporary credentials including session token). Never commit credentials.
4. Seed the table using the create request in the manual instructions below. Use identical synthetic data for both benchmark runs. Confirm LIST returns HTTP 200 and Items.
5. Continue to Phase 2. Update the stack LambdaMemory parameter to 512 after benchmarking (or your measured optimum). Wait for UPDATE_COMPLETE. For baseline tests keep 128 MB. Do not enable automatic tuning updates.
6. Delete the application stack and separately deployed tuning stack when finished. Deleting the application stack deletes the table and its data.

The template preserves the original handler and resource names, but selects on-demand DynamoDB, x86_64, 30-second Lambda timeout, seven-day log retention, IAM API authorization and table-scoped permissions as workshop defaults. These are not verified original deployment settings. The template has been syntax-checked locally, not deployed to AWS. IAM signing may affect measured end-to-end latency.

### Alternative: manual deployment (original lab configuration)

1. In IAM, create `lambda-custom-policy` using [iam/dynamodb-policy.json](iam/dynamodb-policy.json). This reproduces the lab's DynamoDB and CloudWatch Logs permissions, including wildcard resources.
2. Create an IAM role named `lambda-apigateway-role`, select AWS service / Lambda as the trusted entity, and attach `lambda-custom-policy`.
3. Create `LambdaFunctionOverHttps` from scratch in Lambda with Python 3.13 and the existing role. Paste [src/lambda_function.py](src/lambda_function.py) and deploy. Set memory to 128 MB for the baseline experiment. Test with an event named `echotest`:

```json
{"operation":"echo","payload":{"somekey1":"somevalue1","somekey2":"somevalue2"}}
```

4. Create DynamoDB table `lambda-apigateway` with string partition key `id`. The original lab does not specify capacity mode or additional settings.
5. Create a REST API named `DynamoDBOperations` in API Gateway. Add resource `DynamoDBManager`, select its resource path, create a POST method, and choose Lambda integration with `LambdaFunctionOverHttps`. The handler expects the raw JSON event, so use non-proxy integration (implementation requirement inferred from the code). Allow API Gateway to invoke the function. Deploy to stage `Prod` and copy the actual POST invoke URL from the console rather than assuming path capitalization.
6. In Postman, select POST, paste the invoke URL, set Content-Type to application/json, and send the following raw JSON to seed the table:

```json
{"operation":"create","tableName":"lambda-apigateway","payload":{"Item":{"id":"1","name":"Bob"}}}
```

7. Confirm the item appears in DynamoDB using Explore table items. Send the LIST request used in the benchmark:

```json
{"operation":"list","tableName":"lambda-apigateway","payload":{}}
```

Expect a response containing `Items`. A Scan returns up to 1 MB per page, not necessarily the entire table. The original lab does not specify request authentication, Lambda timeout, or the benchmark dataset size. Record these settings for your own experiment.

**Security note:** The original lab policy uses `Resource: "*"` and the handler accepts a caller-supplied table name. Do not expose an unauthenticated endpoint with this policy. Before deploying the API, scope DynamoDB access to the lab table and configure AWS_IAM authorization (or another appropriate authorizer). A table-scoped alternative is provided in [iam/dynamodb-policy-table-scoped.json](iam/dynamodb-policy-table-scoped.json). For AWS_IAM, use an authorized test identity and Postman's AWS Signature authentication with temporary credentials, the deployment region, and service `execute-api`. These are safety recommendations, not claimed original settings.

## Phase 2 — Tune Lambda

1. Deploy the open-source [AWS Lambda Power Tuning application](https://github.com/alexcasalboni/aws-lambda-power-tuning) using its documented deployment process (Serverless Application Repository or SAM).
2. Open its Step Functions state machine and start an execution. Use [power-tuning/input.json](power-tuning/input.json), replacing the function ARN. This is my original execution configuration with the AWS account ID replaced by `YOUR_ACCOUNT_ID`. It uses 10 invocations per memory setting (128, 256, 512, and 1024 MB), parallel invocation enabled, and the `cost` optimization strategy. The workload is the LIST operation against `lambda-apigateway` in `us-east-1`. Replace the account ID and adjust the region if needed.
3. When complete, inspect the execution output and open its visualization URL. Compare mean duration and estimated compute cost at each memory setting. Do not automatically apply the recommendation; update the Lambda memory manually after review.
4. My [original visualization](https://lambda-power-tuning.show/#gAAAAQACAAQ=;v0ACRYWLMkOW/IJCVdVLQg==;B+uSNk3PSTVSExc1VoFqNQ==) and [benchmark CSV](power-tuning/results.csv) show the observed trade-off.

## Phase 3 — Load test in Postman

1. Import [the sample collection](postman/collection.json). Set `invoke_url` locally and configure authorization as appropriate for your secured API. Confirm the request returns HTTP 200 before running the test.
2. Set Lambda memory to 128 MB and wait for configuration update completion. Open the collection Runner, select Performance, and configure 10 virtual users, two minutes, ramp-up profile with 30-second ramp-up.
3. Save the results: throughput, total requests, average latency, P90/P95/P99, error and failure rates.
4. Change memory to 512 MB, wait for the update, and repeat with identical settings and unchanged DynamoDB data. Do not run both tests simultaneously.
5. Compare the runs in Postman. Repeat several times to account for cold starts, cache effects, network variation and other noise. The included screenshot documents one comparison, not a production capacity certification.

## Why higher memory can cost less

Lambda compute charges depend on allocated memory and billed duration. CPU allocation increases with memory; if duration falls by more than the proportional memory increase, compute cost decreases. Request charges, API Gateway, DynamoDB, logs and tuning infrastructure are separate. Select the memory setting based on workload measurements and latency objectives, not memory alone.

## Cleanup

Delete the tuning application stack, API Gateway API, Lambda function, DynamoDB table (only synthetic lab data), test-specific IAM role/policy and log groups. Remove test credentials if created. Check billing for residual resources.

## Credits and scope

- Architecture setup and original Lambda implementation source: [Rajdeep Saha — serverless-lab](https://github.com/saha-rajdeep/serverless-lab).
- Tuning tool: [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning).

The included Python implementation is the original Lambda code supplied for this experiment, preserved unchanged. The IAM policy and named architecture resources follow the linked source lab; they are not exports of my AWS account. The Postman collection is a reconstructed example. The tuning input is my original configuration with the account ID redacted. The original handler accepts a table name from the request; the source lab policy permits access to all DynamoDB tables for the listed actions. For safer use, substitute [iam/dynamodb-policy-restricted.json](iam/dynamodb-policy-restricted.json), replace REGION and ACCOUNT_ID, and restrict access to the lab table. Use string-valued synthetic items for this example; DynamoDB numeric values may require Decimal serialization handling. Do not expose this handler publicly without authentication and input validation. Exact original table contents and deployed account settings were not available. This is an educational workshop, not a production deployment.
