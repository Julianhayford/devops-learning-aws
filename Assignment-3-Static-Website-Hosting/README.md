# Assignment 3 – AWS Static Website Hosting and CI/CD

## Objective

Deploy a static website using Amazon S3 and CloudFront, configure a custom domain with HTTPS and automate website deployments using GitHub Actions.

## AWS Services Used

- Amazon S3
- Amazon CloudFront
- AWS Certificate Manager (ACM)
- AWS Identity and Access Management (IAM)
- AWS Lambda@Edge

## Additional Technologies Used

- GitHub
- GitHub Actions
- Cloudflare DNS
- OpenID Connect (OIDC)
- HTML
- YAML
- HTTPS
- AWS CLI

## Tasks Completed

### 1. Amazon S3 Configuration

- Created an S3 bucket to host a static website.
- Enabled static website hosting.
- Uploaded index.html and error.html files.
- Configured the bucket policy to allow public read access for the website endpoint.
- Tested the website using the S3 website endpoint.

### 2. CloudFront Distribution

- Created a CloudFront distribution.
- Configured the S3 website endpoint as the origin.
- Configured CloudFront to deliver website content.
- Enabled automatic compression.
- Configured the allowed HTTP methods as GET and HEAD.
- Used the managed CachingOptimized cache policy.
- Configured HTTPS for client connections.

### 3. Custom Domain and DNS

- Configured a custom domain using Cloudflare.
- Configured DNS records to direct website traffic to CloudFront.
- Verified that the website was accessible through the custom domain.
- Learnt how DNS integrates with AWS content delivery services.

### 4. HTTPS and AWS Certificate Manager

- Used AWS Certificate Manager to manage SSL/TLS certificates.
- Configured certificate validation using DNS.
- Configured HTTPS for secure website access through CloudFront.
- Learnt how encryption protects communication between clients and CloudFront.

### 5. CloudFront Caching

- Configured caching to improve website performance.
- Learnt how CloudFront edge locations reduce latency.
- Tested website updates and cache behaviour.
- Performed CloudFront cache invalidations to make updated content available.

### 6. Compression and Security Headers

- Enabled automatic content compression.
- Configured security headers to improve website security.
- Learnt how response headers help protect web applications.
- Explored how CloudFront response headers policies modify HTTP responses.

### 7. Lambda@Edge

- Explored URL rewriting using Lambda@Edge.
- Learnt how Lambda@Edge processes requests at CloudFront edge locations.
- Learnt how serverless functions can modify request behaviour before content is retrieved.

### 8. IAM and OpenID Connect (OIDC)

- Configured an IAM role for GitHub Actions.
- Configured OpenID Connect authentication between GitHub and AWS.
- Configured permissions for S3 deployments and CloudFront invalidations.
- Used temporary AWS credentials instead of storing permanent AWS access keys in GitHub.
- Learnt the importance of least-privilege access.

### 9. CI/CD Pipeline

- Created a GitHub repository for the static website.
- Created a GitHub Actions deployment workflow.
- Configured automated deployments when changes were pushed to the main branch.
- Configured the workflow to authenticate to AWS using OIDC.
- Automated the upload of website files to Amazon S3.
- Automated CloudFront cache invalidation.
- Verified that website updates were deployed successfully.

## Example GitHub Actions Workflow

```yaml
name: Deploy Static Website

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: eu-north-1

      - name: Upload website to S3
        run: |
          aws s3 cp index.html s3://${{ vars.S3_BUCKET }}/index.html

      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id "${{ vars.CLOUDFRONT_DISTRIBUTION_ID }}" \
            --paths "/*"
```

## Application Architecture

```text
              Users
                |
         Cloudflare DNS
                |
              HTTPS
                |
       Amazon CloudFront
                |
        Amazon S3 Bucket
                |
          Static Website
```

## CI/CD Architecture

```text
Developer
    |
Git Push
    |
GitHub Repository
    |
GitHub Actions
    |
OIDC Authentication
    |
AWS IAM Role
    |
Deploy Website to S3
    |
CloudFront Cache Invalidation
    |
Updated Website
```

## Testing and Troubleshooting

- Verified that the S3 static website endpoint was accessible.
- Tested website access through CloudFront.
- Verified custom domain resolution.
- Tested HTTPS connectivity.
- Updated website content through GitHub.
- Verified successful GitHub Actions workflow execution.
- Tested CloudFront cache invalidation.
- Confirmed that updated website content was accessible.

## Security Considerations

- Used OIDC instead of permanent AWS access keys.
- Configured IAM permissions for deployment automation.
- Enabled HTTPS for client connections.
- Configured security headers.
- Recognised that public S3 website endpoints do not support Origin Access Control.
- Identified private S3 buckets with CloudFront Origin Access Control as a more secure production alternative.

## Key Concepts Learnt

- Amazon S3 static website hosting.
- Content Delivery Networks (CDNs).
- CloudFront distributions and edge locations.
- DNS and custom domain configuration.
- SSL/TLS certificates and HTTPS.
- CloudFront caching and cache invalidation.
- Content compression.
- HTTP security headers.
- Lambda@Edge and URL rewriting.
- IAM roles and permissions.
- OpenID Connect authentication.
- GitHub Actions workflows.
- Continuous Integration and Continuous Deployment.
- Automated cloud deployments.

## Outcome

Successfully deployed a static website using Amazon S3
and CloudFront with a custom domain and HTTPS.

Implemented an automated deployment pipeline using GitHub
Actions and OIDC, allowing website updates to be deployed
to AWS without manual uploads.

## Skills Developed

- AWS Cloud Engineering
- Static Website Hosting
- Content Delivery Networks
- Cloud Security
- IAM Administration
- DNS Management
- CI/CD Automation
- GitHub Actions
- YAML
- AWS CLI
- Serverless Computing
- Infrastructure Troubleshooting

## Related Project

[Static Website CI/CD Repository](https://github.com/Julianhayford/aws-s3-cloudfront-cicd)
