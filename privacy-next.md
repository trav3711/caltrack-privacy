---
# Not published yet: Jekyll skips files with `published: false`.
# When version 1.5 (AI permission, manual macros and CalTrack Pro) is released, replace privacy.md's
# body with this one (keep privacy.md's front matter), fill in the Effective date and delete this file.
published: false
---

# CalTrack Privacy Policy

*Effective [DATE OF THE 1.5 RELEASE]*

CalTrack is a calorie and weight tracker for iPhone. This policy explains what information the app uses, where it goes, and how you can delete it. If you have questions, contact {% include contact-email.md %}.

## The short version

- Your food logs, weight logs and profile live on your iPhone.
- Calorie estimates and weekly summaries use an AI service (Claude, from Anthropic). CalTrack asks your permission before sending anything to it, only sends the food details needed for the answer, and doesn't keep them on its server. You can turn this off anytime.
- An account is optional. If you sign in with Apple, your food and weight logs are backed up to CalTrack's server so they sync across your devices.
- There are no ads, no analytics or tracking SDKs, and your data is never sold.
- You can delete your account and everything backed up to it from Settings at any time.
- CalTrack Pro is billed by Apple. CalTrack never sees your payment details; its server only checks with Apple whether your subscription is active.

## Information stored on your iPhone

CalTrack stores the following on your device:

- **Your profile:** sex, age, height, weight, activity level, weight goal and daily calorie goal. These are used to calculate your calorie target.
- **Food logs:** what you ate, calories, macros (protein, carbs, fat and sodium, whether estimated or entered by you), meal, the calorie breakdown, time logged, and any photo you attached.
- **Weight logs.**
- **Favorites** and **weekly summaries** you've generated.
- **Settings**, such as your units, reminder and weekly summary preferences, and whether you've allowed AI features.

This information stays on your iPhone unless you use the features described below. Deleting the app deletes it.

## Calorie estimates and weekly summaries

### Your permission

CalTrack sends nothing to the AI service until you allow it. The first time you tap **Estimate calories** or a weekly summary is about to be written, the app explains what will be sent and asks you to **Allow** or choose **Not now**. If you don't allow it, nothing is sent, and you can still log food by typing in calories yourself. You can turn AI features on or off at any time in **Settings → Privacy**, where you can also reread what's sent.

### What's sent

When you tap **Estimate calories**, CalTrack sends the food description you typed and, if you added one, the photo to CalTrack's server. The server forwards them to **Anthropic**, the AI company that makes Claude, which returns the estimated calories and macros.

When a **weekly summary** is created, CalTrack sends that week's food log to the same service: food names, calories, macros, meals, breakdowns and dates, along with your daily calorie goal and weight goal.

CalTrack's server passes this information through to produce the result and does not store it. Anthropic processes it to generate the response under its commercial terms and privacy policy: https://www.anthropic.com/legal/privacy. Your name, email, Apple account, weight entries, and photos you haven't attached to an estimate are not included in these requests.

## Optional account (Sign in with Apple)

You can use CalTrack without an account. If you choose **Sign in with Apple** in Settings, CalTrack's server stores:

- **Your Apple user identifier** and **email address**. If you chose "Hide My Email", this is a private relay address from Apple.
- When the account was created and last used.
- **Session tokens**, which keep you signed in. They are stored in hashed form.
- **Your food and weight logs**, including calorie breakdowns and macros, so they can sync between your devices and carry over to a new phone. Food photos are **not** uploaded; they stay on the device where you took them.

This data is stored with Cloudflare, which hosts CalTrack's server and database.

## CalTrack Pro subscriptions

CalTrack Pro is bought and billed through Apple's App Store. Apple handles your payment details, and CalTrack never receives them.

So that Pro features can't be unlocked without a subscription, the app sends your subscription's transaction record (provided by Apple) to CalTrack's server with AI requests. The server checks it with **Apple's App Store Server API** and keeps a short record of the result: the subscription's original transaction ID, which plan it is, whether it's active, and when the current period ends. This lets the server avoid asking Apple on every request. The record isn't linked to your name, email or CalTrack account. While you're subscribed, the daily count of AI requests described under Technical information is kept for your subscription instead of your device.

## Reminders and notifications

Reminders are optional and are scheduled on your iPhone. CalTrack does not use a server to send them.

## Technical information

To protect the service from abuse, and for the free version's 4 AI estimates a day, CalTrack limits how many calorie estimates and weekly summaries can be requested per day. For this, the server keeps a daily count for your device's IP address and for a random identifier the app sends (Apple's "identifier for vendor", which isn't linked to your name or Apple account and changes if you delete and reinstall the app). These counts are deleted after about two days and aren't linked to your logs or your account. The server also uses your IP address to limit requests per minute. Like most web services, Cloudflare may keep standard technical logs for security and reliability.

## Who we share information with

- **Anthropic**, only for calorie estimates and weekly summaries, only after you allow it, and only as described above.
- **Cloudflare**, which hosts CalTrack's server and stores account data.
- **Apple**, when you use Sign in with Apple, TestFlight or the App Store, and to check CalTrack Pro subscriptions, under Apple's own privacy policy.

We do not sell your information or share it for advertising.

## Deleting your data

- **Account and backed-up logs:** in CalTrack, go to **Settings → Account → Delete Account**. This deletes your account, every session, and all food and weight logs stored on CalTrack's server, and disconnects Sign in with Apple. Logs on your iPhone are kept until you delete them or the app.
- **Everything on your iPhone:** delete the CalTrack app.
- You can also email {% include contact-email.md %} to ask for your data to be deleted.

## Health information

CalTrack's calorie numbers are estimates, some generated by AI, and its summaries are general information. CalTrack is not a medical device and does not give medical advice. Talk to a doctor or registered dietitian before making significant changes to your diet.

## Children

CalTrack is not directed at children under 13, and we do not knowingly collect information from them.

## Changes to this policy

If this policy changes, we'll update the effective date above. For significant changes, we'll let you know in the app.

## Contact

Travis Welch
{% include contact-email.md %}
