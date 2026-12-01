**English** | [日本語](2026-aws-reinvent-idea-to-app-developers.ja.md)

# AWS re:Invent 2026 on taking a web app from idea to deployment

## Overview

- Eric Johnson’s AWS roundup covers account setup, local testing, web deployment, and coding agent collaboration.
- Its keynote announcements include new AWS Amplify, combining hosting, database, and authentication, and a shared Kiro Crew workspace.
- The article also explains where AWS Emulator and Lambda Web Functions fit in the development workflow.

## Six practical points

- Map each stage to an owner and a review point, from account setup to the first deployment.
- Use the emulator for supported service calls and check cloud behavior separately before release.
- Lambda Web Functions can run a web server in a conventional framework such as Express or Next.js.
- The new Amplify provides separate preview and production environments, with separate databases when the backend is configured.
- Shared Kiro Crew supports ongoing team tasks and makes skills derived from feedback inspectable.
- In a pilot, time the path to a working preview and verify database isolation, release approval, and rollback.

## Source and review scope

- Eric Johnson, AWS News Blog, 2026-11-30 as displayed on the English page. Reviewed that edition on 2026-12-02 JST. Deployment and rollback were not exercised.
- [AWS News Blog (Japanese link supplied)](https://aws.amazon.com/jp/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- [AWS News Blog (English source reviewed)](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- [Kiro Crew for Teams announcement](https://kiro.dev/blog/crew-for-teams/)

## Deployment and review

AWS gives an under-a-minute deployment example and describes rollback to a prior site deployment. Record the time to a healthy preview and test database migration and recovery separately for the chosen application.

## Related notes

[AWS Emulator for local testing](../cloud-resilience/2026-aws-emulator-local-testing.md)

## A small proposed check

Deploy a sample app to a preview environment with disposable data. Have a team member review a change and verify database separation and site rollback before considering a production workflow.
