# Privacy Policy — SumaTube

_Last updated: 4 May 2026_

This privacy policy applies to the **SumaTube** mobile application ("the App") developed by Francisco Jesús Latorre García ("we", "us", "the developer"). It explains what information the App handles, how, and why.

By using SumaTube you agree to the practices described below. If you do not agree, please do not install or use the App.

---

## 1. What SumaTube does

SumaTube generates AI summaries of public YouTube videos. You provide a YouTube URL (via the Android share sheet or the Quick Settings tile) and a prompt; the App sends both to Google's Gemini API and displays the response inside the App. Generated summaries are stored locally on your device for later viewing in a History tab.

## 2. Data we handle

### 2.1 Information you provide

- **Gemini API key.** You paste a Google Gemini API key that you obtain yourself from [aistudio.google.com](https://aistudio.google.com/apikey). The key is stored **only on your device** using Android's encrypted DataStore. It is never transmitted to us. The App uses it solely to authenticate requests to Google's Gemini API.
- **Custom prompt text.** Stored locally and sent to Google as part of each summarization request.

### 2.2 Information transmitted to third parties

When you trigger a summarization, the following is sent to Google's Gemini API:
- The YouTube video URL you shared.
- Your custom prompt text.
- Your Gemini API key (as authentication header).

When the App displays a video title in the history list, it queries YouTube's public **oEmbed** endpoint (`https://www.youtube.com/oembed`) with the video URL. No API key or personal identifier is sent.

### 2.3 Information stored locally only

- Your Gemini API key (DataStore).
- Your custom prompt (DataStore).
- A history of generated summaries: video URL, video ID, video title, summary text, and timestamp (DataStore JSON).

This data lives only on your device. We have no servers, no accounts, and no remote storage of your content.

### 2.4 Advertising (Google AdMob)

The App displays banner ads served by **Google AdMob**. AdMob may collect device identifiers, approximate location (derived from IP), and ad-interaction events for the purposes of serving and measuring ads. AdMob's behaviour is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and the [AdMob & AdSense data disclosure](https://support.google.com/admob/answer/6128543).

We do not receive personal data from AdMob — only aggregated revenue reports.

## 3. How your data is used

| Data | Used for | Recipient |
|---|---|---|
| YouTube URL + prompt | Generating the summary | Google (Gemini API) |
| API key | Authenticating the Gemini request | Google (Gemini API) |
| YouTube URL (oEmbed) | Fetching the public video title | YouTube / Google |
| Local history | Showing your past summaries inside the App | Stored on device only |
| Ad identifiers | Serving and measuring banner ads | Google (AdMob) |

We do **not**:
- Run analytics or tracking SDKs.
- Sell or share data with third parties beyond what is described above.
- Maintain user accounts or profiles.

## 4. Third-party services and their policies

- **Google Gemini API** — [Google APIs Terms of Service](https://developers.google.com/terms) · [Generative AI Additional Terms](https://policies.google.com/terms/generative-ai)
- **YouTube oEmbed** — [Google Privacy Policy](https://policies.google.com/privacy)
- **Google AdMob** — [Google Privacy Policy](https://policies.google.com/privacy) · [How Google uses information](https://policies.google.com/technologies/partner-sites)

Note that Google may use prompts and content sent to the Gemini API to improve its services, depending on the API tier you use. Review Google's terms for the exact policy applicable to your API key tier (free vs paid).

## 5. Children

The App is **not directed at children under 13** (or the equivalent minimum age in your jurisdiction). Anyone under that age should not use SumaTube. We do not knowingly collect data from minors.

## 6. Your rights (GDPR / similar laws)

Because all your data lives on your device, you exercise these rights directly within the App:

- **Access / Portability.** Your summaries are stored locally; you can copy or share any of them via the App's Share button.
- **Deletion.** You can:
  - Delete an individual summary from the History tab.
  - Tap **Clear all** in the History tab to erase the full history.
  - Replace or remove your API key from Settings.
  - Uninstall the App, which deletes all locally stored data.

For data sent to Google (Gemini API, AdMob), exercise your rights through Google's privacy controls at [myaccount.google.com](https://myaccount.google.com) or the relevant product's privacy form.

## 7. Data retention

Local data is retained until you delete it or uninstall the App. Data sent to Google is retained according to Google's own policies for the Gemini API and AdMob.

## 8. Security

Your API key and history are stored using Android's standard DataStore. We do not transmit this data to any server we control. Network requests to Google's Gemini API and YouTube oEmbed use HTTPS.

You are responsible for keeping your device secure and for protecting your Gemini API key. If you suspect your key has been compromised, revoke it at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and paste a new one.

## 9. Changes to this policy

We may update this policy as the App evolves. The "Last updated" date at the top reflects the latest revision. Material changes will be highlighted in the App's release notes.

## 10. Contact

For questions about this policy or to exercise data rights:

**Email:** franlatorregarcia@gmail.com
