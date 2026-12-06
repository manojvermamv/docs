# AWS EC2 Access and Hardening: Human Runbook + AI Agent Template

Use this template to review and harden an existing EC2 instance, establish AWS Systems Manager Session Manager access, and optionally support SSH or SCP over Session Manager. It works with an AI agent or as a manual runbook. The inventory in the source notes was marked stale, so fill this template using current AWS evidence.

## 1. Fill in the scope

| Field | Value |
| --- | --- |
| Change owner and approval reference | `<owner / ticket>` |
| Environment and workload | `<development / staging / production; purpose>` |
| AWS named profile | `<profile>` |
| Expected AWS account and Region | `<account-id>` / `<region>` |
| Approved instance IDs | `<instance-id>`; repeat this runbook for each target |
| OS and optional SSH username | `<distribution/version>` / `<verified-user>` |
| Required application ingress | `<ports, sources, and business reason>` |
| Access method | `Session Manager shell` / `SSH over Session Manager` |
| Maintenance window and fallback owner | `<window>` / `<person or team>` |

Do not add AWS keys, tokens, passwords, private SSH keys, or credential file contents to this guide or an agent prompt. Use approved AWS profiles and temporary credentials. Keep any SSH private key local; only deploy its public key.

## 2. Copy-ready AI agent prompt

> Use this runbook and only the account, Region, and instance IDs I have filled in above. Begin with read-only checks. Use the configured AWS MCP server when it can perform the checks in the approved AWS context; otherwise use the AWS CLI with explicit `--profile` and `--region`. Verify the AWS identity and target inventory before proceeding. Stop if the account, Region, or target differs from the requested scope.
>
> Report the instance state, attached instance profile, SSM managed-node status, and security-group settings. Identify shared security groups before proposing changes. Present current state, proposed changes, expected operational impact, validation steps, and rollback. Use the existing infrastructure-as-code workflow when it owns the resources.
>
> Ask for explicit approval before changing AWS or host state, opening an interactive session, or initiating login. The human completes browser authentication and MFA. Do not inspect or disclose credentials. Keep the current access path available until the replacement works from a fresh session. Do not run commands against all instances by default; verify each approved target separately.
>
> After an approved change, report what actually changed, test results, and unresolved blockers. Say when a check is unverified. Use the handoff table at the end.

## 3. Read-only preflight

1. Verify the AWS CLI and, if a local SSM connection is needed, the Session Manager plugin. Check `ssh -V` only if using SSH or SCP.
2. Use the organization's configured login method. For IAM Identity Center use `aws sso login --profile "<profile>"`. Where your organization has enabled local development sign-in, `aws login --profile "<profile>"` requires AWS CLI v2.32.0 or later. Sign in only if needed.
3. Run the following with your approved values. The examples are individual commands and work in PowerShell or common Unix shells.

```text
aws --version
session-manager-plugin
aws sts get-caller-identity --profile "<profile>" --region "<region>"
aws ec2 describe-instances --instance-ids "<instance-id>" --profile "<profile>" --region "<region>"
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=<instance-id>" --profile "<profile>" --region "<region>"
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=<security-group-id>" --profile "<profile>" --region "<region>"
```

Compare the caller's account to the scope table. Check whether SSM reports `PingStatus: Online`. If the instance has multiple security groups, review each one and confirm what else uses it. An empty SSM result is a diagnostic finding, not approval to change resources.

If using an agent toolkit, verify its installation and MCP configuration in the client you are actually using. First prove it can run a read-only check against the same identity and Region; a successful tool installation alone does not verify AWS access.

## 4. Establish Session Manager access

1. Confirm the instance has an approved way to reach the required Systems Manager endpoints over HTTPS, through permitted egress or VPC endpoints.
2. Check the SSM Agent using the installation method for the verified OS and AMI. Use AWS's platform instructions if installation or repair is required.
3. Check the managed-node permissions. If your approved design uses an EC2 instance profile, use its supported EC2 trust relationship and scoped SSM permissions; `AmazonSSMManagedInstanceCore` is the common AWS-managed policy for that design. Review an existing instance profile before replacing it so the workload keeps its own permissions.
4. Confirm the human or agent principal is allowed to start the approved session type on the specific target. Instance permissions and caller permissions are separate.
5. After any approved changes, wait for `Online`, then open a fresh session and verify the expected host and OS user. Do not run workload updates as part of this access check.

