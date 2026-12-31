# Privacy Policy for Sillious

**Last Updated:** December 31, 2026

This Privacy Policy explains how **Sillious** ("the Bot") collects, processes, and protects your data when you use the Bot on Discord. We take data protection seriously and process personal data in accordance with the European General Data Protection Regulation (**GDPR**).

---

## 1. Data Controller
The person responsible for data processing under the GDPR is:

* **Name:** Kjell Thürling
* **Email:** kjellcookie@gmail.com

## 2. What Data We Collect & Why
Sillious follows the principle of data minimisation and only processes data required to execute commands and maintain stability:

* **Discord User Identifiers & Profile Data:** When you interact with the Bot (or target another user with a social command like `/hug` or `/quote`), we process your **Discord User ID**, **Username**, and **Avatar URL (Profile Picture)**.
* **Command Inputs & Message Content:**
  * For `/aidetect`, `/convert`, `/quote`, `/since`, and `/echo`, the text, files, or message references you submit are processed transiently to generate the command output.
  * For `/bookmark`, the Bot reads the selected message content/attachments and forwards them directly to your Discord Direct Messages (DMs). **We do not store bookmarked messages in an external database.**
* **Technical & Error Logs:** To monitor stability, debug issues, and prevent abuse, the Bot logs technical events. These logs may contain Discord User IDs, Usernames, timestamps, executed command names, and error stack traces.

## 3. Legal Basis for Processing (GDPR)
We process your data based on:

* **Art. 6(1)(b) GDPR (Performance of a Contract):** Processing User IDs, usernames, avatars, and command inputs is strictly necessary to execute the commands you actively request.
* **Art. 6(1)(f) GDPR (Legitimate Interests):** Maintaining error logs and network security is necessary to ensure the technical stability, debugging, and security of the Bot.

## 4. Hosting, Infrastructure & Data Retention
* **Server Location:** Sillious is self-hosted on a private server located in **Germany (EU)**.
* **Network Routing (Cloudflare):** Communication between Discord and our self-hosted server is routed through a **Cloudflare Tunnel** (provided by Cloudflare, Inc., USA). Cloudflare acts as a technical processor to secure and route network traffic. Transfers to the US are safeguarded under the EU-US Data Privacy Framework.
* **Retention Period:**
  * Command inputs (like texts for `/aidetect` or messages for `/bookmark`) are processed in memory and discarded immediately after execution.
  * Technical error logs are stored on our server in Germany for debugging and troubleshooting purposes until manually reviewed and purged by the administrator.

## 5. Third-Party Services & APIs
To provide specific features, Sillious transmits limited data to external APIs when you trigger the corresponding command. Each provider processes data under their own privacy policy:

| Command(s) | Third-Party Service | Data Transmitted | Purpose |
| :--- | :--- | :--- | :--- |
| `/aidetect` *(Restricted Access)* | **Sightengine** (`sightengine.com`) | Submitted media/image URL| AI-generated content detection |
| `/quote` | **Typefully Worker API** (`typefully.workers.dev`) | Message text, Author Username, Avatar URL | Generating a visual quote image |
| `/fox` | **RandomFox** (`randomfox.ca`) | API request (no user data sent) | Fetching random fox images |
| *All Commands* | **Cloudflare** (`cloudflare.com`) | Encrypted network traffic / metadata | Secure tunneling & DDoS protection |

*(Note: When new features or APIs are added, this table will be updated accordingly.)*

## 6. Your Rights Under the GDPR
Under the GDPR, you have the right to:

* **Access (Art. 15 GDPR):** Request information about any personal data we hold about you (e.g., in our logs).
* **Rectification & Erasure (Art. 16 & 17 GDPR):** Request correction or deletion of your data ("Right to be forgotten").
* **Restriction & Objection (Art. 18 & 21 GDPR):** Object to or restrict the processing of your data.
* **Lodge a Complaint (Art. 77 GDPR):** File a complaint with a supervisory authority (e.g., the data protection authority in your federal state in Germany).

To exercise any of these rights or request the deletion of your data from our logs, please contact us at **kjellcookie@gmail.com**.
