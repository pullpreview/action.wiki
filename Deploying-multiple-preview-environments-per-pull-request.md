<img width="910" alt="Multiple deployments per PR" src="https://user-images.githubusercontent.com/6114/235649045-2c81c05c-75e6-436b-8bcd-5c76af79f605.png">

If you require multiple preview environments for a single pull request, you can specify multiple jobs in your workflow, and name each environment with a `deployment_variant` option (limited to 4 characters maximum):

<img width="1391" alt="Workflow file with 2 pullpreview jobs" src="https://user-images.githubusercontent.com/6114/235649511-b0d4cd10-9964-49cb-9e08-c05d4ef33ca8.png">

Note that you can choose to deploy another repository using this feature.