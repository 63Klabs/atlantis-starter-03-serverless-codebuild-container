# Admin-Ops Documentation

Operational guidance for administrators managing the Scheduled CodeBuild environment and pipeline.

## Attaching the CodeBuild CRUD Managed Policy

The pipeline's CloudFormation service role cannot create CodeBuild projects or `/aws/codebuild/` log groups by default. The application stack creates the CodeBuild project `<Prefix>-<ProjectId>-<StageId>-SchedContainer` (`SchedContainer`) and its log group `/aws/codebuild/<Prefix>-<ProjectId>-<StageId>-SchedContainer`, so the service role of every pipeline that deploys this application needs the CodeBuild CRUD managed policy.

### Where the policy comes from

The policy `<OrgPrefix>-ManagedPolicyForPipeline-CodeBuildCrud` is created once per account by the Atlantis platform administrator in the account-wide infrastructure stack (conventionally named `<OrgPrefix>-Atlantis-Account-Wide-Infra`). See:

- [Account-wide infrastructure README](https://github.com/63Klabs/atlantis-sam-templates/blob/main/docs/templates/v2/account/account-wide-infrastructure-README.md) (atlantis-sam-templates)
- [Account-wide set-up guide](https://github.com/63Klabs/atlantis-platform-admin/blob/main/account-wide-set-up/README.md) (atlantis-platform-admin)

If the stack is not deployed in the account, ask the platform administrator to deploy it. Do not deploy a copy of the policy.

### Find the policy ARN

Copy the ARN from one of the lookups below rather than building it by hand, because the administrator's `RolePath` is part of the ARN. All three commands are read-only.

1. Read the `CodeBuildCrudPolicyArn` output of the account-wide infrastructure stack:

   ```bash
   aws cloudformation describe-stacks \
     --stack-name <OrgPrefix>-Atlantis-Account-Wide-Infra \
     --query "Stacks[0].Outputs[?OutputKey=='CodeBuildCrudPolicyArn'].OutputValue" \
     --output text
   ```

2. Read the stack export `<OrgPrefix>-ProjectPipeline-CodeBuildCrud-Arn`. This lookup does not require IAM read permissions:

   ```bash
   aws cloudformation list-exports \
     --query "Exports[?Name=='<OrgPrefix>-ProjectPipeline-CodeBuildCrud-Arn'].Value" \
     --output text
   ```

3. If `OrgPrefix` is not known, find the policy by its name suffix:

   ```bash
   aws iam list-policies \
     --scope Local \
     --query "Policies[?ends_with(PolicyName, '-ManagedPolicyForPipeline-CodeBuildCrud')].Arn" \
     --output text
   ```

### Attach the policy to each pipeline

Add the ARN to the `CloudFormationSvcRoleIncludeManagedPolicyArns` parameter of every pipeline that deploys this application. This includes every stage (for example test, beta, and prod) and, for cross-account set-ups, the receiving pipeline in each account. If the parameter already has values, append the ARN to the comma-delimited list.

Make the change with your organization's Atlantis SAM config scripts:

1. Update the pipeline configuration with `./cli/config.py pipeline ...`.
2. Deploy the update with `./cli/deploy.py pipeline ...`.

### Tag requirement (ABAC)

The policy grants CodeBuild project actions only when the `atlantis:ApplicationDeploymentId` tag on the CloudFormation service role equals the same tag on the CodeBuild project (value `<Prefix>-<ProjectId>-<StageId>`).

- The Atlantis SAM config scripts set the role's tag as a pipeline stack tag.
- `application-infrastructure/template-configuration.json` sets the project's tag.

Do not remove either tag.

### Recognizing a missing policy

If the policy is not attached, the first deployment fails with a denial for the CloudFormation service role. Either of the following errors may be reported first:

```text
User: arn:aws:sts::<AccountId>:assumed-role/<Prefix>-Worker-<ProjectId>-<StageId>-CloudFormationSvcRole/AWSCloudFormation
is not authorized to perform: logs:CreateLogGroup on resource:
arn:aws:logs:<Region>:<AccountId>:log-group:/aws/codebuild/<Prefix>-<ProjectId>-<StageId>-SchedContainer

User: arn:aws:sts::<AccountId>:assumed-role/<Prefix>-Worker-<ProjectId>-<StageId>-CloudFormationSvcRole/AWSCloudFormation
is not authorized to perform: codebuild:CreateProject
```

If you see either error, ask the platform administrator to attach the policy to the pipeline as described above.

---

## Scheduled CodeBuild Compute Type and Image

The Scheduled CodeBuild (`SchedContainer`) defaults to:

- **Compute Type:** `BUILD_GENERAL1_SMALL`
- **Image:** `aws/codebuild/amazonlinux-x86_64-standard:5.0`

These values are hardcoded in `application-infrastructure/template.yml` under the `SchedContainer` resource's `Environment` section.

To change them, edit the `ComputeType` and `Image` properties in the `SchedContainer` Environment block:

```yaml
Environment:
  ComputeType: BUILD_GENERAL1_MEDIUM   # change here
  Image: aws/codebuild/amazonlinux-x86_64-standard:5.0  # change here
  Type: LINUX_CONTAINER
```

Available compute types (each step up increases cost):

| Compute Type | vCPUs | Memory |
|---|---|---|
| `BUILD_GENERAL1_SMALL` | 3 | 3 GB |
| `BUILD_GENERAL1_MEDIUM` | 7 | 15 GB |
| `BUILD_GENERAL1_LARGE` | 15 | 145 GB |
| `BUILD_GENERAL1_2XLARGE` | 72 | 145 GB |

Larger compute types cost more per build minute. Choose the smallest size that meets your workload requirements.

## CodeBuild Timeout

The `CodeBuildTimeoutInMinutes` parameter controls how long the Scheduled CodeBuild can run before it times out.

- **Default:** 10 minutes
- **Range:** 5–480 minutes

This is set during deployment via the `CodeBuildTimeoutInMinutes` CloudFormation parameter. You can override it in the pipeline's parameter overrides or in `template-configuration.json`.

## Runtime Environment Settings

### Pipeline CodeBuild

The Pipeline CodeBuild handles CI/CD build and deploy phases:

- **Buildspec:** `application-infrastructure/buildspec.yml`
- **Scripts:** `application-infrastructure/build-scripts/`
- **Purpose:** SAM package, S3 copy of `commands.yml` and `scripts/`, and CloudFormation deployment
- **Available runtimes:** Python, Node.js, AWS CLI (pre-installed in the CodeBuild image)
- **Configuration:** Compute type and image for the Pipeline CodeBuild are configured in the pipeline template (`template-pipeline.yml`), not in this repository. Contact your platform engineer to adjust pipeline CodeBuild settings.

### Scheduled CodeBuild

The Scheduled CodeBuild runs recurring workloads on a schedule:

- **Buildspec:** `commands.yml` (copied to S3 by the pipeline, read from `S3StaticHostBucket` at runtime)
- **Scripts:** `src/scripts/` (copied to S3 by the pipeline)
- **Trigger:** EventBridge Scheduler (cron or rate expression)
- **Compute Type:** `BUILD_GENERAL1_SMALL` (hardcoded in `template.yml`)
- **Image:** `aws/codebuild/amazonlinux-x86_64-standard:5.0` (hardcoded in `template.yml`)
- **Available runtimes:** Python, Node.js, AWS CLI (pre-installed in the CodeBuild image)
- **Configuration:** Compute type and image are configured directly in `application-infrastructure/template.yml` under the `SchedContainer` resource (see above).
