# roles
Assume AWS credentials:
```
$env:AWS_PROFILE="dev"; $env:AWS_REGION="us-east-1"; aws sts get-caller-identity
```

Make a new role:
```
aws iam create-role --role-name GitHubActions-Terraform-Website --assume-role-policy-document file://github-actions-role-trust-website.json
```

Update role with policy:
```
aws iam update-assume-role-policy --role-name GitHubActions-Terraform  --policy-document file://github-actions-role-trust.json
```

Update a role:
```
aws iam put-role-policy --role-name GitHubActions-Terraform-Website --policy-name GitHubActions-Terraform-Policy --policy-document file://github-actions-role-policy-website.json
```