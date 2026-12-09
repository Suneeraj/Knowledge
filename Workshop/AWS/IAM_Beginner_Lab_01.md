## 5. Create IAM policies for all four groups

In this section, we will create four customer-managed IAM policies using JSON.

We will create the policies first. We will not attach them to the IAM groups.

| Group | Policy name | Permissions |
|---|---|---|
| Develop | `DevelopS3ReadPolicy` | Read-only S3 access |
| Test | `TestS3ReadPolicy` | Read-only S3 access |
| DevOps | `DevOpsEC2ReadPolicy` | Read-only EC2 access |
| Admin | `AdminFullAccessPolicy` | Full administrative access |

### 5.1 Create the Develop policy

**Objective:** Allow Develop users to view S3 buckets and read objects.

1. Open **IAM → Policies**.
2. Select **Create policy**.
3. Select the **JSON** tab.
4. Remove the existing sample JSON.
5. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadAccess",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": "*"
    }
  ]
}
```

6. Select **Next**.
7. Enter the policy name: `DevelopS3ReadPolicy`.
8. Select **Create policy**.

### 5.2 Create the Test policy

**Objective:** Allow Test users to view S3 buckets and read objects.

1. Open **IAM → Policies**.
2. Select **Create policy**.
3. Select the **JSON** tab.
4. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadAccess",
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": "*"
    }
  ]
}
```

5. Select **Next**.
6. Enter the policy name: `TestS3ReadPolicy`.
7. Select **Create policy**.

### 5.3 Create the DevOps policy

**Objective:** Allow DevOps users to view EC2 instance and related information.

1. Open **IAM → Policies**.
2. Select **Create policy**.
3. Select the **JSON** tab.
4. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEC2ReadAccess",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    }
  ]
}
```

5. Select **Next**.
6. Enter the policy name: `DevOpsEC2ReadPolicy`.
7. Select **Create policy**.

### 5.4 Create the Admin policy

**Objective:** Give the Admin role full administrative permissions in the training account.

1. Open **IAM → Policies**.
2. Select **Create policy**.
3. Select the **JSON** tab.
4. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowFullAdministrativeAccess",
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*"
    }
  ]
}
```

5. Select **Next**.
6. Enter the policy name: `AdminFullAccessPolicy`.
7. Select **Create policy**.

**Security note:** This policy grants broad administrative access. Use it only in a dedicated training account.

### 5.5 Verify the policies

Open **IAM → Policies**.

Search for and confirm that all four policies have been created:

- `DevelopS3ReadPolicy`
- `TestS3ReadPolicy`
- `DevOpsEC2ReadPolicy`
- `AdminFullAccessPolicy`

Do not attach these policies to groups.

**Expected result:** Four customer-managed policies are available in IAM.

---

## 6. Create four IAM roles

Now create one IAM role for each group.

| Group | Role name |
|---|---|
| Develop | `DevelopRole` |
| Test | `TestRole` |
| DevOps | `DevOpsRole` |
| Admin | `AdminRole` |

### 6.1 Create the Develop role

1. Open **IAM → Roles**.
2. Select **Create role**.
3. Under **Trusted entity type**, select **AWS account**.
4. Select **This account**.
5. Select **Next**.
6. On the permissions page, do not select any policy yet.
7. Select **Next**.
8. Enter the role name: `DevelopRole`.
9. Review the trusted entity.
10. Select **Create role**.

### 6.2 Create the remaining roles

Repeat the same steps to create:

- `TestRole`
- `DevOpsRole`
- `AdminRole`

Use **AWS account → This account** as the trusted entity for all four roles.

**Important:** We will attach the permission policies in the next section.

**Expected result:** Four IAM roles are created, each trusting your AWS account.

---

## 7. Attach the created policies to the respective roles

Now attach the customer-managed policies created in Section 5 to their matching roles.

| Role | Policy to attach |
|---|---|
| `DevelopRole` | `DevelopS3ReadPolicy` |
| `TestRole` | `TestS3ReadPolicy` |
| `DevOpsRole` | `DevOpsEC2ReadPolicy` |
| `AdminRole` | `AdminFullAccessPolicy` |

### 7.1 Attach the policy to DevelopRole

1. Open **IAM → Roles**.
2. Select `DevelopRole`.
3. Open the **Permissions** tab.
4. Select **Add permissions**.
5. Choose **Attach policies**.
6. Search for `DevelopS3ReadPolicy`.
7. Select the checkbox beside the policy.
8. Select **Add permissions**.
9. Verify that the policy appears under the role's permissions.

### 7.2 Attach policies to the remaining roles

Repeat the same steps:

