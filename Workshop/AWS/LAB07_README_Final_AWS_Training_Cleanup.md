# Final Session: AWS Training Cleanup — Number Sorting Project

**Purpose:** Safely remove the temporary AWS resources created during the IAM, Lambda, SQS, SNS, S3 and CloudTrail training sessions.

**Important:** Complete this cleanup only after all individual labs and the final combined project are finished and the trainer approves cleanup. SNS, SQS and S3 are integrated with Lambda in their own labs; the final project combines the already-tested components. Do not delete shared resources between sessions if a later lab or the final project still needs them.

---

## 1. Before you start

1. Sign in to the AWS Management Console using the training administrator account.
2. Confirm the AWS account ID and the Region used for the exercises.
3. Confirm that the individual labs and final number-sorting project are complete.
4. Check with the trainer before deleting any shared resource.
5. Make sure you are not deleting resources used by another application, trainee or lab.
6. Record any outputs or screenshots required as training evidence before deleting resources.

**Do not delete the training administrator account or any pre-existing/shared resource.**

## 2. Resource inventory

The following names are used in the training READMEs. Delete only resources that were actually created for this training.

| Service | Resource | Name used in the training |
|---|---|---|
| IAM | Training user | `iam-trainee-user` |
| IAM | Customer-managed policy | `IAMReadOnlyUsersAndRolesPolicy` |
| IAM | Assume-role policy | `AllowAssumeIAMReadOnlyTrainingRolePolicy` |
| IAM | Training role | `IAMReadOnlyTrainingRole` |
| IAM | Lambda execution role | `SortNumbersLambdaExecutionRole` |
| IAM | Lambda logging policy | `AWSLambdaBasicExecutionRole` (AWS managed policy; detach, do not delete) |
| IAM | SQS permissions | `AWSLambdaSQSQueueExecutionRole` (AWS managed policy; detach, do not delete) |
| IAM | SNS inline policy | `AllowPublishToNumberSortingSNS` |
| IAM | S3 inline policy | `AllowSortNumbersWriteToS3` |
| Lambda | Function | `sortNumbers` |
| Lambda | Environment variables | `SNS_TOPIC_ARN`, `RESULTS_BUCKET` (if configured) |
| CloudWatch Logs | Lambda log group | `/aws/lambda/sortNumbers` |
| SQS | Queue | `number-sorting-requests` |
| SQS | Lambda event source mapping | Mapping connecting `number-sorting-requests` to `sortNumbers` |
| SNS | Topic | `number-sorting-completed` |
| SNS | Email subscription | The trainee's confirmed email endpoint |
| S3 | Bucket | `number-sorting-training-<unique-suffix>` |
| S3 | Objects | `sorting-result.json` and objects under `results/` |
| CloudTrail | Trail | Only if a separate trail was explicitly created |

**Managed policy reminder:** `AWSLambdaBasicExecutionRole` and `AWSLambdaSQSQueueExecutionRole` are AWS managed policies. Do not delete them. Detach them from the training role if that role is being retired. If an alternate earlier lab created `SortNumbersLambdaLogsPolicy`, delete it only if it exists and is not used elsewhere.

**CloudTrail Event history:** Merely opening and searching Event history does not create a trail that needs to be deleted. Do not delete Event history.

---

## 3. Recommended cleanup order

Follow this order so dependent resources are removed safely.

### Step 1 — Remove Lambda triggers and integrations

1. Open **Lambda → Functions → sortNumbers**.
2. Review the function's triggers.
3. Remove the SQS event source mapping that connects `number-sorting-requests` to the function.
4. Confirm that no other application or exercise depends on the trigger.
5. Open **Configuration → Environment variables**.
6. Remove `SNS_TOPIC_ARN` and `RESULTS_BUCKET` if they were added for these labs and are no longer needed.
7. Save the changes.

Do not remove a trigger or environment variable if it is shared or still needed.

### Step 2 — Delete the SQS queue

1. Open **Amazon SQS → Queues**.
2. Select `number-sorting-requests`.
3. Confirm that this is the training queue and that its Lambda event source mapping has been removed.
4. Select **Delete** and confirm.
5. Wait for deletion to complete.

Deleting the queue permanently removes its messages. Do not delete it if another exercise or application still uses it.

### Step 3 — Delete the SNS subscription and topic

1. Open **Amazon SNS → Topics**.
2. Open `number-sorting-completed`.
3. Review its subscriptions.
4. Delete the training email subscription if it is no longer needed.
5. Return to the topics list.
6. Select `number-sorting-completed`.
7. Choose **Delete** and confirm.

Only delete the topic after confirming that no other subscriber or application uses it.

### Step 4 — Empty and delete the S3 bucket

S3 buckets must be empty before they can be deleted.

1. Open **Amazon S3 → Buckets**.
2. Open the training bucket named `number-sorting-training-<unique-suffix>`.
3. Review its contents.
4. Select the training objects, including `sorting-result.json` and all objects under `results/`.
5. Delete the selected objects and confirm.
6. Check that the bucket is empty.
7. Return to the bucket list.
8. Select the training bucket and choose **Delete**.
9. Enter the bucket name if prompted, then confirm.

**Warning:** Deleting objects and buckets is permanent unless another recovery mechanism, such as versioning, is configured. Verify the bucket name carefully and never delete a shared or pre-existing bucket.

