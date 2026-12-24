# Cloud Nine portfolio template

Part of the very first workshop soon to be hosted by the AWSCC - Adamson University entitled "Cloud Nine: Deploying Your First App in the Cloud". This is a pilot test by @novadar-star.

First time hosting a full stack template portfolio project using AWS S3 and AWS Cloudfront. I learned cloud deployment, CI/CD automation (complicated as it sounds!), and API-driven design. It was tedious but extremely fulfilling!

View the hosted site: https://d2hm8563m48dvc.cloudfront.net/


To read more about this: https://www.notion.so/Cloud-Nine-Deploying-Your-First-App-in-the-Cloud-29bcb4c6989f801daca6f891b5fa3b0f


## How it deploys

Every push to `main` runs `.github/workflows/deploy.yml`, which copies the `portfolio-website/` folder to S3 and clears the CloudFront cache. It reads these repository secrets, set under Settings > Secrets and variables > Actions: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME` and `CLOUDFRONT_DISTRIBUTION_ID`. Never write the values in a file.
