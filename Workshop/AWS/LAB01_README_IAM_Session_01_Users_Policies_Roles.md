# L01: AWS IAM Fundamentals — Users, Policies and Roles

**Duration:** 40–50 minutes  
**Level:** Beginner  
**Prerequisites:** An AWS account and access to the AWS Management Console.

## Learning objectives

By the end of this session, you will be able to:

1. Create an IAM user.
2. Give an IAM user permissions.
3. Create a customer-managed IAM policy using JSON.
4. Create an IAM role.
5. Attach a policy to an IAM role.
6. Explain the difference between attaching permissions to a user and allowing a user to assume a role.
7. Explain how an IAM role is used by AWS Lambda.

## Scope and cost

This session focuses only on **IAM users, IAM policies and IAM roles**. It does not require EC2, S3 buckets, Lambda functions, IAM Identity Center, AWS Organizations, or directory services.

IAM is available at no additional charge. AWS usage and account terms can change, so check the current AWS pricing and Free Tier information. Do not create additional infrastructure for this exercise.

---

## 1. Understand the IAM components

| Component | Purpose |
|---|---|
| IAM user | An identity that can sign in to the AWS Management Console or make programmatic requests. |
| IAM policy | A JSON document that defines which actions are allowed or denied on which resources. |
| IAM role | An identity that a trusted user, AWS service, or other principal can assume to obtain temporary credentials. |

**Important concepts:**

- A policy defines permissions; it is not an identity.
- A policy can be attached to an IAM user or an IAM role.
- A role is not directly attached to an IAM user. A user can be given permission to assume a role, provided the role's trust policy also allows that user or account.
- An AWS service such as Lambda can use a role as its execution role.

## 2. Task 1 — Create an IAM user

Create a user named `iam-trainee-user`.

1. Sign in to the AWS Management Console using the training administrator account.
2. In the search bar, enter **IAM** and open the IAM service.
3. In the navigation pane, select **Users**.
4. Select **Create user**.
5. Enter `iam-trainee-user` as the user name.
6. Enable **Provide user access to the AWS Management Console** if the trainee needs console sign-in.
7. Choose the password option shown by the console. For a training account, use a unique temporary password and require a password change at the next sign-in when that option is available.
8. Select **Next**.
9. For now, choose the option to add permissions directly to the user, or proceed without attaching a policy if the console allows it.
10. Review the details and select **Create user**.
11. Securely record or share the sign-in details with the trainee. Never put passwords in this README or a shared repository.

**Expected result:** The IAM user `iam-trainee-user` appears under **IAM → Users**.

> If the console does not allow user creation or permission changes, the signed-in training administrator may not have sufficient IAM permissions. Ask the account administrator to grant the required access.

## 3. Task 2 — Create a customer-managed IAM policy

In this task, create a simple policy that allows the user to view IAM users and roles. This is a read-only learning example; it does not grant permission to create, update, or delete IAM resources.

1. In the IAM navigation pane, select **Policies**.
2. Select **Create policy**.
3. Select the **JSON** tab.
4. Remove the sample policy and paste the following JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadOnlyIAMUserAndRoleDetails",
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:ListUsers",
        "iam:GetRole",
        "iam:ListRoles"
      ],
      "Resource": "*"
    }
  ]
}
```

5. Select **Next**.
6. Enter the policy name `IAMReadOnlyUsersAndRolesPolicy`.
7. Optionally add a description: `Allows read-only viewing of IAM users and roles`.
8. Select **Create policy**.

### Understand the policy

| JSON element | Meaning |
|---|---|
| `Version` | IAM policy language version. |
| `Statement` | Contains the permission statement or statements. |
| `Sid` | Optional name for a statement. |
| `Effect` | `Allow` grants permission; `Deny` explicitly denies it. |
| `Action` | The API operations covered by the statement. |
| `Resource` | The resources to which the statement applies. |

**Expected result:** `IAMReadOnlyUsersAndRolesPolicy` appears under **IAM → Policies**.

## 4. Task 3 — Attach the policy to the IAM user

1. Open **IAM → Users**.
2. Select `iam-trainee-user`.
3. Open the **Permissions** tab.
4. Select **Add permissions**.
5. Choose **Attach policies directly**.
6. Search for `IAMReadOnlyUsersAndRolesPolicy`.
7. Select the checkbox beside the policy.
8. Select **Add permissions**.
9. Confirm that the policy appears in the user's permissions list.

**Expected result:** The user has the read-only permissions defined in the policy.

### Verify the user's permissions

Sign in as `iam-trainee-user` in a separate private/incognito browser window.

- Open IAM and try to view the Users and Roles pages.
- The user should be able to perform the permitted read-only operations.
- The user should not be able to create or delete IAM users or roles using this policy.

The user may need to sign out and sign back in after permission changes. Other account-level restrictions, such as explicit denies or permission boundaries, can also affect access.

## 5. Task 4 — Create an IAM role and attach the policy

Now create a role that a trusted IAM principal can assume.

1. Sign in again using the training administrator account.
2. Open **IAM → Roles**.
3. Select **Create role**.
4. Under **Trusted entity type**, select **AWS account**.
5. Select **This account**.
6. Select **Next**.
7. On the permissions page, search for `IAMReadOnlyUsersAndRolesPolicy`.
8. Select the checkbox beside the policy.
9. Select **Next**.
10. Enter the role name `IAMReadOnlyTrainingRole`.
11. Review the trusted entity and permissions.
12. Select **Create role**.
13. Open the role and review its **Permissions** and **Trust relationships** tabs.

**Expected result:** The role `IAMReadOnlyTrainingRole` exists and has `IAMReadOnlyUsersAndRolesPolicy` attached.

### Understand the two parts of a role

- **Permissions policy:** Defines what the role can do after it is assumed. In this exercise, it grants read-only IAM user and role information.
- **Trust policy:** Defines who or what is allowed to assume the role. In this exercise, the role trusts principals from this AWS account. The trust policy alone does not give a user permission to assume the role.

Example trust policy for trusting the AWS account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Replace `123456789012` with the actual 12-digit AWS account ID.

**Important:** The `root` at the end of this ARN represents the AWS account as a trusted principal. It does not mean that only the root user can assume the role.

## 6. Can we attach an IAM role directly to an IAM user?

**No. An IAM role is not directly attached to a user.**

Instead, the user is granted permission to call `sts:AssumeRole`, and the role's trust policy must trust that user or the user's AWS account.

The flow is:

1. The IAM user requests permission to assume the role.
2. IAM checks the user's identity-based permission for `sts:AssumeRole`.
3. AWS checks whether the role's trust policy trusts that user or account.
4. If both checks allow the request, AWS STS returns temporary security credentials for the role session.
5. The user performs actions using the permissions attached to the role, subject to applicable policy restrictions.

For this training exercise, you can add the following policy to `iam-trainee-user` to allow it to request this specific role.

1. Open **IAM → Policies → Create policy**.
2. Select the **JSON** tab.
3. Replace the sample content with the following JSON.
4. Replace `123456789012` with your AWS account ID.
5. Create the policy with the name `AllowAssumeIAMReadOnlyTrainingRolePolicy`.
6. Open **IAM → Users → iam-trainee-user → Permissions**.
7. Select **Add permissions → Attach policies directly**.
8. Attach `AllowAssumeIAMReadOnlyTrainingRolePolicy`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeTrainingRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789012:role/IAMReadOnlyTrainingRole"
    }
  ]
}
```

