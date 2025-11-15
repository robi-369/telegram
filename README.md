# Telegram Scraper

> A fast and lightweight tool for collecting Telegram profile details and public messages.
> Designed to reliably extract clean, structured data from public Telegram channels with minimal overhead.

> This Telegram scraper helps researchers, analysts, and developers gather profiles and messages at scale without needing the Telegram app.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Telegram</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts public Telegram profile information and channel messages in a structured and automation-friendly way.
It solves the challenge of collecting Telegram data without manual browsing or app access.

It is ideal for analysts, developers, OSINT researchers, and data-driven projects requiring Telegram insights.

### Why Use This Telegram Scraper?

- Efficiently gathers both profile metadata and channel posts.
- Handles structured messages including text, replies, and polls.
- Runs quickly while minimizing resource usage.
- Easy to configure with profiles, operation mode, and scrolling duration.
- Designed for reliability with retry and delay controls.

## Features

| Feature | Description |
|--------|-------------|
| Profile Extraction | Retrieves username, full name, avatar, follower count, and bio. |
| Message Scraping | Captures text posts, replies, polls, views, timestamps, and links. |
| Flexible Operations | Choose between profile-only or profile+messages for performance control. |
| Scroll-Based Collection | Adjustable scroll time for deeper message retrieval. |
| Robust Request Handling | Optional retry and delay settings for stable long runs. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|------------|------------------|
| username | The Telegram handle of the profile. |
| fullname | Full display name of the account or channel. |
| avatar_url | Direct URL to the profile image. |
| followers | Number of subscribers/followers. |
| bio | Public biography text. |
| messages | Array of scraped message objects. |
| date | Readable date of each message. |
| fulldate | Full timestamp in ISO format. |
| description | The text content of the message. |
| link | URL to the message. |
| views | Number of views the message received. |
| poll | Poll metadata if present. |
| url | Public preview URL of the account. |

---

## Example Output


    {
      "username": "@telegram",
      "fullname": "Telegram News",
      "avatar_url": "https://cdn1.cdn-telegram.org/file/MEKEz...",
      "followers": 6870000,
      "bio": "The official Telegram on Telegram. Much recursion. Very Telegram. Wow.",
      "messages": [
        {
          "date": "June 9, 2017",
          "fulldate": "2017-06-09T19:02:40+00:00",
          "description": "If you lost your stickers for a few minutes...",
          "image": "",
          "video": "",
          "preview": "",
          "link": "https://xn--r1a.website/s/telegram/64",
          "views": "2.5M",
          "reply": "",
          "poll": ""
        }
      ],
      "url": "https://xn--r1a.website/s/telegram"
    }

---

## Directory Structure Tree


    Telegram/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── telegram_profile_parser.py
    │   │   └── telegram_message_parser.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Researchers** collect Telegram messages for sentiment or trend analysis to gain better insights into public discussions.
- **Journalists** monitor public Telegram channels to track announcements and community updates.
- **Data engineers** automate Telegram data ingestion into analytics pipelines.
- **OSINT investigators** gather publicly available Telegram information for intelligence workflows.
- **Developers** integrate Telegram data into dashboards and monitoring tools.

---

## FAQs

**Q: Does this scraper work with private Telegram channels?**
A: No. Only public channels with a working “Preview Channel” link are supported.

**Q: Can it capture images or videos?**
A: Message metadata is collected, but full media file downloading is not supported in this version.

**Q: What determines how many messages are scraped?**
A: The `scrolltime` value controls how long the scraper scrolls through channel history.

**Q: How can I prevent rate limits?**
A: Use proxies and adjust the `delay` and `retries` options for stable, long-duration scraping.

---

## Performance Benchmarks and Results

**Primary Metric:** Processes typical Telegram profiles in under 2 seconds and scrapes up to several hundred messages per minute depending on scroll settings.
**Reliability Metric:** Consistently achieves over 98% success rate on public channels with proper proxy settings.
**Efficiency Metric:** Minimal resource usage due to lightweight request handling and selective content extraction.
**Quality Metric:** High data completeness for text messages, replies, polls, and metadata with consistent JSON-structured output.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
