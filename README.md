# 🌐 Static Website Hosting on AWS S3 via CLI

This project demonstrates how to host a static website using **Amazon S3** and the **AWS Command Line Interface (CLI)**. It includes configuring a bucket, setting public access policies, uploading site files, and troubleshooting real-world AWS permissions errors.

## 📸 Screensshot

<img width="1267" height="1010" alt="Screenshot 2025-08-06 at 6 58 42 am" src="https://github.com/user-attachments/assets/64c35a5b-49a8-41eb-8c4b-425f262b3690" />


## 🔗 Live Demo

👉 [Visit Website](http://learnaws-lab-storage.s3-website-us-east-1.amazonaws.com)

> Hosted using S3’s static website feature in the **us-east-1 (N. Virginia)** region.

---

## 🧱 Project Structure

my-static-site/
├── index.html
├── 404.html
├── style.css
└── bucket-policy.json




## 🚀 How I Built It

### Step 1: Set Up AWS CLI
Configured the AWS CLI with IAM credentials using:

```bash

aws configure

Step 2 : Create & Configure S3 Bucket
Created a bucket and enabled static website hosting

aws s3 mb s3://learnaws-lab-storage --region us-east-1
aws s3 website s3://learnaws-lab-storage/ --index-document index.html --error-document 404.html

Step 3: Set up Public access policy
Attached a bucket policy to allow public read access

aws s3api put-bucket-policy \
  --bucket learnaws-lab-storage \
  --policy file://bucket-policy.json

Step 4: Upload Static files.
aws s3 cp . s3://learnaws-lab-storage/ --recursive

What I Learned
✅ How to configure AWS CLI with IAM users

✅ Created an S3 bucket with static site hosting

✅ Resolved AccessControlListNotSupported and AccessDenied errors

✅ Understood the difference between ACLs and bucket policies

✅ Uploaded and verified a live site via CLI

✅ Documented and published the project using Git and GitHub


Tools Used

AWS S3

AWS CLI

IAM

Git & GitHub

HTML/CSS

Future Improvements
Automate site deployment with a Bash or Python script

Add CI/CD pipeline for automatic deploys

Rebuild using Terraform for Infrastructure as Code

Connect a custom domain using Route53


