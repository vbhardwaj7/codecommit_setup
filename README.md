# AWS CodeCommit Setup Guide (Credential Helper Method)

Since you are using **Roles Anywhere**, the most secure way to access CodeCommit is via the **AWS CLI Credential Helper**. This method uses your certificate session to log you into Git automatically.

---

## Step 1: Set your Global Git Identity
Run these commands to ensure all your commits (on CodeCommit and GitHub) use your correct name and email.

```powershell
# Set your global identity
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

---

## Step 2: Configure Git to use the AWS Helper
Run these commands to tell Git to use the AWS CLI for logins and to disable the "Git Credential Manager" popup.

```powershell
# 1. Clear any existing global helpers (prevents the login popup)
git config --global --unset-all credential.helper

# 2. Set the AWS credential helper
git config --global credential.helper "!aws codecommit credential-helper $@"

# 3. Enable HttpPath
git config --global credential.UseHttpPath true
```

---

## Step 3: Clone the Repository
You can now clone any repository using the standard HTTPS URL. You will **not** be prompted for a username or password.

> [!NOTE]
> Standard Git commands cannot create a remote repository on AWS CodeCommit. Before cloning or pushing, the repository must be created first. You can create it in the AWS Web Console or via the AWS CLI:
> ```powershell
> aws codecommit create-repository --repository-name <repository-name>
> ```

```powershell
git clone https://git-codecommit.<region>.amazonaws.com/v1/repos/<repository-name>
```

---

## If popup comes for login
```
git config --system --unset credential.helper
```

## Using with GitHub
This setup **will not break** when you add GitHub later.
*   **GitHub**: Uses `github.com`. Git will see the domain and use your GitHub login.
*   **CodeCommit**: Uses `amazonaws.com`. Git will see the domain and use your AWS certificates.

---

## Troubleshooting
*   **Access Denied?**: Ensure your **RolesAnywhereAdminRole** has `AdministratorAccess` attached.
*   **Expired Session?**: If you get a 403 error, try the command again; the helper will refresh your session.
