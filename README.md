# AWS S3 Static Website Hosting Lab

A guided AWS Academy lab from my NETC 3302 cloud computing coursework at Northwest Vista College. I configured an Amazon S3 bucket for static website hosting and displayed a webpage using its website endpoint.

## What I practiced

- Configured a bucket policy allowing public `s3:GetObject` access for website content in the lab.
- Reviewed the bucket's Block Public Access settings.
- Opened the website endpoint to check that the page displayed.

## Lab evidence

### Bucket policy

![Cropped and redacted bucket policy](bucket-policy.png)

### Website preview

![Cropped website heading](website-preview.png)

The images are cropped to remove account identifiers, bucket names, and unrelated personal content. The policy resource line is redacted.

## Security considerations

Public read access exposes objects covered by the policy. In a production environment, I would review access requirements and consider CloudFront with a private S3 origin for HTTPS and restricted bucket access. S3 website endpoints use HTTP.

## Troubleshooting

If the page does not load, I would check the website hosting configuration and index document name, the bucket policy, and applicable Block Public Access settings. I would then test the endpoint again.

## References

- [Amazon S3 website hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
- [Amazon S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
