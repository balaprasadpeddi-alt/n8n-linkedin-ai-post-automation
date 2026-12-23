🚀 Automated LinkedIn Post & Image Generator (n8n)

An end-to-end n8n automation workflow that generates engaging LinkedIn posts along with custom AI-generated graphics and publishes them directly to LinkedIn from a simple form submission.

✨ Features

• Simple Trigger Form: Just enter your Post Idea and desired Style (e.g., Professional, Storytelling, Educational).
• AI Copywriting (Google Gemini): Automatically drafts a high-converting LinkedIn post with a strong hook, short paragraphs, an engaging question, and relevant hashtags.
• Free AI Image Generation (Cloudflare Workers AI): Generates clean, high-resolution visuals using @cf/black-forest-labs/flux-1-schnell without requiring a paid credit card.
• Auto-Publishing: Formats the post text, converts the generated Base64 image into a binary file, and publishes both directly to your LinkedIn profile.

🛠️ Workflow Architecture

1. On form submission: Captures the Post Idea and Style.
2. Google Gemini (Message a model): Writes the LinkedIn post copy based on the form inputs.
3. HTTP Request (Cloudflare Workers AI): Calls the flux-1-schnell model to generate a custom post image.
4. Convert to File: Converts the Base64 image response into a binary JPEG file (data).
5. Code in JavaScript: Combines the generated post text and binary image file.
6. LinkedIn (Create a post): Publishes the final post with the attached image to LinkedIn.

⚙️ Setup Instructions

1. Download & Import: Download LinkedIn Image Post Automation with Cloudflare AI.json from this repository and import it into your n8n workspace.
2. Google Gemini API: Connect your Google Gemini (PaLM) API credentials in the Message a model node.
3. Cloudflare Workers AI:
	• Create a free account on Cloudflare and get your Account ID and Workers AI API Token.
	• Open the HTTP Request node and replace YOUR_CLOUDFLARE_ACCOUNT_ID in the URL and YOUR_CLOUDFLARE_API_TOKEN in the Authorization header.
4. LinkedIn Credentials: Connect your LinkedIn OAuth2 account in the Create a post node.
5. Activate: Turn the workflow Active and use the production form URL to start posting!
