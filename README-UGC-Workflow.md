# UGC Video Creation Workflow for n8n

This n8n workflow automates the creation of UGC (User Generated Content) videos based on an initial idea.

## Workflow Overview

1. **Form Trigger**: User inputs an idea for the UGC content
2. **Create Image Prompt**: AI generates an optimized image prompt
3. **Generate Image with Gemini**: Google Gemini Flash 2.5 creates an image
4. **Send to Telegram for Approval**: Image is sent to Telegram for human approval
5. **Wait for Approval**: Workflow pauses for approval
6. **Create UGC Script**: AI generates a script for a 30-second video
7. **Generate Video with Veo3**: Google Veo3 creates the final video
8. **Send Video to Telegram**: Final video is delivered

## Setup Instructions

### 1. Import the Workflow
- Open n8n Community Edition
- Go to Workflows → Import from File
- Select `n8n-ugc-workflow.json`
- Save the workflow

### 2. Required Credentials
Set up the following secrets in n8n:

- `GOOGLE_AI_API_KEY`: Your Google AI API key for Gemini
- `TELEGRAM_CHAT_ID`: Your Telegram chat ID for notifications
- `GOOGLE_VEO_API_KEY`: Your Google Veo API key (if different from AI API key)

### 3. Telegram Bot Setup
1. Create a Telegram bot via @BotFather
2. Get your bot token
3. Add the bot token to n8n credentials for the Telegram node
4. Set up a webhook URL in n8n for the approval step

### 4. API Endpoints
The workflow uses these API endpoints:
- Gemini: `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash-2.5:generateContent`
- Veo3: `https://api.veo3.googleapis.com/v1/videos:generate`

### 5. Node Types Required
Ensure these n8n node packages are installed:
- @n8n/n8n-nodes-langchain (for AI prompts)
- @n8n/n8n-nodes-base (for HTTP requests and webhooks)
- @n8n/n8n-nodes-telegram (for Telegram integration)

## Usage

1. Trigger the workflow manually or set up a form trigger
2. Enter your UGC idea in the form
3. The workflow will automatically:
   - Create an optimized image prompt
   - Generate an image using Gemini Flash 2.5
   - Send the image to Telegram for approval
   - Wait for your approval response
   - Generate a UGC script
   - Create a 30-second video using Veo3
   - Send the final video to Telegram

## Customization

You can modify:
- AI model parameters (temperature, max tokens)
- Video duration and aspect ratio
- Prompt templates for different content styles
- Approval process (email instead of Telegram)

## Notes

- The workflow assumes you have access to Google Gemini Flash 2.5 and Veo3 APIs
- Telegram bot setup requires a webhook endpoint
- Make sure all API keys have appropriate permissions
- The approval step uses a webhook - you may want to implement a more sophisticated approval system

## Troubleshooting

- Check n8n execution logs for detailed error messages
- Verify API keys and endpoints are correct
- Ensure all required node packages are installed
- Test each step individually before running the full workflow