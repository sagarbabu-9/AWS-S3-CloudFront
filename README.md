# Static Website Hosting on AWS S3 with CloudFront CDN

A production-ready static website hosting project built using **Amazon S3** and **Amazon CloudFront**. This project demonstrates how to host a secure, scalable, and highly available static website with HTTPS, global content delivery, and version control using AWS services.

---

## 📌 Project Overview

This project hosts a static website on **Amazon S3** while using **Amazon CloudFront** as a Content Delivery Network (CDN) to improve performance and provide HTTPS support.

The website is designed following AWS best practices, including:

- Static website hosting with Amazon S3
- Global content delivery using CloudFront
- HTTPS encryption
- S3 Versioning for rollback support
- IAM least-privilege access
- Bucket policies for secure public access
- High availability without managing servers

---

## 🏗️ Architecture

```
                User
                  │
                  ▼
         Amazon CloudFront
                  │
                  ▼
         Amazon S3 Bucket
        (Static Website Files)
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---------|----------|
| Amazon S3 | Stores and hosts static website files |
| Amazon CloudFront | CDN for low-latency global delivery |
| AWS IAM | Access management and permissions |
| Bucket Policies | Secure public access configuration |
| AWS Certificate Manager (Optional) | SSL certificate for custom domains |

---

## 📂 Project Structure

```
AWS-S3-Static-Website/
│
├── index.html
├── style.css
├── script.js
├── images/
├── assets/
└── README.md
```

> The project structure may vary depending on your website files.

---

## 🚀 Features

- Static website hosted on Amazon S3
- Global content delivery using CloudFront CDN
- HTTPS support
- Versioning enabled for rollback and disaster recovery
- Highly available architecture
- Scalable without server management
- Secure IAM permissions
- Bucket policy configuration
- Fast page loading across regions

---

## ⚙️ Deployment Steps

### 1. Create an S3 Bucket

- Create a new S3 bucket.
- Disable "Block Public Access" if hosting publicly.
- Enable Static Website Hosting.
- Upload website files.

---

### 2. Enable Versioning

Navigate to:

```
Bucket
→ Properties
→ Versioning
→ Enable
```

This allows recovery of previous versions of files.

---

### 3. Configure Bucket Policy

Grant read access only to website objects.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

---

### 4. Create a CloudFront Distribution

- Origin: S3 Bucket
- Default Root Object:
```
index.html
```

- Enable HTTPS
- Create Distribution
- Wait until deployment completes

---


## 🔒 Security

- IAM least-privilege permissions
- Bucket policies configured for controlled public access
- HTTPS enabled using CloudFront
- Versioning enabled for accidental deletion recovery

---

## 📈 Benefits

- Highly Available
- Globally Distributed
- Cost Effective
- Secure
- Scalable
- Serverless
- Easy Rollback using Versioning

---

## 📸 Screenshots

Add screenshots of:

- S3 Bucket
- Static Website Hosting
- Bucket Versioning
- Bucket Policy
- CloudFront Distribution
- Website Output

Example:

```
screenshots/
├── s3-bucket.png
├── cloudfront.png
├── website.png
└── versioning.png
```

---

## 💡 Learning Outcomes

Through this project, I gained hands-on experience with:

- Amazon S3 Static Website Hosting
- CloudFront CDN Configuration
- HTTPS Delivery
- IAM Best Practices
- Bucket Policies
- Versioning
- AWS Security Concepts
- High Availability Architecture
- Serverless Web Hosting

---

## 🧪 Future Enhancements

- Custom Domain using Route 53
- SSL Certificate using AWS Certificate Manager
- CI/CD using GitHub Actions
- Infrastructure as Code using Terraform
- AWS WAF Integration
- CloudWatch Monitoring
- Access Logs
- S3 Lifecycle Policies

---

## 👨‍💻 Author

**Sagar Babu**

DevOps & Cloud Enthusiast

---

## 📄 License

This project is created for educational and portfolio purposes.
