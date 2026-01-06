The buildspec.yml file defines how AWS CodeBuild should build, tag, and publish a Docker image, and how that image is passed to ECS for deployment.

AWS CodeBuild executes this file in four main sections:

- Version
- Environment variables
- Build phases
- Artifacts

## 1️⃣ Version Declaration
```yml
version: 0.2
```
What this means:

- Specifies the buildspec schema version
- 0.2 is the current and recommended version

AWS uses this to correctly interpret the structure of the file.

## 2️⃣ Environment Variables
```yml
env:
  variables:
    IMAGE_REPO_NAME: user-service
    AWS_ACCOUNT_ID: 348184816643
    AWS_REGION: ap-southeast-1
    IMAGE_TAG: latest
```
### Why environment variables are used

Instead of hardcoding values inside commands, variables:

- Improve readability
- Make the file reusable
- Allow easy updates without changing logic

### Variable Breakdown

| Variable	| Purpose |
|-------------|----------|
| IMAGE_REPO_NAME| Name of the ECR repository|
| AWS_ACCOUNT_ID| AWS account where ECR exists|
| AWS_REGION  | Region of ECR and ECS|
| IMAGE_TAG  | Docker image version tag|

💡 Best Practice Note:
In production, IMAGE_TAG is often set to:

- Git commit hash
- Build number
- Semantic version
instead of `latest`.

## 3️⃣ Build Phases

CodeBuild runs these phases in order.

🔹 pre_build Phase
```yml
pre_build:
  commands:
    - echo Logging in to Amazon ECR...
    - aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```
### What happens here

- Authenticates Docker with Amazon ECR
- Uses temporary IAM credentials assigned to the CodeBuild role
- No passwords are stored or hardcoded

### Why this step is mandatory

Without logging in:

- Docker cannot push images to ECR
- Build would fail at the push stage

This is the **secure AWS-recommended way** to authenticate with ECR.

🔹 build Phase
```ymlbuild:
  commands:
    - echo Building the Docker image...
    - cd user-service
    - npm install
    - docker build -t $IMAGE_REPO_NAME .
    - docker tag $IMAGE_REPO_NAME:$IMAGE_TAG $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG
```
### Step-by-step explanation
- `cd user-service`: Moves into the microservice directory so:

> - Dockerfile
> - package.json
> are available locally

- `npm install`: Installs Node.js dependencies and ensures the image contains all required packages

> ⚠️ This step runs outside Docker, which is acceptable for simple builds but can be optimized by moving dependency installs into the Dockerfile.

- `docker build -t $IMAGE_REPO_NAME .`: Builds the Docker image and tags it locally as `user-service:latest`

- `docker tag ...`: Adds the ECR-compatible tag (required) because ECR uses fully qualified image names

Example final image:

`348184816643.dkr.ecr.ap-southeast-1.amazonaws.com/user-service:latest`

🔹 post_build Phase
```ymlpost_build:
  commands:
    - ls -la
    - echo Pushing the Docker image...
    - docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG
    - printf '[{"name":"user-container","imageUri":"%s"}]' $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG > imagedefinitions.json
```
### Docker Image Push
`docker push ...`: Uploads the Docker image to ECR and makes it available for ECS deployments

### imagedefinitions.json — Critical for ECS Deployments
```yml
[
  {
    "name": "user-container",
    "imageUri": "ECR_IMAGE_URI"
  }
]
```
### Why this file exists

- Required by ECS deployment action in CodePipeline
- Tells ECS:
> - Which container to update
> - Which image to deploy

⚠️ Important:
The container name (`user-container`) must exactly match the container name defined in the ECS task definition.

## 4️⃣ Artifacts Section
```yml
artifacts:
  files:
    - user-service/imagedefinitions.json
```
### What this does

- Tells CodeBuild to export this file
- Makes it available to the next pipeline stage (Deploy)

Without this:

- CodePipeline cannot update ECS
- Deployment will fail