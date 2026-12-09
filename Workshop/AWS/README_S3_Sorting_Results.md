# Session 4: Amazon S3 — Store Number-Sorting Results

**Duration:** 40–50 minutes | **Level:** Beginner

## Learning objectives
- Understand buckets, objects and object keys.
- Create a private S3 bucket.
- Upload and download a JSON file.
- Understand how Lambda can write sorting results to S3.
- Identify the required IAM permissions.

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
4. Select the training Region.
5. Keep **Block all public access** enabled.
6. Leave versioning and other optional features at their defaults for this beginner exercise unless instructed otherwise.
7. Select **Create bucket**.

Do not make the bucket public for this exercise.

## 3. Create a sample JSON result
Create a local text file named `sorting-result.json` with this content:

```json
{
  "original_numbers": [9, 1, 5, 3, 8, 2],
  "sorted_numbers": [1, 2, 3, 5, 8, 9]
}
```

## 4. Upload and download the file
1. Open your bucket.
2. Select **Upload**.
3. Add `sorting-result.json`.
4. Select **Upload**.
5. Confirm that the object appears in the bucket.
6. Select the object and use **Download**.
7. Open the downloaded file and verify its contents.

## 5. How Lambda connects to S3
In the integrated application:
1. Lambda sorts the incoming numbers.
2. Lambda serializes the result as JSON.
3. Lambda writes the JSON object to the training bucket using an object key such as `results/result-001.json`.

The Lambda execution role needs the appropriate S3 permissions. Common examples are:
- `s3:PutObject` to write an object.
- `s3:GetObject` to read an object.
- `s3:ListBucket` to list objects in a bucket.

For a real application, scope permissions to the specific bucket and object prefix rather than using `"Resource": "*"` unnecessarily. The exact policy will be created during the integration exercise.

## 6. Completion checklist
- [ ] Created a uniquely named private bucket.
- [ ] Kept Block Public Access enabled.
- [ ] Created a JSON result file.
- [ ] Uploaded the file.
- [ ] Downloaded and inspected the file.
- [ ] Explained how Lambda can store results in S3.
- [ ] Identified the S3 permissions needed by Lambda.

## 7. Cost and cleanup
S3 storage, requests and data transfer can incur charges. Applicable free allowances vary; they are not unlimited. Keep the file small, avoid unnecessary requests and check current pricing.

After the trainer confirms the exercise is complete:
1. Open the bucket.
2. Delete the test object.
3. Delete the bucket if it is no longer needed.
4. If the bucket will be used in the integration project, keep it until that project is complete.
