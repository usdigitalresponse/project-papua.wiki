[**HOME**](Home) » [**TECHNICAL DOCUMENTATION**](papua-technical-documentation) » [**SECURITY OVERVIEW**](security-overview)

# Frontend

## Requirements

- All user input returned to the frontend is properly output encoded by default in React. There are no instances of [`dangerouslySetInnerHTML`](https://zhenyong.github.io/react/tips/dangerously-set-inner-html.html), which circumvents React’s default protections.
- [Snyk vulnerability and dependency scanning](https://support.snyk.io/hc/en-us/articles/360004032117-GitHub-integration) runs on every PR to check for vulnerabilities in dependencies.
- [Trufflehog secrets detection](https://github.com/dxa4481/truffleHog) has been ran against the repository.

## Out of Scope
- Denial of Service (DoS) Attack Vectors
- AuthN and AuthZ
- Session Hijacking
- Cross Site Request Forgery (CSRF)

## Additional Thoughts
**Security Headers:** if the State hosts the Frontend, it is highly recommended that they review and implement all applicable security headers
- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Frame-Options`
- `X-Content-Type-Options`
- `X-Xss-Protection`

# Backend
A complete security review of the backend has not been completed.

If you are new to AWS here are a few articles on security best practices to read before implementing:
- [General Best Practices](https://aws.amazon.com/premiumsupport/knowledge-center/security-best-practices/)
- [Understanding the Root User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)
- [Identity and Access Management (IAM) Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Simple Storage Service (S3) Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/dev/security-best-practices.html)
- [Lambda Security Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/lambda-security.html)
