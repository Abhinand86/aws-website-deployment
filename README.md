# Deploying a static website on AWS

I hosted a portfolio page on an Ubuntu EC2 instance in the Mumbai region. I stored the website in Amazon S3, downloaded it to the server with the AWS CLI, and served it over HTTP using Apache.

## Architecture

![The EC2 instance uses an IAM role to read from S3. Apache serves the downloaded page to visitors.](architecture.png)

The browser connects to EC2. Apache serves the local copy of the page, so updating the file in S3 requires another sync before visitors see the change.

## Deployment walkthrough

### 1. Store the website in S3

I uploaded `index.html` to the root of the bucket.

![S3 object list showing index.html](screenshots/01-S3bucket.png)

### 2. Grant the server read access

I attached `AmazonS3ReadOnlyAccess` to an existing EC2 role. This managed policy allows reads across buckets. A future improvement is to limit access to the website bucket.

![IAM role with S3 read access and Systems Manager permissions](screenshots/02-IAM%20Role.png)

### 3. Launch the web server

I launched a `t3.micro` instance running Ubuntu 26.04 and attached the IAM role through an instance profile.

![Running EC2 instance with the IAM role attached](screenshots/03-EC2%20Instance.png)

### 4. Configure inbound traffic

I allowed public HTTP traffic on port 80 and restricted SSH on port 22 to a single IPv4 address. The security group also allowed port 443. I tested the website over HTTP only.

![Inbound rules for HTTP, HTTPS and restricted SSH](screenshots/04-Security%20Group.png)

### 5. Check Apache

After installing Apache, I ran `systemctl status apache2` and confirmed the service was **active (running)**.

![Apache service status on Ubuntu](screenshots/05-Status-Server.png)

### 6. Copy the page into the Apache document root

My first sync failed with `[Errno 13] Permission denied`. The error named a temporary file under `/var/www/html/`. That pointed to a local write permission problem. I retried with `sudo` and the download succeeded without changing the IAM role.

```bash
# Replace YOUR-BUCKET with the website bucket name.
sudo aws s3 sync s3://YOUR-BUCKET/ /var/www/html/
```

![Terminal showing the failed write and successful download after retrying with sudo](screenshots/06-EC2-S3%20sync.png)

### 7. Verify the deployment

I opened the EC2 public IPv4 address in a browser and confirmed that Apache served the portfolio page.

![Portfolio page served from EC2](screenshots/07-Live-Website.png)

## Next steps

I plan to automate the deployment with Terraform, narrow the IAM permissions to this bucket and configure HTTPS.

