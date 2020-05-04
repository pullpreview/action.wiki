## 0. Prerequisite

Make sure your application has a valid Docker Compose file that can boot a complete environment. All versions are supported. By default it assumes a compose file in the root of your repository, named `docker-compose.yml`.

Note: If your Compose file requires additional files to boot, which are not committed to your Git repository (e.g. a `.env` file with secrets), then you can very easily handle this case by creating that file before PullPreview is triggered, and/or committing another Compose file to be used exclusively with PullPreview (cf. [official documentation](https://docs.docker.com/compose/extends/)). The [[Workflow Examples]] section has examples for this scenario and others.

## 1. Create the label

That step is simple: create the `pullpreview` label in your repository (use whatever color you like).

## 2. Setup the AWS credentials in your repository

PullPreview launches your environments on AWS Lightsail servers. Therefore you need to get the required `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets that will allow access to create those resources in your AWS account.

Once you have the credentials, add them to your repository Settings on GitHub, under the *Secrets* section. You can name the secrets as you please, just make sure to use the same name in the workflow file that you'll create in the next step.

The simplest way to get started is to create an IAM user with full admin privileges (use the existing AWS managed policy for that), although we recommend you have a look at [[Recommended AWS Configuration]] for how to create a user with a more restricted policy.

## 3. Setup the PullPreview workflow

For PullPreview to be triggered by GitHub, you need to add it as a workflow into your repository, under the path `.github/workflows/pullpreview.yml`. Once created, do not forget to commit and push your changes to your repository.

Here is an example that enables PullPreview and specifies that GitHub users `crohr` and `other-github-user` will have SSH access into the preview environments:

```yaml
# .github/workflows/pullpreview.yml
name: PullPreview
on:
  push:
  pull_request:
    types: [labeled, unlabeled, closed]

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
    - uses: actions/checkout@v2
    - uses: pullpreview/action@v3
      with:
        admins: crohr,other-github-user
      env:
        AWS_ACCESS_KEY_ID: "${{ secrets.AWS_ACCESS_KEY_ID }}"
        AWS_SECRET_ACCESS_KEY: "${{ secrets.AWS_SECRET_ACCESS_KEY }}"
        AWS_REGION: "us-east-1"
```

More examples can be found under [[Workflow Examples]].

PullPreview is now ready to be used: open a PR, add the `pullpreview` label, and you're done.
