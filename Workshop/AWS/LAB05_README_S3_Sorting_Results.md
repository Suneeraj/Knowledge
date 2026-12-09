# Session 4: Amazon S3 — Store Number-Sorting Results

**Duration:** 45–55 minutes | **Level:** Beginner

## Learning objectives
- Understand buckets, objects and object keys.
- Create a private S3 bucket.
- Upload and download a JSON file.
- Give the sorting Lambda permission to write results to S3.
- Update and test Lambda so it stores sorting results in the bucket.

## 1. What is Amazon S3?
Amazon Simple Storage Service (S3) is object storage. Data is stored as objects inside buckets.

Key terms:
- **Bucket:** A container for objects. Bucket names must be globally unique within the AWS partition.
- **Object:** The data stored in S3.
- **Key:** The object's name, including any prefix that looks like a folder path.
- **Region:** The AWS Region in which the bucket is created.

## 2. Create a private bucket
1. Open **Amazon S3** in the AWS Console.
2. Select **Create bucket**.
3. Enter a globally unique name, for example `number-sorting-training-<unique-suffix>`.
4. Select the training Region. Use the same Region as the Lambda function.
5. Keep **Block all public access** enabled.
6. Leave versioning and other optional features at their defaults for this beginner exercise unless instructed otherwise.
7. Select **Create bucket**.
8. Copy the bucket name exactly.

Do not make the bucket public for this exercise.

## 3. Create, upload and download a sample JSON result
Create a local text file named `sorting-result.json` with this content:

```json
{
  "original_numbers": [9, 1, 5, 3, 8, 2],
  "sorted_numbers": [1, 2, 3, 5, 8, 9]
}
```

Then:
1. Open your bucket.
2. Select **Upload**.
3. Add `sorting-result.json`.
4. Select **Upload**.
5. Confirm that the object appears in the bucket.
6. Select the object and use **Download**.
7. Open the downloaded file and verify its contents.

This first upload/download exercise demonstrates S3 objects and keys independently of Lambda.

## 4. Give the Lambda execution role permission to write to S3
The `sortNumbers` function uses `SortNumbersLambdaExecutionRole`.

1. Open **IAM → Roles**.
2. Open `SortNumbersLambdaExecutionRole`.
3. Choose **Add permissions → Create inline policy**.
4. Select the JSON policy editor.
5. Replace the sample policy with the following. Replace `<BUCKET_NAME>` with the exact bucket name created in Section 2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<BUCKET_NAME>/results/*"
    }
  ]
}
```

6. Review and save the policy as `AllowSortNumbersWriteToS3`.
7. Confirm that it is attached to `SortNumbersLambdaExecutionRole`.

This lab only writes objects under the `results/` prefix, so `s3:PutObject` is sufficient. Do not add `s3:*` or public access. If you later add code to read or list objects, add only the additional permissions that feature requires.

## 5. Configure the Lambda function
1. Open **Lambda → Functions → sortNumbers**.
2. Select **Configuration → Environment variables**.
3. Add:
   - Key: `RESULTS_BUCKET`
   - Value: the exact bucket name created in Section 2.
4. Save the environment variable.

## 6. Update Lambda to save sorting results in S3
Replace the function code with the following. This version retains direct invocation support and stores each result as a JSON object under `results/`.

```python
import json
import os
import boto3

s3 = boto3.client("s3")

def lambda_handler(event, context):
    numbers = event.get("numbers", [])

    if not isinstance(numbers, list):
        raise ValueError("'numbers' must be a list")

    if not all(
        isinstance(number, (int, float)) and not isinstance(number, bool)
        for number in numbers
    ):
        raise ValueError("All items in 'numbers' must be numbers")

    sorted_numbers = sorted(numbers)

    result = {
        "original_numbers": numbers,
        "sorted_numbers": sorted_numbers
    }

    bucket_name = os.environ["RESULTS_BUCKET"]
    object_key = f"results/{context.aws_request_id}.json"

    s3.put_object(
        Bucket=bucket_name,
        Key=object_key,
        Body=json.dumps(result),
        ContentType="application/json"
    )

    print("Saved sorting result to:", f"s3://{bucket_name}/{object_key}")

    return {
        **result,
        "s3_bucket": bucket_name,
        "s3_key": object_key
    }
```

Select **Deploy**.

## 7. Test the Lambda-to-S3 integration
1. In Lambda, select **Test**.
2. Use this event:

```json
{
  "numbers": [45, 12, 90, 3, 27]
}
```

3. Run the test.
4. Confirm the response contains the sorted numbers, `s3_bucket` and `s3_key`.
5. Open **Amazon S3 → Buckets → your training bucket → results/**.
6. Confirm that a new JSON object appears.
7. Download the object and verify that it contains the original and sorted numbers.

**Expected sorted numbers:** `[3, 12, 27, 45, 90]`

If Lambda reports `AccessDenied`, verify that the inline policy is attached to the correct execution role and that the resource ARN includes the correct bucket name and `results/*` prefix. If the environment variable is missing or incorrect, update `RESULTS_BUCKET`.

## 8. Understand the Lambda-to-S3 flow
1. You invoke `sortNumbers` with a list of numbers.
2. Lambda validates and sorts the numbers.
3. Lambda serializes the result as JSON.
4. Lambda uses `s3:PutObject` to save the result in `results/`.
5. The Lambda response returns the bucket name and object key.

This is a completed, standalone S3 integration lab. You do not need to wait for the final project to connect S3 to Lambda.

## 9. Completion checklist
- [ ] Created a uniquely named private bucket in the Lambda Region.
- [ ] Kept Block Public Access enabled.
- [ ] Uploaded and downloaded the sample JSON file.
- [ ] Added the scoped `s3:PutObject` permission to the Lambda execution role.
- [ ] Added the `RESULTS_BUCKET` environment variable.
- [ ] Updated and deployed the Lambda code.
- [ ] Invoked Lambda and verified a JSON result under `results/`.
- [ ] Downloaded and inspected the Lambda-created object.

## 10. Cost and cleanup
S3 storage, requests, Lambda invocations and data transfer can incur charges. Applicable free allowances vary and are not unlimited. Keep the file small, avoid unnecessary requests and check current pricing.

Keep the bucket, environment variable and IAM permission if they will be reused in the final project. Otherwise, after the trainer confirms this lab is complete:
1. Delete the objects created under `results/` and the sample `sorting-result.json`.
2. Delete the bucket only after it is empty and only if it is not needed later.
3. Remove `RESULTS_BUCKET` from Lambda if the integration is no longer needed.
4. Detach/delete `AllowSortNumbersWriteToS3` only if no later lab needs it.

Do not delete the Lambda function or its shared execution role during this lab; later labs reuse them.