The role trust policy must also allow the user/account. The account-level trust policy shown in the previous section trusts the account; the user's `sts:AssumeRole` policy limits which role the user can request.

**Note:** This demonstrates the permission model. The user may use the AWS Console's **Switch role** feature or another supported STS method to assume the role.

## 7. Can we attach an IAM role to AWS Lambda?

**Yes. AWS Lambda uses an IAM role called an execution role.**

The Lambda execution role tells AWS which AWS resources and services the function can access when it runs.

For example:

- A Lambda function that writes logs needs CloudWatch Logs permissions.
- A Lambda function that reads from an S3 bucket needs the relevant S3 read permissions.
- A Lambda function that writes to DynamoDB needs the relevant DynamoDB write permissions.

The basic setup is:

1. Create an IAM role.
2. Set the trusted entity to **AWS service → Lambda**.
3. Ensure the role's trust policy allows the Lambda service principal `lambda.amazonaws.com` to call `sts:AssumeRole`.
4. Attach the required permissions policy to the role.
5. When creating or configuring the Lambda function, select this role as its **Execution role**.

Example Lambda trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Remember:** The Lambda function uses the role when it executes. You do not attach the role to a human IAM user to make it the Lambda execution role.

This section is a conceptual introduction only. The hands-on Lambda configuration can be covered in a later Lambda session.

## 8. Session 1 completion checklist

- [ ] I created the IAM user `iam-trainee-user`.
- [ ] I created the customer-managed policy `IAMReadOnlyUsersAndRolesPolicy`.
- [ ] I attached the policy to the IAM user.
- [ ] I tested the user's read-only permissions.
- [ ] I created the role `IAMReadOnlyTrainingRole`.
- [ ] I attached the customer-managed policy to the role.
- [ ] I understand the difference between a role permissions policy and a role trust policy.
- [ ] I understand that a role is assumed by a user; it is not directly attached to the user.
- [ ] I understand that Lambda uses an IAM role as its execution role.

## 9. Cleanup

After the trainer confirms the exercise is complete:

1. Sign in with the training administrator account.
2. Open **IAM → Users**.
3. Select `iam-trainee-user` and delete it if it is no longer needed.
4. Open **IAM → Roles**.
5. Select `IAMReadOnlyTrainingRole` and delete it if it is no longer needed.
6. Open **IAM → Policies**.
7. Detach and delete `IAMReadOnlyUsersAndRolesPolicy` and `AllowAssumeIAMReadOnlyTrainingRolePolicy` if they are no longer needed.
8. Do not delete the training administrator identity or shared resources.

**Do not delete:** Any IAM user, role, or policy used by another training exercise or application. Always confirm with the trainer before deleting shared resources.

---

## Key takeaways

- IAM users are identities.
- IAM policies define permissions.
- Policies can be attached to users and roles.
- IAM roles are assumed by trusted principals and provide temporary credentials.
- A user needs `sts:AssumeRole` permission, and the role must trust that user or account.
- AWS Lambda uses an IAM role as its execution role.
