---
title: "Demo Video"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**Live Production URL:** <https://d2tm9q0ah83pvf.cloudfront.net/>

**Demo Video (2 minutes):** <https://nhuttan-may.github.io/fcj-workshop/videos/imageguard-demo.mp4>

<video controls preload="metadata" width="100%" style="max-width:960px;border-radius:8px">
  <source src="/fcj-workshop/videos/imageguard-demo.mp4" type="video/mp4">
  Your browser cannot play the embedded video; please open the MP4 link above.
</video>

## Video Walkthrough Breakdown

| Timestamp | Demonstration Step |
|---|---|
| `0:00` | ImageGuard landing page served through CloudFront (English UI) |
| `0:04` | Redirect to Cognito Managed Login and sign up with a new email and compliant password |
| `0:40` | Enter the email verification code from Cognito to activate the account |
| `0:52` | Redirect back after sign-in showing dashboard statistics, upload box, and an empty gallery |
| `1:00` | Select motorbike photo `xe.jpg` and upload directly to S3 via Presigned URL |
| `1:20` | Within seconds, status updates to **APPROVED** with labels (`Machine`, `Wheel`, `Motorcycle`, `Transportation`, `Vehicle`, `Scooter`) and toast notification |
| `1:28` | Upload knife photo `dao.jpg`; gallery temporarily shows *"Moderating…"* |
| `1:40` | Status switches to **REJECTED** under category **Violence**; blocked image remains hidden |
| `1:44` | Open Gmail to confirm the SNS alert containing `userId`, `imageId`, `s3Key`, and `blockedCategories` |
| `1:52` | Return to the web app: stats update to 2 images (1 approved, 1 blocked) with ~3s average turnaround |

> **Security note:** The SNS unsubscribe link inside the alert email is blurred in the recording because anyone holding that link could unsubscribe the administrator from future alerts.

Details outside this 2-minute walkthrough are documented with screenshots in the corresponding sections: architecture and design rationale ([5.3](../5.3-architecture/)), step-by-step provisioning ([5.4](../5.4-lab-guide/)), DynamoDB records, CloudWatch monitoring, security & error-case verification ([5.5](../5.5-testing/)), cost analysis ([5.6](../5.6-cost/)), and clean-up ([5.7](../5.7-cleanup/)).
