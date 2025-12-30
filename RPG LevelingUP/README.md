## The "Why"
I designed this app to help me keep track of my personal and professional goals. I chose a pixel-art style because the aesthetic is easy on the eyes and helps me get into a creative, focused mindset. Building this project was a key step in building my confidence as I moved from local development to a live, production-grade cloud environment.

## Architecture
This project follows the AWS Well-Architected Framework to ensure the application is secure, reliable, and cost-efficient.

**Hosting:** The app is hosted as a static website on Amazon S3.
**Content Delivery:** Amazon CloudFront is used to distribute the content globally with low latency.
**Security:** To follow security best practices, the S3 bucket is blocked from public access. I implemented Origin Access Control (OAC) to ensure the bucket is only reachable through an encrypted HTTPS connection via CloudFront.
**Persistence:** I utilized local storage for instant data persistence and zero-cost operation, prioritizing a fast and private user experience.



## Technologies Used
**Cloud:** AWS (S3, CloudFront, IAM, OAC)
**Frontend:** Pure HTML and CSS 
**Security:** SSL/TLS via CloudFront

## Challenges & Lessons Learned
**S3/CloudFront Handshake:** Learned how to configure Bucket Policies to allow CloudFront Service Principals while keeping the bucket private.
**Origin Pathing:** Resolved issues with S3 subdirectories by correctly configuring the Origin Path in CloudFront settings to point to the correct internal folder.
**CDN Invalidation:** Mastered the use of CloudFront Invalidations (`/*`) to force-refresh the global cache after making updates to the source files.