```text
aws ssm start-session --target "<instance-id>" --profile "<profile>" --region "<region>"
```

If audit policy requires command transcripts, use an interactive Session Manager shell with the approved logging preferences. Session Manager does not capture session contents for SSH or port-forwarding sessions.

## 5. Optional SSH and SCP over Session Manager

Use this only if the workflow actually needs SSH keys, SCP, or SSH-specific tooling. The target needs a running SSH service, a permitted `AWS-StartSSHSession` document, and the approved public key for the verified OS user. Keep existing keys in place until their replacements have been tested. Verify the server's SSH host key through a trusted channel before accepting it.

Add the following block to `%USERPROFILE%\.ssh\config` on Windows or `~/.ssh/config` on macOS/Linux. Replace the placeholders, then add **only the proxy line for your operating system**.

```sshconfig
Host <alias>
    HostName <instance-id>
    User <verified-os-user>
    IdentityFile ~/.ssh/<private-key-filename>
    IdentitiesOnly yes
```

**Windows**

```sshconfig
    ProxyCommand C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NoProfile -Command "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p --profile <profile> --region <region>"
```

**macOS / Linux**

```sshconfig
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p' --profile '<profile>' --region '<region>'"
```

Restrict the private key's Unix permissions or Windows ACL to the owning user. Check the configuration with `ssh -G <alias>`, then connect with `ssh <alias>`. If SCP is required, test it with a non-sensitive file and an approved destination. A successful Session Manager shell does not by itself prove SSH authentication works.

## 6. Reduce inbound access and verify

- Review SSH, RDP, database, and administrative ports against the approved ingress list. Check both IPv4 and IPv6 rules, along with any rules inherited from other attached security groups.
- After the new access path is verified, remove only the approved unnecessary rules. SSH over Session Manager does not require inbound TCP 22. Where direct SSH is an approved fallback, use the narrow approved source, typically a verified `/32` for one IPv4 address. Do not widen it to a `/24` just to accommodate a changing home IP.
- Capture original rule details and a way to restore the specific approved rules. For infrastructure managed as code, use the reviewed change and revert workflow. Avoid replacing entire security groups or instance profiles as a shortcut.
- Open another fresh session after the change, confirm required application traffic still works, and record the evidence. If access fails, stop and use the agreed rollback or recovery path rather than removing more rules.

## 7. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Login expired or `AccessDenied` | Recheck named profile, AWS identity, target scope, and caller authorization. Refresh through the organization's approved sign-in flow if expired. |
| Target is missing or offline in SSM | Check Region, managed-node permissions, SSM Agent state, and connectivity to the required endpoints. |
| SSM shell works but SSH fails | Check `AWS-StartSSHSession` authorization, local Session Manager plugin, the SSH service, verified username, and the matching public key. |
| Proxy command fails locally | Check `ssh -G <alias>`, AWS CLI availability to the SSH process, profile spelling, and the OS-specific proxy command. |
| Access breaks after an ingress edit | Use the confirmed alternate access path and restore only the affected approved rule. Recheck shared groups before retrying. |

## 8. Handoff record

| Record | Result |
| --- | --- |
| Verified account, Region, and target | `<redacted evidence or ticket reference>` |
| Read-only findings | `<initial state and risks>` |
| Approved changes and owner | `<what changed, who approved, and when>` |
| Validation | `<fresh SSM session, optional SSH/SCP, application smoke checks>` |
| Rollback or fallback | `<tested path or remaining gap>` |
| Open questions | `<anything unverified and next owner>` |

### AWS references

- [Session Manager prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html)
- [Install the Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- [SSH through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
- [Sign in to AWS with the CLI](https://docs.aws.amazon.com/signin/latest/userguide/command-line-sign-in.html)
