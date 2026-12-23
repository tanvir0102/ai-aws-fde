# Amazon S3 Static Website Hosting

## Overview

This AWS SimuLearn practice lab demonstrates how to improve website reliability by hosting a static website in Amazon Simple Storage Service (Amazon S3).

The lab also introduces two core S3 responsibilities:

- Enabling static website hosting on a bucket.
- Reviewing a bucket policy that controls public access to website content.

The practice environment provides an S3 bucket containing the website files. The final exercise requires renaming `index.html` to `waves.html` and validating the result.

## Architecture

The architecture uses Amazon S3 to serve website objects through the S3 website endpoint.

![Cloud Computing Essentials architecture](./CloudComputingEssentials.png)

### Request flow

1. City residents access the city web portal from a browser.
2. The browser sends a request to the S3 website endpoint.
3. Amazon S3 retrieves the requested root object from the website bucket.
4. The bucket policy allows the required public access.
5. S3 returns the website content to the browser.

The public-facing content for this lab is the object renamed from `index.html` to `waves.html`.

## Solution Request

Improve website reliability by migrating the site to Amazon S3 static website hosting.

The solution must:

- Use an S3 bucket for website hosting.
- Enable static website hosting.
- Configure public access according to the lab requirements.
- Rename `index.html` to `waves.html`.
- Preserve the website bucket name for validation.

## Learning Objectives

By completing this lab, you will be able to:

- Identify the S3 bucket used for static website hosting.
- Enable static website hosting on an S3 bucket.
- Configure the website index document.
- Review an S3 bucket policy.
- Understand the relationship between bucket objects and the public website endpoint.
- Rename an object in an S3 bucket.

## AWS Resources Used

| Resource | Purpose |
| --- | --- |
| Amazon S3 bucket | Stores the website files and serves static website content |
| Static website hosting | Enables access through an S3 website endpoint |
| Bucket policy | Controls access to objects in the website bucket |
| S3 object | Represents each file stored in the bucket |
| Web browser | Requests and displays the hosted website |

## Practice Lab Goals

The guided practice demonstrates how to:

- Review a bucket policy that secures an S3 bucket.
- Enable static website hosting on the bucket.
- Configure and test the website index document.

## Prerequisites

Before starting, confirm that you have:

- Access to the AWS Management Console.
- Permissions to view and modify the lab S3 bucket.
- Permissions to rename objects in the bucket.
- The name of the lab website bucket, which starts with `website-bucket-`.

## Static Website Files

This folder includes two ready-to-upload HTML files:

| File | Purpose |
| --- | --- |
| [`index.html`](./index.html) | Main page served as the website index document |
| [`error.html`](./error.html) | Custom page served for missing objects or HTTP errors |

Upload both files to the root of the `website-bucket-*` S3 bucket before enabling or validating static website hosting.

To upload them:

1. Open the target bucket.
2. Choose **Upload**.
3. Select `index.html` and `error.html`.
4. Keep the files at the root of the bucket.
5. Choose **Upload** and wait for both files to finish uploading.

## Step 1: Open Amazon S3

1. Sign in to the AWS Management Console.
2. Open the **Amazon S3** service.
3. Select **Buckets** from the S3 navigation pane.
4. Identify the bucket whose name starts with `website-bucket-`.

Do not modify unrelated buckets.

## Step 2: Review the Website Bucket

Open the identified website bucket and review its objects.

Confirm that it contains:

- `index.html`, or
- The `waves.html` file after the DIY task is complete.

The bucket may also contain supporting objects such as images or stylesheets.

## Step 3: Review the Bucket Policy

1. Open the **Permissions** tab.
2. Review the **Bucket policy** section.
3. Confirm that the policy defines the access expected by the static website.
4. Do not add unrestricted permissions outside the lab requirements.

A typical website bucket policy grants public read access to objects. The lab policy controls access through an allow statement for the bucket objects.

Example policy structure:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<website-bucket-name>/*"
    }
  ]
}
```

Replace `<website-bucket-name>` with the actual bucket name only when editing a policy.

> Public bucket access is suitable only for content that is intentionally published. Do not use this pattern for private or sensitive data.

## Step 4: Enable Static Website Hosting

1. Open the **Properties** tab.
2. Scroll to **Static website hosting**.
3. Choose **Edit**.
4. Select **Enable**.
5. Choose **Host a static website**.
6. Enter `index.html` as the index document before renaming the object.
7. Enter `error.html` as the error document.
8. Save the changes.

After saving, S3 provides a website endpoint with a format similar to:

```text
http://<bucket-name>.s3-website-<region>.amazonaws.com
```

The exact regional endpoint depends on the AWS Region.

## Step 5: Rename `index.html` to `waves.html`

This is the DIY task.

1. Open the website bucket.
2. Select `index.html`.
3. Open the **Actions** dropdown.
4. Choose **Rename**.
5. Enter `waves.html` as the new object name.
6. Confirm the rename.

After the rename, the bucket must contain:

```text
waves.html
```

It must not contain `index.html` for successful lab validation.

### Important note

The lab requires the S3 object to be renamed. Renaming the object changes the key used to identify it. The file content remains the same.

If the lab does not automatically validate the rename, enter the website bucket name in the validation field only after renaming the object.

After the rename, return to **Properties** > **Static website hosting** and change the index document from `index.html` to `waves.html` so the website endpoint resolves the renamed object.

## Step 6: Verify the Bucket Configuration

Verify the following items:

- Static website hosting is enabled.
- The index document setting matches the lab configuration.
- The public-read policy exists if public access is required.
- `index.html` is renamed to `waves.html`.
- The bucket name starts with `website-bucket-`.

The lab validation server searches for `waves.html` in the website bucket.

## DIY Goal

Rename:

```text
index.html
```

to:

```text
waves.html
```

Use the **Actions** dropdown in the S3 console and enter the website bucket name in the validation field.

## Solution Validation

The solution is valid when:

- The target S3 bucket starts with `website-bucket-`.
- Static website hosting is enabled.
- The bucket policy is reviewed or configured as required.
- `waves.html` exists in the bucket.
- `index.html` no longer exists after the rename.

The validation server confirms the presence of `waves.html`.

## Troubleshooting

### The object cannot be renamed

- Confirm that the correct website bucket is selected.
- Confirm that `index.html` is an object and not a folder.
- Confirm that the current account has `s3:PutObject` and `s3:DeleteObject` permissions.
- Use the **Actions** dropdown instead of manually uploading a new file.

### The website is not accessible

- Confirm that static website hosting is enabled.
- Confirm that the bucket policy allows `s3:GetObject`.
- Confirm that Block Public Access settings permit public bucket access if required by the lab.
- Use the S3 **Static website hosting** endpoint rather than the object URL.

### Validation cannot find `waves.html`

- Confirm that the renamed object is in the root of the website bucket.
- Confirm the filename is exactly `waves.html`.
- Confirm that the correct bucket name was entered.
- Refresh the bucket object list after the rename.

### The bucket name is unknown

Search for buckets that start with:

```text
website-bucket-
```

Do not rename objects in a bucket with an unrelated name.

## Cleanup

This lab may manage resources for you. If cleanup is required:

1. Remove objects created only for testing.
2. Disable static website hosting if you created it outside the lab environment.
3. Restore or delete temporary bucket policies only after verifying that they are no longer needed.
4. Delete temporary test buckets only if they are confirmed to be outside the AWS SimuLearn environment.