### Step 5 — Delete the Lambda function

1. Open **Lambda → Functions**.
2. Select `sortNumbers`.
3. Choose **Actions → Delete**.
4. Enter the confirmation text if prompted.
5. Confirm deletion.

Delete the function only after all triggers and integrations have been removed and all training exercises are complete.

### Step 6 — Delete the CloudWatch log group

1. Open **CloudWatch → Logs → Log groups**.
2. Search for `/aws/lambda/sortNumbers`.
3. Select the log group.
4. Choose **Delete** and confirm.

Deleting the log group permanently removes its stored log streams and events. Keep logs if they are required for training evidence or troubleshooting.

### Step 7 — Delete the IAM training role

1. Open **IAM → Roles**.
2. Search for `SortNumbersLambdaExecutionRole`.
3. Open the role and check its attached policies and trusted entities.
4. Confirm that no Lambda function or other application still uses it.
5. Detach its attached policies if required by the console.
6. Delete the role.

If you created `IAMReadOnlyTrainingRole`, remove it only after confirming that it is no longer needed.

### Step 8 — Delete customer-managed IAM policies

1. Open **IAM → Policies** and review the customer-managed training policies:
   - `IAMReadOnlyUsersAndRolesPolicy`
   - `AllowAssumeIAMReadOnlyTrainingRolePolicy`
2. Detach each policy from the training user or role, if still attached.
3. Delete each policy only after confirming that no other user, role or application uses it.

The following policies are inline policies on the Lambda execution role and are removed when that role is deleted:
- `AllowPublishToNumberSortingSNS`
- `AllowSortNumbersWriteToS3`

If your console or lab setup created them as customer-managed policies instead, detach and delete them only after checking their attached entities.

**Do not delete AWS managed policies**, including `AWSLambdaBasicExecutionRole` and `AWSLambdaSQSQueueExecutionRole`. These are maintained by AWS.

### Step 9 — Delete the IAM training user

1. Open **IAM → Users**.
2. Select `iam-trainee-user`.
3. Confirm that it is the temporary user created for this lab.
4. Review and remove its console password or access keys if required by the deletion workflow.
5. Delete the user and confirm.

Do not delete the training administrator identity or any user that belongs to another lab or application.

### Step 10 — Review CloudTrail

1. Open **CloudTrail → Trails**.
2. Check whether a separate trail was created specifically for this training.
3. If no trail was created, no cleanup is required. Event history itself is not a resource to delete.
4. If a temporary trail was created, confirm with the trainer that it is not shared or required for auditing.
5. Delete only the temporary training trail if approved.
6. Review any S3 bucket or CloudWatch Logs destination created exclusively for that trail. Delete those destinations only if they are no longer needed and are not shared.

Do not disable or delete an organization's or account's existing audit trail.

---

## 4. Final verification checklist

### IAM
- [ ] Deleted `iam-trainee-user`, if it was created for this lab.
- [ ] Deleted `IAMReadOnlyTrainingRole`, if it was created and is no longer needed.
- [ ] Deleted `SortNumbersLambdaExecutionRole`, if no longer needed.
- [ ] Deleted customer-managed training policies after detaching them.
- [ ] Removed lab-specific inline policies with the execution role.
- [ ] Did not delete AWS managed policies or the training administrator identity.

### Lambda and CloudWatch
- [ ] Removed the SQS event source mapping.
- [ ] Removed lab-specific environment variables if no longer needed.
- [ ] Deleted `sortNumbers`.
- [ ] Deleted `/aws/lambda/sortNumbers` if its logs are no longer required.

### Messaging
- [ ] Deleted `number-sorting-requests`, if no longer needed.
- [ ] Deleted the training SNS email subscription.
- [ ] Deleted `number-sorting-completed`, if no longer needed.

### Storage and auditing
- [ ] Deleted the training S3 objects.
- [ ] Deleted the training S3 bucket after emptying it.
- [ ] Reviewed CloudTrail trails.
- [ ] Deleted only a temporary training trail, if one was created and approved for deletion.

### Final account check
- [ ] Confirmed that no training resource remains unintentionally.
- [ ] Confirmed that no shared or pre-existing resource was deleted.
- [ ] Checked the AWS Billing and Cost Management console for unexpected usage or charges.

---

## 5. Important reminders

- **Do not clean up too early.** Keep resources required by later sessions or the final project.
- **Integrations are taught in their own labs.** SQS-to-Lambda is completed in the SQS lab, SNS publishing from Lambda is completed in the SNS lab, and S3 result storage from Lambda is completed in the S3 lab. The final project combines these tested pieces.
- **Delete only what this training created.** Resource names can be similar to resources used by other applications.
- **Check the Region.** Lambda, SQS, SNS, S3 and CloudWatch resources may be in the Region selected during the labs. IAM is global.
- **Check dependencies.** Remove event source mappings before deleting the queue they use.
- **S3 deletion is permanent.** Confirm the bucket and object names before deleting.
- **CloudTrail Event history is not a trail.** Viewing Event history does not create a separate resource to clean up.
- **AWS Free Tier is not unlimited.** Review current usage and billing even after cleanup; charges already incurred are not automatically reversed by deleting resources.

**Training completion:** Clean up the number-sorting project only after the trainer has verified that all individual labs and the final combined project are complete and all required learning evidence has been retained.
