# GitHub + MCP (Codex-Style) Setup Guide

This repository contains a step-by-step guide for setting up a Codex-style client with the GitHub MCP server. It shows how to connect your assistant to GitHub so you can create issues, open pull requests, review code, and manage repositories via MCP.

---

## Prerequisites

Make sure you have the following tools installed:

| Tool           | macOS/Linux Command                                                              | Windows Notes                 |
| -------------- | --------------------------------------------------------------------------------- | ----------------------------- |
| Homebrew       | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Optional but recommended      |
| Node.js        | `brew install node`                                                               | Use Node.js installer or nvm  |
| Git            | `brew install git`                                                                | Install Git for Windows       |
| GitHub CLI     | `brew install gh`                                                                 | See cli.github.com            |
| jq (optional)  | `brew install jq`                                                                 | Optional for pretty JSON      |

Note for Windows: Use WSL (Ubuntu) or Git Bash for best results. Replace `pbcopy` with `clip.exe` where applicable.

---

## 1. Authenticate with GitHub CLI (optional)

```bash
gh auth login
# Choose: GitHub.com → SSH → Login with a web browser
gh auth status
```

SSH key upload is optional unless you plan to push via SSH.

---

## 2. Create a GitHub Token (correct permissions)

Recommended: Fine-grained Personal Access Token

1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
2. Resource owner: Your account
3. Repository access: All repositories (or a specific repo)
4. Repository permissions (minimum):
   - Contents: Read & Write
   - Issues: Read & Write
   - Pull requests: Read & Write
   - Metadata: Read
5. Generate and copy your token

Alternative: Use a classic token with the `repo` scope.

Never share your token or commit it to GitHub.

---

## 3. Export your token

```bash
# Paste your token between the quotes
export GITHUB_PERSONAL_ACCESS_TOKEN="PASTE_YOUR_TOKEN_HERE"

# Persist it in future sessions (zsh example)
echo 'export GITHUB_PERSONAL_ACCESS_TOKEN="'$GITHUB_PERSONAL_ACCESS_TOKEN'"' >> ~/.zshrc

# Reload your shell
exec zsh

# Verify (redacted output)
printenv | grep -i GITHUB_PERSONAL_ACCESS_TOKEN | sed 's/=.*/=[REDACTED]/'
```

---

## 4. Install the GitHub MCP server

```bash
# Install globally
npm install -g @modelcontextprotocol/server-github

# Optional: MCP Inspector for debugging
npx -y @modelcontextprotocol/inspector npx -y @modelcontextprotocol/server-github
```

---

## 5. Configure Codex (or similar MCP client)

Open your Codex config and add the server:

```bash
nano ~/.codex/config.toml
```

Example config:

```toml
# ~/.codex/config.toml

projects = { "~" = { trust_level = "trusted" } }

[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
# Optional (only on your own machine):
# env = { GITHUB_PERSONAL_ACCESS_TOKEN = "your_token_here" }
```

Save and exit, then reload your shell:

```bash
exec zsh
```

---

## 6. Verify the setup

Replace OWNER and REPO below:

```bash
OWNER="your_github_username"
REPO="your_repo_name"

# Check repo info
curl -s -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  "https://api.github.com/repos/$OWNER/$REPO" | jq '.full_name,.private'

# Create and close a test issue
curl -s -X POST \
  -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/$OWNER/$REPO/issues" \
  -d '{"title":"MCP test issue","body":"This is a test"}' \
  | tee /tmp/mcp_issue.json | jq '.number,.html_url'

ISSUE_NUM=$(jq -r '.number' /tmp/mcp_issue.json)
curl -s -X PATCH \
  -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/$OWNER/$REPO/issues/$ISSUE_NUM" \
  -d '{"state":"closed"}' | jq '.state'
```

---

## 7. Using the integration

Once configured, your Codex-style assistant can:
- Read repository files
- Perform code reviews
- Create and close issues
- Open pull requests

Example prompts:
- "List open pull requests in OWNER/REPO."
- "Review the main branch README and suggest improvements."
- "Create a 'docs/setup' branch and open a PR with setup changes."

---

## Troubleshooting

Server not found

```bash
npm ls -g --depth=0 | grep server-github || npm install -g @modelcontextprotocol/server-github
```

401/403 errors
- Ensure token permissions are correct.
- Make sure the token matches repo visibility (public/private).

Command not found

```bash
brew install node
exec zsh
```

---

## Need help?

If you get stuck, open an issue in this repo with:
- Your OS, shell, and MCP client name
- The command you ran and the full error output (redact tokens)
- What you already tried from the troubleshooting section

Happy to help you resolve it.

---

## Attribution

Created by Mark Velasquez
Educator • Developer • Founder of Vector Square Coding
Email: vectorsquarecoding@gmail.com
Website: https://vectorsquare.vercel.app/

This guide is free to use, modify, and share for educational purposes. Please credit the original author if you share it publicly.

## 🚀 Prerequisites

Make sure you have the following tools installed:

