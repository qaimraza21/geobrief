# GeoBrief

A daily geopolitics news brief, built with n8n and Google Gemini and delivered to Discord. Inspired by a FinSight workflow shared online.

![GeoBrief workflow](workflow.png)

## How it works

1. A schedule trigger runs the workflow at 9:00 PM (Asia/Karachi). A manual trigger is included for testing.
2. It reads the BBC World and Al Jazeera RSS feeds.
3. It takes the first 12 items from each feed and merges them.
4. A JavaScript Code node turns the items into a prompt.
5. Gemini picks the 3 most important stories and summarises each.
6. The brief, with source links, is posted to a Discord channel.

## Setup

You need Node.js, a Gemini API key and a Discord webhook.

1. Run `npx n8n` and open http://localhost:5678.
2. Create a new workflow and import the JSON file from this repository.
3. Add your own Google Gemini and Discord Webhook credentials.
4. Set the workflow timezone, test with **Execute workflow**, then click **Publish**.

## Limitations

- n8n must be running, and the computer awake, at the scheduled time.
- AI summaries can be wrong. Check the linked article before relying on a claim.
- There is no 24-hour filter or code-based duplicate removal yet; Gemini is asked to merge repeated stories.
- Gemini's free tier has usage limits.

## Possible next steps

- Keep only news from the last 24 hours.
- Remove duplicate stories in code.
- Add more news sources.