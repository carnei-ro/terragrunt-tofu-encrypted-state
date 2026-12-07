# Terragrunt + Tofu + Encrypted TF States + GitLab Remote State Backend

This repository is a demonstration of how to use Terragrunt with Tofu to manage encrypted Terraform states in GitLab.

Tested with `tofu` 1.9.0 and `terragrunt` 0.72.5.

## Prerequisites

- GitLab Repo & Personal Access Token: You will need a GitLab repository to store your Terraform states. You will also need a personal access token to authenticate with GitLab. Edit the `root.hcl` file changing the **gitlab_username** and **gitlab_project_id** variables to match your GitLab username and project ID respectively. Export your personal access token as an environment variable `GITLAB_TOKEN`.
- Passphrase: You will need a passphrase to encrypt your Terraform states. Export your passphrase as an environment variable `TOFU_STATE_ENCRYPTION_PASSPHRASE`. You can generate a passphrase using the following command: `LC_ALL=C tr -dc 'A-Za-z0-9*#@' < /dev/urandom | head -c 32`. **BE CAREFUL: DO NOT LOSE YOUR PASSPHRASE. YOU WILL NOT BE ABLE TO DECRYPT YOUR TERRAFORM STATES WITHOUT IT.**

## Environment variables

| Variable                           | Required | Purpose                                                                 |
|------------------------------------|----------|-------------------------------------------------------------------------|
| `GITLAB_TOKEN`                     | yes      | GitLab personal access token: state backend and CI/CD variable lookups  |
| `TOFU_STATE_ENCRYPTION_PASSPHRASE` | yes      | Passphrase for state and plan encryption (at least 16 characters)       |
| `TERRAGRUNT_LOG_FORMAT`            | no       | Set to `bare` for the old log format                                    |
| `TERRAGRUNT_FORWARD_TF_STDOUT`     | no       | Set to `true` to print `tofu` output unprefixed                         |

### Generate the passphrase (once)

```bash
LC_ALL=C tr -dc 'A-Za-z0-9*#@' < /dev/urandom | head -c 32; echo
```

Store the result in a password manager. Run this once per project, not once per shell: a new passphrase cannot decrypt state written with the old one.

### Option 1: type them into the current shell

Nothing lands in the shell history or in a file. Works in `bash` and `zsh`:

```bash
printf 'GitLab token: ' && read -rs GITLAB_TOKEN && echo && export GITLAB_TOKEN
printf 'State passphrase: ' && read -rs TOFU_STATE_ENCRYPTION_PASSPHRASE && echo && export TOFU_STATE_ENCRYPTION_PASSPHRASE
```

### Option 2: a `.env` file

`.env` is already in `.gitignore`. This keeps the secrets in a file on your machine, so restrict its permissions:

```bash
cat > .env <<'EOF'
export GITLAB_TOKEN='glpat-xxxxxxxxxxxxxxxxxxxx'
export TOFU_STATE_ENCRYPTION_PASSPHRASE='replace-with-your-32-char-passphrase'

# Optional
export TERRAGRUNT_LOG_FORMAT='bare'
export TERRAGRUNT_FORWARD_TF_STDOUT='true'
EOF
chmod 600 .env
```

Then, in every new shell, from the repository root:

```bash
source .env
```

### Run

```bash
cd testing
terragrunt plan
```

### What Terragrunt passes to `tofu`

`terragrunt plan` needs only the two required variables. From them, `root.hcl` builds `TF_HTTP_PASSWORD` and `TF_ENCRYPTION` and passes them to `tofu` (see the next section). You do not have to run this yourself; it is the shell equivalent of what happens:

```bash
export TF_HTTP_PASSWORD="$GITLAB_TOKEN"
export TF_ENCRYPTION=$(cat <<EOF
key_provider "pbkdf2" "key" {
  passphrase = "${TOFU_STATE_ENCRYPTION_PASSPHRASE}"
}
EOF
)
terragrunt plan
```

## Secrets are not written to disk

Neither the GitLab token nor the passphrase appears in any generated file. `root.hcl` hands them to `tofu` as environment variables through a `terraform.extra_arguments` block:

| Variable           | Built from                         | Used by                                   |
|--------------------|------------------------------------|-------------------------------------------|
| `TF_HTTP_PASSWORD` | `GITLAB_TOKEN`                     | the `http` backend (state and locking)    |
| `TF_ENCRYPTION`    | `TOFU_STATE_ENCRYPTION_PASSPHRASE` | the `pbkdf2` key provider for state/plans |

`TF_ENCRYPTION` holds only the key provider:

```hcl
key_provider "pbkdf2" "key" {
  passphrase = "<your passphrase>"
}
```

The rest of the encryption config (method, `state` and `plan` with `enforced = true`) is still generated into `_encryption.tofu` and refers to `key_provider.pbkdf2.key`. If `TF_ENCRYPTION` is missing, `tofu` fails with `Reference to undeclared key provider` instead of writing plaintext state.

Things to know:

- You still export only `GITLAB_TOKEN` and `TOFU_STATE_ENCRYPTION_PASSPHRASE`; Terragrunt builds the two variables above.
- `terragrunt render` prints the `env_vars` values, including the passphrase and the token. Do not run it where the output is logged.
- The variables are set only for the `tofu` commands listed in `extra_arguments "secrets_from_env"` in `root.hcl`. Add a command to that list if it fails with `undeclared key provider`.
- To run `tofu` directly inside a unit, export `TF_ENCRYPTION` and `TF_HTTP_PASSWORD` yourself.
- A passphrase containing `${` or `%{` would be read as an HCL template. The generator command above cannot produce those.
- State encrypted before this change stays readable: the key provider name and settings are the same.
- `_backend.tofu` and `_encryption.tofu` files generated before this change still contain the token and the passphrase until the next `terragrunt` run overwrites them.

## Optional Flags

To keep the log as it used to be, set the environment variables:

- TERRAGRUNT_LOG_FORMAT="bare"
- TERRAGRUNT_FORWARD_TF_STDOUT="true"
