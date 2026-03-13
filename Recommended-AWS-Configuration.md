This page presents the recommended AWS setup for PullPreview on Lightsail.

## 1. Use GitHub OIDC + `AssumeRole` (recommended)

Prefer short-lived credentials via GitHub OIDC instead of long-lived `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.

In your workflow:

- grant `id-token: write` permission
- call `aws-actions/configure-aws-credentials` with `role-to-assume`
- run PullPreview after credentials are configured

Example:

```yaml
permissions:
  id-token: write
  contents: read
  pull-requests: write

steps:
  - uses: actions/checkout@v6

  - name: Configure AWS credentials (OIDC)
    uses: aws-actions/configure-aws-credentials@v5
    with:
      role-to-assume: arn:aws:iam::123456789012:role/pullpreview
      aws-region: us-east-1

  - uses: pullpreview/action@v6
```

Official setup docs:

- GitHub: [Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- AWS IAM: [Create an OpenID Connect (OIDC) identity provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- AWS IAM: [Create a role for OIDC federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)

## 2. Restrict IAM policy on the assumed role

PullPreview only requires Lightsail API access, so keep the role policy limited:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lightsail:*"
      ],
      "Resource": "*"
    }
  ]
}
```

Also restrict the role trust policy to your repository (and optionally branch/environment) using OIDC token conditions.

## 3. (Optional) Isolated AWS account

For security and billing separation, you can create a dedicated AWS account for preview environments and place the OIDC role there.

&rarr; [Procedure to create AWS sub-accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html)

## 4. Fallback if OIDC is not possible

If your org cannot use OIDC yet, use a dedicated IAM user with a dedicated access key pair scoped to PullPreview only, and keep the same least-privilege policy.
