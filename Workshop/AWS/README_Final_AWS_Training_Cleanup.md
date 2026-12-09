# Final Session: AWS Training Cleanup — Number Sorting Project

**Purpose:** Safely remove the temporary AWS resources created during the IAM, Lambda, SQS, SNS, S3 and CloudTrail training sessions.

**Important:** Perform this cleanup only after the trainer confirms that all individual exercises and the final number-sorting integration project are complete. Do not delete resources between sessions if a later session still needs them.

---

## 1. Before you start

1. Sign in to the AWS Management Console using the training administrator account.
2. Confirm the AWS account ID and the Region used for the exercises.
3. Confirm that the number-sorting project is no longer required.
4. Check with the trainer before deleting any shared resource.
5. Make sure you are not deleting resources used by another application, trainee or lab.

**Do not delete the training administrator account or any pre-existing/shared resource.**

## 2. Resource inventory

The following names are used in the training READMEs. Delete only the resources that were actually created in your account.

| Service | Resource | Name used in the training |
|---|---|---|
| IAM | Training user | `iam-trainee-user` |
| IAM | Customer-managed policy | `IAMReadOnlyUsersAndRolesPolicy` |
| IAM | Assume-role policy | `AllowAssumeIAMReadOnlyTrainingRolePolicy` |
| IAM | Training role | `IAMReadOnlyTrainingRole` |
| IAM | Lambda execution role | `SortNumbersLambdaExecutionRole` |
| IAM | Lambda logging policy | `AWSLambdaBasicExecutionRole` (AWS managed policy; detach, do not delete) |
| Lambda | Function | `sortNumbers` |
| CloudWatch Logs | Lambda log group | `/aws/lambda/sortNumbers` |
| SQS | Queue | `number-sorting-requests` |
| SNS | Topic | `number-sorting-completed` |
| SNS | Email subscription | The trainee's confirmed email endpoint |
| S3 | Bucket | `number-sorting-training-<unique-suffix>` |
| S3 | Object | `sorting-result.json` or objects created under `results/` |
| CloudTrail | Trail | Only if a separate trail was explicitly created |

**Note about IAM policies:** `AWSLambdaBasicExecutionRole` is an AWS managed policy. Do not attempt to delete it. Detach it from the training role if that role is being retired. If an earlier or alternate Lambda lab created a customer-managed policy named `SortNumbersLambdaLogsPolicy`, delete it only if it exists and is not used elsewhere.

**CloudTrail Event history:** Merely opening and searching Event history does not create a trail that needs to be deleted. Do not delete CloudTrail Event history.

---

## 3. Recommended cleanup order

Follow this order so that dependent resources are removed safely.

### Step 1 — Remove Lambda integrations and triggers

If you configured an SQS event source mapping or other Lambda triggers during the integration project:

1. Open **Lambda → Functions → sortNumbers**.
2. Review the function's triggers.
3. Remove the SQS event source mapping or other training trigger that will no longer be used.
4. If the console shows a separate event source mapping, open the Lambda **Configuration → Triggers** area or the event source mappings page and delete the training mapping.
5. Confirm that no other application depends on this function.

Do not remove a trigger if it is shared or still needed.

### Step 2 — Delete the SQS queue

1. Open **Amazon SQS → Queues**.
2. Select `number-sorting-requests`.
3. Confirm that this is the training queue.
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
4. Select the training objects, including `sorting-result.json` and any objects under `results/`.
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

Delete the function only after all triggers and integrations have been removed and the final project is complete.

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

If you created another training role named `IAMReadOnlyTrainingRole`, remove it only after confirming that it is no longer needed.

### Step 8 — Delete customer-managed IAM policies

1. Open **IAM → Policies**.
2. Search for each training customer-managed policy:
   - `IAMReadOnlyUsersAndRolesPolicy`
   - `AllowAssumeIAMReadOnlyTrainingRolePolicy`
   - `SortNumbersLambdaLogsPolicy` — only if this policy was created in an alternate/earlier Lambda logging exercise.
3. Open each policy and review its attached entities.
4. Detach it from the training user or role, if still attached.
5. Delete the policy only after confirming that no other user, role or application uses it.

**Do not delete AWS managed policies**, including `AWSLambdaBasicExecutionRole`. These are maintained by AWS. Detach them from a training role if that role is being deleted.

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
- [ ] Deleted the customer-managed training policies after detaching them.
- [ ] Did not delete AWS managed policies or the training administrator identity.

### Lambda and CloudWatch
- [ ] Removed training event source mappings and triggers.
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

- **Do not clean up too early.** Keep resources that are required by later sessions or the final integration project.
- **Delete only what this training created.** Resource names can be similar to resources used by other applications.
- **Check the Region.** Lambda, SQS, SNS, S3 and CloudWatch resources may be in the Region selected during the labs. IAM is global.
- **Check dependencies.** Remove event source mappings and integrations before deleting the resources they use.
- **S3 deletion is permanent.** Confirm the bucket and object names before deleting.
- **CloudTrail Event history is not a trail.** Viewing Event history does not create a separate resource to clean up.
- **AWS Free Tier is not unlimited.** Review current usage and billing even after cleanup; charges already incurred are not automatically reversed by deleting resources.

**Training completion:** The number-sorting project is cleaned up only after the trainer has verified that all practical exercises are complete and all required learning evidence has been retained.
