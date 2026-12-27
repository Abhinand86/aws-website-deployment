# Hosting a static website on Amazon EC2

I deployed a portfolio page on an Ubuntu EC2 instance in the AWS Mumbai region. I stored the HTML in S3, used the AWS CLI to download it to the server, and opened the page through the public IPv4 address.

![S3 supplies the website file to EC2. An IAM role grants read access. A browser requests the local copy from Apache over HTTP.](architecture.png)

## How the deployment works

1. I uploaded `index.html` to S3 and launched a `t3.micro` EC2 instance running Ubuntu 26.04.
2. I attached an instance profile with the `EC2-SSM-ROLE` role. Its `AmazonS3ReadOnlyAccess` policy provided read access to S3.
3. I restricted SSH to one IPv4 address and allowed public HTTP traffic on port 80.
4. I installed Apache and the AWS CLI, then synced the website into the Apache document root.

## What I ran on EC2

The commands below use a placeholder for the bucket name. Replace it with your own website bucket before running them on a fresh server.

```bash
sudo apt update
sudo apt install -y apache2 awscli
systemctl status apache2 --no-pager
sudo aws s3 sync s3://YOUR-WEBSITE-BUCKET/ /var/www/html/
```

## Troubleshooting the download

My first sync returned `[Errno 13] Permission denied`. The error named a file under `/var/www/html/`, which pointed me to the Linux destination directory. Running the same sync with `sudo` let the CLI write the file. I left the IAM permissions unchanged.

## What I verified

- Apache reported `active (running)`.
- The CLI reported a successful download of `index.html`.
- The browser displayed the portfolio at the EC2 public address over HTTP.

Apache serves the local file. When I update S3, I need to run the sync again to publish the change.

## Next improvements

I plan to scope S3 read access to the website bucket, configure HTTPS, and use Terraform to reproduce the deployment. This repository documents a manual lab and has no public demo link.
