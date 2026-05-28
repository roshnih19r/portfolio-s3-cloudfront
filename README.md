#  Static Website Hosting on AWS

Static portfolio website hosted on AWS S3 with CloudFront CDN distribution.

##  Tech Stack
- **Storage:** AWS S3
- **CDN:** AWS CloudFront
- **Frontend:** HTML, CSS

##  Features
- Static website hosting on S3
- CloudFront CDN for fast delivery
- Global content distribution
- Low latency access worldwide

##  Architecture
```
HTML/CSS Files
      ↓
AWS S3 Bucket (Static Hosting)
      ↓
CloudFront Distribution (CDN)
      ↓
Fast Global Access! 
```
## Live Demo

[View Website](https://roshni-portfolio-site.s3.ap-south-1.amazonaws.com/S3file1+(1).html)

##  Steps Followed
1. Created S3 bucket
2. Enabled static website hosting
3. Uploaded HTML/CSS files
4. Created CloudFront distribution
5. Connected S3 as origin
