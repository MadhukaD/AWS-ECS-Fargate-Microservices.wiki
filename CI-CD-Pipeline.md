## AWS CodePipeline Flow
1. Source Stage
   - Pulls code from AWS CodeCommit
2. Build Stage
   - Triggers CodeBuild per service
3. Deploy Stage
   - Updates ECS services with new images

## EventBridge Integration
- EventBridge rule monitors CodeCommit
- Any code push automatically triggers the pipeline