| Tool             | macOS/Linux Command                     | Windows Notes |
| ---------------- | --------------------------------------- | ------------- |
| **Homebrew**     | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` | Optional but recommended |
| **Node.js**      | `brew install node`                     | Use [Node.js installer](https://nodejs.org/) or `nvm` |
| **Git**          | `brew install git`                      | Install via Git for Windows |
| **GitHub CLI**   | `brew install gh`                        | Download from [cli.github.com](https://cli.github.com/) |
| **jq**           | `brew install jq`                        | Optional, for prettier JSON output |

> **Windows Users:** Use **WSL (Ubuntu)** or **Git Bash** for best results. Replace `pbcopy` with `clip.exe`.

---

## 1️⃣ Authenticate with GitHub CLI (Optional)

```bash
gh auth login
# Choose: GitHub.com → SSH → Login with a web browser
gh auth status

SSH key upload is optional — you can skip it unless you plan to push via SSH.

⸻

2️⃣ Create a GitHub Token (Correct Permissions)

Recommended: Fine-grained Personal Access Token
	1.	Go to: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
	2.	Resource owner: Your account
	3.	Repository access: All repositories (or just the one you’ll test with)
	4.	Repository permissions (minimum):
	•	Contents: Read & Write
	•	Issues: Read & Write
	•	Pull requests: Read & Write
	•	Metadata: Read
	5.	Generate and copy your token.

Alternative: Use a classic token with the repo scope.

⚠ Never share your token or commit it to GitHub.

⸻

3️⃣ Export Your Token

# Paste your token between the quotes
export GITHUB_PERSONAL_ACCESS_TOKEN="PASTE_YOUR_TOKEN_HERE"

# Persist it in future sessions
echo 'export GITHUB_PERSONAL_ACCESS_TOKEN="'$GITHUB_PERSONAL_ACCESS_TOKEN'"' >> ~/.zshrc

# Reload your shell
exec zsh

# Check it's set (redacted output)
printenv | grep -i GITHUB_PERSONAL_ACCESS_TOKEN | sed 's/=.*/=[REDACTED]/'


⸻

4️⃣ Install the GitHub MCP Server

# Install globally
npm install -g @modelcontextprotocol/server-github

# Optional: MCP Inspector for debugging
npx -y @modelcontextprotocol/inspector npx -y @modelcontextprotocol/server-github


⸻

5️⃣ Configure Codex (or Similar MCP Client)

Open your Codex config:

nano ~/.codex/config.toml

Paste the following block:

# ~/.codex/config.toml

projects = { "~" = { trust_level = "trusted" } }

[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]

# Optional: Hard-code token here (only on your own machine!)
# env = { GITHUB_PERSONAL_ACCESS_TOKEN = "your_token_here" }

Save and exit (Ctrl+O, Enter, Ctrl+X), then:

exec zsh


⸻

6️⃣ Verify the Setup

Replace OWNER and REPO:

OWNER="your_github_username"
REPO="your_repo_name"

# Check repo info
curl -s -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  "https://api.github.com/repos/$OWNER/$REPO" | jq '.full_name,.private'

# Create and close a test issue
curl -s -X POST \
  -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/$OWNER/$REPO/issues" \
  -d '{"title":"MCP test issue","body":"This is a test"}' \
  | tee /tmp/mcp_issue.json | jq '.number,.html_url'

ISSUE_NUM=$(jq -r '.number' /tmp/mcp_issue.json)
curl -s -X PATCH \
  -H "Authorization: Bearer $GITHUB_PERSONAL_ACCESS_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/$OWNER/$REPO/issues/$ISSUE_NUM" \
  -d '{"state":"closed"}' | jq '.state'


⸻

7️⃣ Using the Integration

Once configured, your Codex-style assistant can:
	•	Read repository files
	•	Perform code reviews
	•	Create and close issues
	•	Open pull requests

Example commands for your assistant:

“List open pull requests in OWNER/REPO.”
“Review the main branch README and suggest improvements.”
“Create a ‘docs/setup’ branch and open a PR with setup changes.”


⸻

🛠 Troubleshooting

Server not found

npm ls -g --depth=0 | grep server-github || npm install -g @modelcontextprotocol/server-github

401/403 Errors
	•	Ensure token permissions are correct.
	•	Make sure token matches repo visibility (public/private).

Command not found

brew install node
exec zsh


⸻

📬 Need Help?

If you get stuck, open an issue in this repo with:
	•	Your OS, shell, and MCP client name
	•	The command you ran and the full error output (redact tokens)
	•	What you already tried from the troubleshooting section

I’ll be more than happy to help you resolve it. 🙌

⸻

✍ Attribution

Created by Mark Velasquez
Educator • Developer • Founder of Vector Square Coding
📧 Email: vectorsquarecoding@gmail.com
🌐 Website: https://vectorsquare.vercel.app/

This guide is free to use, modify, and share for educational purposes.
If you share it publicly, please credit the original author.

⸻


---

Do you want me to now **commit & push this README.md into your `gitlab-workflow-starter` repo** so your students can access it right away? That way, they can just clone and start following it.
