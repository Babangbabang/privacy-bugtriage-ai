# BugTriage AI for Jira

**Code-aware, on-demand AI bug triage directly inside your Jira issue panel.**

BugTriage AI helps engineering and support teams investigate Jira bugs faster by combining issue details with live source code context from **GitHub**, **GitLab**, or **Bitbucket** and optional reference pages from **Confluence**. Powered by your own AI API key (**BYOK**), it delivers structured severity ratings, root-cause diagnostics, concrete code fix snippets, and one-click Confluence reporting.

---

## Key Features

* **On-Demand Bug Analysis:** Trigger AI triage manually from any Jira issue panel without slowing down your workflow or running unwanted background jobs.
* **Multi-Git Repository Support:** Connect public or private repositories from **GitHub**, **GitLab**, or **Bitbucket** using read-only personal or repository access tokens.
* **Bring Your Own Key (BYOK):** Use your own API key and select custom models from **Google Gemini**, **OpenRouter**, or **Groq** with zero third-party AI markup.
* **Confluence Context & Reporting:** Optionally reference a Confluence page during analysis and publish completed triage reports directly to a chosen Confluence Space with one click.
* **Native Atlassian Forge Security:** Runs on Atlassian Forge infrastructure with encrypted per-instance storage (`kvs`) and strict domain allowlisting.

---

## Prerequisites

Before configuring **BugTriage AI**, ensure you have:

1. **Jira Cloud** access with permissions to view issues and install Marketplace apps.
2. **A Read-Only Git Access Token** (for private repositories or higher API rate limits):
   * **GitHub:** Personal Access Token (Fine-grained or Classic) with `Contents: Read-only` (or `repo` read scope).
   * **GitLab:** Personal or Project Access Token with `read_api` and `read_repository` scopes.
   * **Bitbucket:** Repository or Workspace Access Token with `Repositories: Read` permission.
3. **An AI Provider API Key** from one of the supported providers:
   * [Google AI Studio (Gemini)](https://aistudio.google.com/)
   * [OpenRouter](https://openrouter.ai/)
   * [Groq Console](https://console.groq.com/)
4. *(Optional)* **Confluence Cloud** access if you plan to include reference pages or export triage reports to a Confluence Space.

---

## Getting Started

### 1. Open BugTriage AI in Jira
1. Navigate to any bug or technical issue in your **Jira Cloud** project.
2. Locate the **BugTriage AI** panel in the issue view.

### 2. Configure Git & AI Provider Settings
Open the **Configuration / Settings** section inside the panel and fill in your connection details:

* **Git Provider:** Select `GitHub`, `GitLab`, or `Bitbucket`.
* **Repository URL / Slug:** Enter your repository identifier (e.g., `owner/repo-name` or full repository URL).
* **Branch (Optional):** Specify the target branch to inspect (defaults to `main` or `master` if left blank).
* **Git Access Token:** Paste your read-only access token.
* **AI Provider:** Choose `Google Gemini`, `OpenRouter`, or `Groq`.
* **AI API Key:** Paste your provider API key.
* **AI Model:** Select or enter the model ID you wish to use (e.g., `gemini-2.5-flash`, `llama-3.3-70b-versatile`, or an OpenRouter model slug).
* Click **Save Configuration**.

---

## How to Use

### Running an On-Demand Bug Analysis
1. Open the Jira issue you want to investigate.
2. *(Optional)* Provide a **Confluence Reference Page URL or ID** if there is an architecture doc, API spec, or runbook relevant to the bug.
3. Click **Analyze Bug with AI**.
4. BugTriage AI will asynchronously inspect the issue summary/description, relevant repository files, and optional Confluence reference content.
5. Review the structured output in the panel:
   * **Severity & Impact Assessment**
   * **Root-Cause Diagnosis & Affected Files**
   * **Targeted Code Fix Recommendations & Snippets**
   * **Verification & Testing Checks**

### Exporting Reports to Confluence
1. Once an analysis is complete, scroll to the **Export to Confluence** section at the bottom of the report.
2. Select your target **Confluence Space** (and optional parent page).
3. Click **Export to Confluence** to generate a formatted documentation page linked back to your Jira issue.

---

## Security & Data Privacy

* **Atlassian Forge Architecture:** All backend processing runs inside Atlassian's managed Forge runtime (`nodejs22.x`).
* **Encrypted Storage:** API keys and Git tokens are stored securely within your Jira instance's isolated Forge Key-Value Store (`kvs`) and are never logged or exposed in client-side responses.
* **Strict Egress Allowlist:** Outbound network requests are strictly limited to authorized Git providers (`api.github.com`, `gitlab.com`, `api.bitbucket.org`) and configured AI inference endpoints (`generativelanguage.googleapis.com`, `openrouter.ai`, `api.groq.com`).
* **User-Initiated Execution:** Code inspection and Confluence page creation occur strictly when triggered manually by a user.

---

## Troubleshooting

| Issue | Possible Cause | Resolution |
| :--- | :--- | :--- |
| **Git Repository Not Found / 401 Unauthorized** | Invalid token, expired token, or missing read scope. | Verify the repository path (`owner/repo`) and regenerate a read-only token with repository read access. |
| **AI Analysis Timeout or Rate Limit** | Large repository context or free-tier API rate limit reached. | Switch to a faster model (e.g., `gemini-2.5-flash` or Groq), verify API quota, and retry the analysis. |
| **Confluence Export Failed** | Missing Confluence permissions or invalid Space selection. | Ensure your Atlassian account has permission to create pages in the selected Confluence Space. |

---

## Support & Legal

* **Support & Bug Reports:** Contact us via the **Support** tab on the Atlassian Marketplace listing or open an issue in our support portal.
* **Privacy Policy:** View our [Privacy Policy](./privacy.md) for full details on data handling.
* **Terms of Use:** View our [Terms of Service](./TERMS.md) for licensing and usage terms.