- `TestRole` → `TestS3ReadPolicy`
- `DevOpsRole` → `DevOpsEC2ReadPolicy`
- `AdminRole` → `AdminFullAccessPolicy`

**Expected result:** Each IAM role has its matching permission policy.

---

## 8. Allow IAM groups to assume their matching roles

An IAM group cannot directly contain or attach an IAM role.

Instead, we give each group permission to assume its matching role using the AWS STS action `sts:AssumeRole`.

For example:

- Develop users can assume `DevelopRole`.
- Test users can assume `TestRole`.
- DevOps users can assume `DevOpsRole`.
- Admin users can assume `AdminRole`.

### 8.1 Find your AWS account ID

1. Open the AWS Management Console.
2. Select the account menu in the upper-right corner.
3. Copy the **12-digit Account ID**.
4. Keep it available for the following policies.

### 8.2 Allow Develop to assume DevelopRole

1. Open **IAM → User groups**.
2. Select the **Develop** group.
3. Open the **Permissions** tab.
4. Select **Add permissions**.
5. Choose **Create inline policy**, if available.
6. Select the **JSON** tab.
7. Paste the following policy.
8. Replace `ACCOUNT_ID` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/DevelopRole"
    }
  ]
}
```

9. Select **Next** or **Review policy**.
10. Enter the policy name: `AssumeDevelopRole`.
11. Save the policy.

### 8.3 Allow Test to assume TestRole

Repeat the same process for the **Test** group using this JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/TestRole"
    }
  ]
}
```

Use the policy name: `AssumeTestRole`.

### 8.4 Allow DevOps to assume DevOpsRole

Repeat the same process for the **DevOps** group using this JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/DevOpsRole"
    }
  ]
}
```

Use the policy name: `AssumeDevOpsRole`.

### 8.5 Allow Admin to assume AdminRole

Repeat the same process for the **Admin** group using this JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/AdminRole"
    }
  ]
}
```

Use the policy name: `AssumeAdminRole`.

**Expected result:** Each IAM group has permission to assume only its matching role.

**Important:** The role trust policy must also trust the AWS account. We configured this when creating the roles in Section 6.

---

## 9. Test IAM user access and role assumption

Now test whether users can assume their respective roles.

Use a separate private/incognito browser window for each user.

### 9.1 Test Develop

1. Open a private/incognito browser window.
2. Open your AWS IAM user sign-in URL.
3. Sign in as `dev1`.
4. Complete the password change if requested.
5. Open the AWS Console.
6. Select the account menu in the upper-right corner.
7. Select **Switch role**.
8. Enter your AWS account ID.
9. Enter the role name: `DevelopRole`.
10. Select **Switch role**.
11. Verify that the DevelopRole session is active.

### 9.2 Test the remaining groups

Repeat the same steps:

| IAM user | Role to assume |
|---|---|
| `test1` | `TestRole` |
| `devops1` | `DevOpsRole` |
| `admin1` | `AdminRole` |

**Expected result:**

- Develop users can assume DevelopRole.
- Test users can assume TestRole.
- DevOps users can assume DevOpsRole.
- Admin users can assume AdminRole.
- Users cannot assume another team's role unless explicitly granted permission.

---

## 10. Hands-on: Configure SSO using IAM Identity Center

**Objective:** Give one Develop user and one DevOps user an SSO login to access the AWS account.

IAM Identity Center is available at no additional charge. For this exercise, use its built-in identity source. Do not connect external identity providers or paid directory services.

**Important:** IAM Identity Center users are separate from the IAM users created in Section 4. We will create two SSO users for this exercise.

### 10.1 Enable IAM Identity Center

1. Search for **IAM Identity Center** in the AWS Console.
2. Open IAM Identity Center.
3. If it is not enabled, select **Enable**.
4. Open **Settings**.
5. Find the **Identity source** setting.
6. Use the built-in **Identity Center directory**.
7. Do not connect AWS Managed Microsoft AD, Simple AD, or an external identity provider.

### 10.2 Create two SSO users

1. In IAM Identity Center, select **Users**.
2. Select **Add user**.
3. Create the first user:
   - Username: `dev-sso-user`
   - Enter a valid training email address.
   - Complete the required fields.
4. Create the second user:
   - Username: `devops-sso-user`
   - Enter another valid training email address.
   - Complete the required fields.
5. Submit the user creation forms.

Use email addresses that the participants can access to complete the sign-in setup.

### 10.3 Create two SSO groups

1. Select **Groups** in the navigation pane.
2. Select **Create group**.
3. Create a group named `Develop`.
4. Create another group named `DevOps`.
5. Open the `Develop` group.
6. Add `dev-sso-user` to the group.
7. Open the `DevOps` group.
8. Add `devops-sso-user` to the group.

### 10.4 Create permission sets

