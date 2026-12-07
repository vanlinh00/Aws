# Local Testing & AWS Configuration Guide

## Running Locally for Quick Testing
Having a local `C:\Users\linhnv03\.aws` directory is convenient because you won't have to re-enter your keys every time you run your code. Alternatively, you can use environment variables or JVM arguments if you want to isolate configurations per run.

![Local .aws directory files](Images/aws-folder-list.png)

![Local .aws directory overview](Images/aws-folder-icons.png)

## Configuration Comparison

| Criteria | `config` File | `credentials` File |
| :--- | :--- | :--- |
| **Main Content** | `region`, `output`, `role_arn`, `timeout`, `retry`, etc. | `aws_access_key_id`, `aws_secret_access_key`, `aws_session_token` |
| **Sensitivity Level** | Low (does not contain direct access keys) | High (contains AWS account authentication keys) |
| **Profile Naming** | `[profile profile-name]` (except `[default]`) | `[profile-name]` (without the `profile` prefix) |
| **Default Location** | `~/.aws/config` (or `%USERPROFILE%\.aws\config`) | `~/.aws/credentials` (or `%USERPROFILE%\.aws\credentials`) |

### `config` File Example
![AWS config file example](Images/aws-config.png)

### `credentials` File Example
![AWS credentials file example](Images/aws-credentials.png)

## Verifying Your Account
To check which AWS account and identity are currently active, run:

```bash
aws sts get-caller-identity
```

![aws sts get-caller-identity output](Images/aws-sts-identity.png)