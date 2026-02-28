# Privacy Policy for Easy Secruity Bot

Last Updated: February 28, 2026

Trust and transparency are essential for a security-focused Discord bot. This Privacy Policy explains how the Easy Secruity Bot collects, uses, and protects your information.

## 1. Information We Collect
To function correctly, the Scam Guard Bot processes the following data:
- **Server Configuration**: We store Server IDs, Channel IDs, and Role IDs provided via the `/setup` commands to know where to monitor and send alerts.
- **User Identifiers**: We process User IDs and User Tags of individuals who send messages in monitored channels to perform moderation actions (deleting messages, applying timeouts).
- **Message Content**: Our AI (Gemma3:27b) temporarily analyzes the text and images of messages sent in the configured "watch channel" to detect potential scams.

## 2. How We Use the Data
Data is used exclusively for the following purposes:
- **Scam Detection**: Analyzing messages to identify and remove phishing links, fraudulent offers, and malicious content.
- **Automated Moderation**: Taking action (timeouts and message deletion) against users identified as scammers.
- **Notifications**: Warning server administrators about detected threats.

## 3. Data Storage and Retention
- **Configuration Data**: Server settings are stored locally on the server hosting the bot (`guilds.json`).
- **Temporary Analysis**: Message content is processed in real-time by the local Gemma3:27b instance and is **not** permanently logged or stored by the bot after the analysis is complete.
- **Admin Logs**: Details of moderation actions (who was timed out and why) are sent to the configured admin channel within Discord's own infrastructure.

## 4. Data Sharing
We **never** sell, rent, or share any user data with third parties. All AI processing happens on our local infrastructure via Ollama.

## 5. User Rights
Users have the right to request the deletion of any stored configuration data related to their server. To request data removal or for any privacy-related questions, please contact the bot owner directly on Discord (desertlox).

## 6. Consent
By adding the Easy Secruity Bot to your server and configuring the watch channels, you consent to the processing of messages in those channels for the purpose of maintaining server security.
