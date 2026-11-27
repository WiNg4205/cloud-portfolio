### 08/11/26
- Read up on CloudFront and Origin Access Control (OAC)
- Created a placeholder `index.html`
- Created the private S3 bucket with Terraform
- Added Cloudfront with OAC to the Terraform config

### 09/11/26
- Added a bucket policy so only that distribution can read the files
- Added an output that prints the site address
- ran `terraform apply` -> deployed CloudFront distribution

### 22/11/26
- introduction to Route 53
- read up more in depth about DNS records, DNS routing (a bit of base knowledge already from current job)
- registered wing4205.com domain ($16USD/year)

### 24/11/26
- created certificate and deployed -> still showing as an error getting resource
- added html file to the bucket
- tested working for wing4205.com

### 27/11/26
- cleaned up code with variables and outputs
- discovered the `terraform fmt` command so no more manual spaces
- deployed changes