Create two permission sets using the customer-managed policies from Section 5.

**Develop permission set:**

1. Open **Permission sets**.
2. Select **Create permission set**.
3. Choose **Custom permission set**.
4. Under customer-managed policies, specify `DevelopS3ReadPolicy`.
5. Enter the permission set name: `DevelopSSOPermissionSet`.
6. Complete creation.

**DevOps permission set:**

1. Select **Create permission set** again.
2. Choose **Custom permission set**.
3. Under customer-managed policies, specify `DevOpsEC2ReadPolicy`.
4. Enter the permission set name: `DevOpsSSOPermissionSet`.
5. Complete creation.

**Important:** The customer-managed policies must already exist in the AWS account with matching names. We created them in Section 5.

### 10.5 Assign SSO groups to the AWS account

1. In IAM Identity Center, select **AWS accounts**.
2. Select your training AWS account.
3. Select **Assign users or groups**.
4. Open the **Groups** tab.
5. Select `Develop`.
6. Select **Next**.
7. Select `DevelopSSOPermissionSet`.
8. Review the assignment and submit it.
9. Repeat the process for `DevOps`.
10. Assign `DevOpsSSOPermissionSet` to the DevOps group.

### 10.6 Test SSO login

1. Open IAM Identity Center.
2. Find the **AWS access portal URL**.
3. Open the URL in a private/incognito browser window.
4. Sign in as `dev-sso-user`.
5. Open the assigned AWS account.
6. Select the available Develop permission set.
7. Verify that the user receives S3 read-only access.

Repeat the process for `devops-sso-user` and verify EC2 read-only access.

**Expected result:**

- Develop has one SSO login.
- DevOps has one SSO login.
- Each user receives access through the appropriate group and permission set.

**Important distinction:** IAM Identity Center creates and manages its own AWS roles from permission sets. These are separate from the four manually created IAM roles in Sections 6–9. The same customer-managed permission policies are reused.

---

## 11. Enable MFA for the IAM administrator

Use a free authenticator app for this exercise.

1. Open **IAM → Users**.
2. Select `admin1`.
3. Open the **Security credentials** tab.
4. Find the **Multi-factor authentication (MFA)** section.
5. Select **Assign MFA device**.
6. Enter a device name.
7. Select **Authenticator app**.
8. Scan the QR code using an authenticator app.
9. Enter the requested verification code or codes.
10. Select **Assign MFA**.
11. Sign out and sign in again as `admin1`.
12. Confirm that AWS requests the MFA code.

**Expected result:** The administrator must complete MFA during sign-in.

---

## 12. Completion checklist

- [ ] Created four IAM groups.
- [ ] Created the seven IAM users.
- [ ] Added users to the correct groups.
- [ ] Created four customer-managed IAM policies using JSON.
- [ ] Created four IAM roles.
- [ ] Attached the matching permission policies to the roles.
- [ ] Configured each group to assume its matching role.
- [ ] Tested role switching for all four groups.
- [ ] Created two IAM Identity Center users.
- [ ] Created Develop and DevOps SSO groups.
- [ ] Created two SSO permission sets.
- [ ] Assigned SSO groups to the training AWS account.
- [ ] Tested both SSO logins.
- [ ] Enabled MFA for the administrator.

---

## 13. Key takeaways

- IAM users represent identities.
- IAM groups organize users.
- IAM policies define permissions.
- IAM roles provide temporary credentials.
- Permission policies define what a role can do.
- Trust policies define who can assume a role.
- `sts:AssumeRole` allows an authorized user to switch roles.
- IAM Identity Center provides SSO using users, groups, and permission sets.
- IAM Identity Center creates and manages its own roles for permission sets.

---

## 14. Cost and cleanup

This lab uses IAM, AWS STS, and IAM Identity Center without creating paid compute, storage, or directory resources.

After the trainer confirms the lab is complete:

1. Open **IAM → Users** and delete temporary IAM users if they are no longer needed.
2. Open **IAM → User groups** and delete temporary groups after removing their users and policies.
3. Open **IAM → Roles** and delete the four temporary roles.
4. Open **IAM → Policies** and delete the four custom permission policies after detaching them from roles.
5. Remove the temporary inline group policies.
6. In IAM Identity Center, remove the AWS account assignments.
7. Delete the temporary permission sets, groups, and users if they are no longer needed.
8. Do not delete the training administrator identity or shared resources without the trainer's approval.

**Do not create:** EC2 instances, S3 buckets, NAT Gateways, AWS Managed Microsoft AD, Simple AD, or AD Connector for this exercise.

**Cost reminder:** IAM and IAM Identity Center are offered at no additional charge. Do not connect paid directory services or create additional AWS resources for this lab.
