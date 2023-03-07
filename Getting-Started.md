## 0. Prerequisite

Make sure your application has a valid Docker Compose file that can boot a complete environment. All versions are supported. By default it assumes a compose file in the root of your repository, named `docker-compose.yml`.

If you don't have one and just want to test the action, you can use the self-contained example below that deploys a wordpress instance ([repo](https://github.com/pullpreview/demo-wordpress)) or see an example of a big Open-Source Rails app using pullpreview ([repo](https://github.com/opf/openproject/blob/dev/.github/workflows/pullpreview.yml)):

```yaml
version: '3.3'

services:
   db:
     image: mysql:5.7
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "80:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress
       WORDPRESS_DB_NAME: wordpress
volumes:
    db_data: {}
```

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
    branches: [main]
  pull_request:
    types: [labeled, unlabeled, synchronize, closed, reopened]

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
    - uses: actions/checkout@v2
    - uses: pullpreview/action@v5
      with:
        admins: crohr,other-github-user
      env:
        AWS_ACCESS_KEY_ID: "${{ secrets.AWS_ACCESS_KEY_ID }}"
        AWS_SECRET_ACCESS_KEY: "${{ secrets.AWS_SECRET_ACCESS_KEY }}"
        AWS_REGION: "us-east-1"
```

More examples can be found under [[Workflow Examples]].

## 4. That's it!

PullPreview is now ready to be used: open a PR, add the `pullpreview` label, and you're done.
