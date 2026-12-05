# Privacy Policy for BugTriage AI

**Effective Date:** December 1, 2026  
**Last Updated:** December 1, 2026

## 1. Overview
**BugTriage AI** ("the App") is an Atlassian Forge application for Jira and Confluence that helps software teams diagnose bugs by analyzing Jira issue details, source code files from configured Git repositories, and Confluence documentation using user-configured AI models.

We are committed to protecting your privacy and handling your data transparently and securely. Your organization remains the data controller of all Jira, Confluence, and repository content processed by the App.

---

## 2. Data We Access and Process
To perform automated bug triage strictly on behalf of your Atlassian workspace, the App processes the following data:

* **Jira Issue Data:** Issue keys, summaries, descriptions, linked Confluence web links, project access permissions, and comments (for reading bug reports and posting automated triage analysis).
* **Confluence Data (Optional):** Numeric Space IDs, page titles, and page body content from linked Confluence pages or a user-configured Confluence Space, as well as creating new Confluence documentation pages when explicitly triggered by a user.
* **Source Code Repository Data:** Repository paths/HTTPS URLs, branch names, target file contents, and read-only Git access tokens for **GitHub**, **GitLab**, or **Bitbucket**, configured per Jira project.
* **AI Provider Configuration:** User-selected AI provider (**Google Gemini**, **OpenRouter**, **Groq**, or **Cerebras**), model names, and user-supplied API keys.

---

## 3. How Data Is Stored and Secured
* **Atlassian Forge Hosted Storage:** Project settings, cached triage reports, and job statuses are stored inside **Atlassian Forge Key-Value Store (`@forge/kvs`)**, isolated per Jira project (`projectKey`).
* **Encrypted Secret Storage:** Git access tokens and AI API keys are stored separately using **Atlassian Forge encrypted secret storage (`kvs.setSecret`)** rather than plaintext configuration objects.
* **No External Developer Database:** BugTriage AI does **not** operate external backend servers or third-party databases to collect, store, or sell your Jira issues, source code, or credentials.
* **Access & UI Protection:** Stored API keys and Git access tokens are never returned in plaintext to the browser UI after saving, can only be managed by authorized project users, and can be permanently deleted at any time from the Settings tab.

---

## 4. Third-Party Services & Data Sharing
Data is transmitted outside of Atlassian Cloud **only** to the supported external services explicitly configured by you in the App's Settings tab:

1. **Supported Git Hosting Providers:**
   * **GitHub** (`api.github.com`)
   * **GitLab** (`gitlab.com` / `*.gitlab.com`)
   * **Bitbucket** (`api.bitbucket.org`)  
   *(Used solely to verify repository connectivity and retrieve target source files.)*
2. **Supported AI Inference Providers:**
   * **Google Gemini** (`generativelanguage.googleapis.com`)
   * **OpenRouter** (`openrouter.ai`)
   * **Groq** (`api.groq.com`)
   * **Cerebras** (`api.cerebras.ai`)  
   *(Used solely to generate bug severity, root cause, and fix recommendations using your own API key.)*

Your use of those third-party Git and AI providers is governed by their respective terms of service and privacy policies.

---

## 5. Data Retention & Deletion
* Cached analysis results and project configurations remain in your Atlassian Forge storage while the App is installed on your site.
* You can delete stored AI API keys, Git tokens, or Confluence Space IDs at any time via the **Settings** tab inside the BugTriage AI panel.
* Uninstalling BugTriage AI from your Atlassian site revokes the App's access and purges associated Forge storage according to Atlassian's data retention lifecycle.

---

## 6. Children's Privacy
BugTriage AI is a developer productivity tool intended for professional and organizational use and is not directed at children under the age of 13.

---

## 7. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect new features or compliance requirements. Any updates will be posted to this repository with an updated "Last Updated" date.

---

## 8. Contact & Support
If you have questions about this Privacy Policy, data handling, or security practices, please reach out via:

* **Privacy & Support Repository:** https://gitlab.com/Babangbabang/privacy-bugtriage-ai
* **Issue Tracker:** https://gitlab.com/Babangbabang/privacy-bugtriage-ai/-/issues
* **Support Email:** calderionidas@outlook.com