# EXPERIMENT NO. 6 – LOGIN INTO AWS AND IMPLEMENT IDENTITY MANAGEMENT USING AMAZON IAM

## AIM

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## REQUIREMENTS

- AWS Account
- Internet Connection
- Web Browser
- Amazon S3 Bucket

---

## PART A – ACCESS AWS IAM

### Step 1: Login to AWS Management Console

1. Open a web browser.
2. Go to the AWS Management Console.
3. Sign in using your AWS account credentials.
4. Search for **IAM** using the AWS search bar.
5. Select **IAM (Identity and Access Management)**.

**Screenshot 1 – AWS IAM Dashboard**

<img width="1358" height="677" alt="image" src="https://github.com/user-attachments/assets/2e5882a8-c59e-418b-a4e6-478672f6c010" />



---

## PART B – CREATE AN IAM GROUP

### Step 2: Create an IAM Group

1. In the IAM dashboard, select **User groups** from the left menu.
2. Click **Create group**.
3. Enter the group name:

   `cloudSecurity_2026`

4. Do not add users at this stage.
5. Click **Create group**.

The IAM group `cloudSecurity_2026` is created.

**Screenshot 2 – IAM Group Creation**

<img width="1343" height="677" alt="image" src="https://github.com/user-attachments/assets/cbae2406-d661-4ce1-8845-3d69ce51d40c" />



### Step 3: Attach an IAM Policy to the Group

1. Open the `cloudSecurity_2026` group.
2. Select the **Permissions** tab.
3. Click **Add permissions**.
4. Select **Attach policies directly**.
5. Search for:

   `AmazonS3ReadOnlyAccess`

6. Select the checkbox next to the policy.
7. Click **Next** and then **Add permissions**.

The group is now assigned read-only access to Amazon S3.

**Screenshot 3 – Attached IAM Policy**

<img width="1338" height="686" alt="image" src="https://github.com/user-attachments/assets/4db5d9c1-f342-4ac4-99d6-9705ee67fb24" />



---

## PART C – CREATE AN IAM USER

### Step 4: Create an IAM User

1. From the IAM menu, select **Users**.
2. Click **Create user**.
3. Enter the username:

   `student-158`

4. Click **Next**.

**Screenshot 4 – IAM User Creation**

<img width="1383" height="667" alt="image" src="https://github.com/user-attachments/assets/2cf6fa35-7cb2-4ae2-8bfd-6378f50855cd" />



### Step 5: Add the User to the IAM Group

1. On the Permissions page, select **Add user to group**.
2. Select the group:

   `cloudSecurity_2026`

3. Click **Next**.
4. Review the details.
5. Click **Create user**.

The user `student-158` is now a member of the `cloudSecurity_2026` group.

**Screenshot 5 – User Added to Group**

<img width="1375" height="686" alt="image" src="https://github.com/user-attachments/assets/bf3aff8b-5bb5-4870-8b18-8e7325e4bc79" />



---

## PART D – VERIFY IAM PERMISSIONS

### Step 6: Verify User Permissions

1. Open **IAM → Users**.
2. Click `student-158`.
3. Open the **Permissions** tab.
4. Check whether the following policy is displayed:

   `AmazonS3ReadOnlyAccess`

5. Check the **Attached via** column.
6. Verify that the policy is attached through the group `cloudSecurity_2026`.

The permission structure is:

```text
student-158
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access
```

**Screenshot 6 – User Permissions Verification**

<img width="1335" height="675" alt="image" src="https://github.com/user-attachments/assets/1db521dd-d451-44a9-913b-78175673093a" />



### Step 7: Enable Console Access

1. Open **IAM → Users → student-158**.
2. Select **Security credentials**.
3. Find **AWS Management Console access**.
4. Enable console access if it is disabled.
5. Create or reset the console password if required.
6. Complete the configuration.

Console access should show **Enabled**.

**Note:** Keep the password safe and do not share it with others.

**Screenshot 7 – Console Access Configuration**

<img width="1307" height="652" alt="image" src="https://github.com/user-attachments/assets/b8f8eb08-c6bd-4d26-a592-1ff9fa6f5c9b" />



---

## PART E – LOGIN AS IAM USER

### Step 8: Obtain the AWS Account ID

1. Open the AWS Management Console.
2. Click the account name in the top-right corner.
3. Find the **AWS Account ID**.
4. Copy the 12-digit account ID.

Use your own AWS account ID for this experiment.

**Screenshot 8 – AWS Account ID**

<img width="1285" height="653" alt="image" src="https://github.com/user-attachments/assets/db6308a5-e1ea-4c84-96fe-dfafaee696e4" />



### Step 9: Login as the IAM User

1. Open a new browser window or Incognito window.
2. Visit the [AWS Sign-in Page](https://signin.aws.amazon.com/console).
3. Select **IAM user** login.
4. Enter your AWS Account ID.
5. Enter the IAM username:

   `student-158`

6. Enter the configured password.
7. Click **Sign in**.
8. Complete the password change if prompted.

The AWS Management Console should open under the IAM user `student-158`.

**Screenshot 9 – IAM User Login**

<img width="1210" height="613" alt="image" src="https://github.com/user-attachments/assets/df120160-d5bd-4f1c-905b-0d1c21614578" />



---

## PART F – VERIFY AMAZON S3 ACCESS

### Step 10: Verify Amazon S3 Access

1. After logging in as `student-158`, search for **S3**.
2. Open Amazon S3.
3. Select **General purpose buckets**.
4. Check whether the previously created S3 bucket is visible.
5. Open the bucket.
6. Check whether you can view the bucket and its objects.

This confirms that the IAM policy provides S3 read access.

**Screenshot 10 – S3 Bucket Access**

<img width="1211" height="638" alt="image" src="https://github.com/user-attachments/assets/38b2426f-852f-460b-b294-4820bbe28191" />



### Step 11: Verify Least-Privilege Access

The user `student-158` has been assigned the policy:

`AmazonS3ReadOnlyAccess`

Therefore, the user can view S3 data but cannot upload, modify, or delete objects through this policy.

For testing:

1. Open the S3 bucket as `student-158`.
2. Check the available operations.
3. Do not delete any existing objects.
4. If testing an upload, use a harmless test file.
5. Attempt the upload.
6. Check whether AWS displays an **Access Denied** message.

**Important:** The S3 console may display an Upload button even when the user does not have permission. The actual permission check happens when AWS attempts the upload.

**Screenshot 11 – Access Denied Verification**

<img width="1215" height="637" alt="image" src="https://github.com/user-attachments/assets/68d72b85-389f-41da-9659-4d23e923b714" />


---

## PART G – PERMISSION VERIFICATION TABLE

| Parameter | Configuration |
|---|---|
| IAM Group | cloudSecurity_2026 |
| IAM User | student-158 |
| Attached Policy | AmazonS3ReadOnlyAccess |
| Policy Attachment | Through IAM Group |
| Console Access | Enabled |
| S3 Read Access | Allowed |
| S3 Upload Access | Denied |
| S3 Delete Access | Denied |

---

## RESULT

Thus, Identity and Access Management (IAM) was implemented in AWS by creating an IAM group, assigning the `AmazonS3ReadOnlyAccess` policy, creating an IAM user, enabling console access, and adding the user to the group.

The user's permissions were checked through the IAM Permissions page. The experiment demonstrates how AWS IAM provides user management, group-based permissions, and read-only access control for Amazon S3.
