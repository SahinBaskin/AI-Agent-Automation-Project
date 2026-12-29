# Configuration Guide

This document explains how to configure the API credentials and integrations required by the AI Agent Automation Project.

## 1. Google Gemini API

Google Gemini is used as the language model in both workflows.

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Create an API key.
4. Open n8n.
5. Go to Credentials and create a Google Gemini API credential.
6. Enter your API key and save the credential.
7. Select this credential in the Google Gemini Chat Model nodes.

## 2. Tavily API

Tavily is used to search the web and extract information from web pages.

1. Visit [Tavily](https://tavily.com/).
2. Create an account.
3. Obtain your API key from the dashboard.
4. In n8n, create the required Tavily credentials.
5. Enter your API key.
6. Save the credential and select it in the Tavily Search and Tavily Extract nodes.

## 3. Gmail Integration

Gmail is used to send the generated research reports and job tracking reports.

1. Open Google Cloud Console.
2. Create or select a Google Cloud project.
3. Configure the OAuth consent screen.
4. Enable the Gmail API.
5. Create OAuth 2.0 credentials.
6. Configure the authorized redirect URI shown in the n8n Gmail credential setup.
7. In n8n, create a Gmail OAuth2 credential.
8. Complete the Google authorization process and save the credential.

## 4. Workflow Configuration

After configuring the credentials:

- Import the relevant JSON workflow into n8n.
- Assign the correct credentials to each node.
- Check the email recipient settings.
- Review the schedule trigger settings.
- Execute a manual test before activating the workflow.

## 5. Security Notes

- Never publish API keys or OAuth client secrets on GitHub.
- Do not share credential values in screenshots or documentation.
- Each user should create and configure their own API credentials.
- Keep credentials stored securely in n8n.

## 6. Important Note

The workflows may require minor adjustments depending on the n8n version and the API credential configuration.

Always test the workflows before enabling scheduled execution.
