# AI News Verification & Social Media Automation

An intelligent n8n workflow that automatically monitors tech news, verifies AI-related content, and publishes curated posts to LinkedIn and Twitter/X with AI-generated, security-focused commentary.

## 🎯 What This Workflow Does

This automated system:

1. **Monitors RSS Feeds** - Pulls latest articles from TechCrunch AI category (customizable)
2. **Filters Content** - Uses AI to identify relevant AI industry news 
3. **Extracts Full Content** - Fetches complete article text from source URLs
4. **Content Verification** - AI agent approves/rejects articles based on relevance criteria
5. **Generates Social Posts** - Creates tailored LinkedIn and Twitter posts with security-focused AI commentary
6. **Auto-Publishing** - Posts approved content to both platforms automatically

## 🏗️ Architecture Overview

```
RSS Feed → Content Filter → Article Extraction → AI Approval → Social Media Generation → Publishing
    ↓            ↓              ↓               ↓              ↓                      ↓
TechCrunch → OpenAI Filter → HTTP Request → Approval Agent → LinkedIn/Twitter → Auto-Post
```

## 🚀 Features

- **Smart Content Filtering**: AI-powered relevance detection for tech/AI news
- **Full Article Extraction**: Scrapes complete article content, not just summaries  
- **Dual Platform Publishing**: Simultaneous LinkedIn and Twitter/X posting
- **Security-Focused Commentary**: AI generates posts from a cybersecurity perspective
- **Customizable Scheduling**: Configurable cron expressions for feed polling
- **Content Approval Pipeline**: Multi-stage filtering prevents irrelevant content
- **Error Handling**: Continues workflow execution even if individual platforms fail

## 📋 Prerequisites

### Required Accounts & APIs

1. **n8n Instance** - Self-hosted or cloud
2. **OpenAI API** - For content analysis and post generation
3. **LinkedIn Developer Account** - For LinkedIn API access
4. **Twitter/X Developer Account** - For Twitter API v2 access

### Required n8n Nodes

- `n8n-nodes-base.rssFeedReadTrigger`
- `n8n-nodes-base.set`
- `n8n-nodes-base.aggregate`
- `@n8n/n8n-nodes-langchain.outputParserStructured`
- `n8n-nodes-base.splitOut`
- `n8n-nodes-base.httpRequest`
- `n8n-nodes-base.html`
- `n8n-nodes-base.if`
- `@n8n/n8n-nodes-langchain.lmChatOpenAi`
- `@n8n/n8n-nodes-langchain.agent`
- `@n8n/n8n-nodes-langchain.chainLlm`
- `n8n-nodes-base.code`
- `n8n-nodes-base.linkedIn`
- `n8n-nodes-base.twitter`
- `n8n-nodes-base.noOp`

## ⚙️ Setup Instructions

### 1. Import the Workflow

1. Download `Verified AI News System.json`
2. In n8n, go to **Workflows** → **Import from file**
3. Select the downloaded JSON file
4. The workflow will be imported as inactive

### 2. Configure Credentials

You'll need to set up the following credentials in n8n:

#### OpenAI API Credential
1. Go to **Settings** → **Credentials** → **Add Credential**
2. Select **OpenAI API**
3. Add your OpenAI API key
4. Save with name "OpenAI API Account"
5. Update all OpenAI nodes to use this credential (replace `YOUR_OPENAI_CREDENTIAL_ID`)

#### LinkedIn OAuth2 Credential
1. Create a LinkedIn App at [LinkedIn Developer Portal](https://developer.linkedin.com/)
2. Configure OAuth 2.0 settings
3. In n8n: **Settings** → **Credentials** → **Add Credential** → **LinkedIn OAuth2 API**
4. Enter your LinkedIn app credentials
5. Complete OAuth flow
6. Update LinkedIn node credential ID

#### Twitter/X OAuth2 Credential  
1. Create a Twitter App at [Twitter Developer Portal](https://developer.twitter.com/)
2. Enable OAuth 2.0 and set permissions
3. In n8n: **Settings** → **Credentials** → **Add Credential** → **Twitter OAuth2 API**
4. Enter your Twitter app credentials
5. Complete OAuth flow
6. Update Twitter node credential ID

### 3. Configure Personal Settings

#### LinkedIn Person ID
1. Go to your LinkedIn profile
2. Copy your profile URL: `https://linkedin.com/in/your-profile`
3. Replace `YOUR_LINKEDIN_PERSON_ID` in the LinkedIn node with your profile identifier

#### Update Personal Branding
1. In the LinkedIn Agent system message, replace `[YOUR_NAME]` with your actual name
2. Customize the professional description to match your expertise
3. Adjust the tone and focus areas in both LinkedIn and Twitter prompts

### 4. Customize Content Sources

#### RSS Feed Configuration
- Default: TechCrunch AI category feed
- To change: Update the `feedUrl` parameter in the RSS Feed Trigger node
- Supports any valid RSS/Atom feed

#### Content Filtering Criteria
Modify the "Approval Agent" system message to adjust what content gets approved:
- Add/remove topics of interest
- Adjust relevance criteria
- Modify approval/rejection logic

### 5. Schedule Configuration

The workflow runs daily at 9 AM by default (`0 9 * * *`). To modify:

1. Open the RSS Feed Trigger node
2. Update the `cronExpression` parameter
3. Use standard cron format

### 6. Test the Workflow

1. **Manual Test**: Click "Test workflow" to run once
2. **Check Outputs**: Verify each node produces expected results
3. **Credential Test**: Ensure all API connections work
4. **Content Review**: Check generated posts meet your standards

### 7. Activate the Workflow

1. Once testing is complete, click **Activate**
2. The workflow will run automatically based on your schedule
3. Monitor the execution log for any issues

## 🔧 Customization Options

### Content Personalization

#### LinkedIn Posts
- **Tone**: Modify system message for professional/casual approach
- **Length**: Adjust word count limits (current: 120-150 words)
- **Focus**: Change from security-focused to your expertise area
- **CTA**: Customize call-to-action and personal intro

#### Twitter/X Posts  
- **Character Limit**: Strict 270 character maximum
- **Style**: Currently sharp, security-focused - easily adjustable
- **Hashtags**: Disabled by default, can be enabled
- **Voice**: Direct, opinionated tone - customizable

### Content Sources
- **RSS Feeds**: Add multiple feeds by duplicating the trigger
- **Content Types**: Modify filtering criteria for different topics
- **Approval Logic**: Adjust AI approval criteria
- **Extraction Rules**: Update HTML selectors for different sites

### Publishing Behavior
- **Platform Selection**: Disable LinkedIn or Twitter nodes if desired
- **Error Handling**: Modify `onError` settings for different failure behaviors
- **Posting Frequency**: Adjust filtering to control post volume

## 🛡️ Security Considerations

### Credential Management
- Never commit credentials to version control
- Use n8n's credential system exclusively
- Regularly rotate API keys
- Monitor API usage for unexpected activity

### Content Safety
- Review AI-generated content before going live
- Set up content approval workflows for sensitive topics
- Monitor published posts for accuracy
- Implement content backup/rollback procedures

### API Rate Limits
- OpenAI: Monitor token usage and costs
- LinkedIn: Respect posting frequency limits
- Twitter: Stay within API rate limits
- Implement retry logic for transient failures

## 📊 Monitoring & Maintenance

### Key Metrics to Track
- **Success Rate**: Percentage of successful workflow executions
- **Content Approval Rate**: How many articles pass AI filtering
- **API Costs**: Monitor OpenAI token consumption
- **Publishing Success**: Track failed posts to social platforms

### Regular Maintenance Tasks
- **Credential Renewal**: Update API keys before expiration
- **Content Review**: Periodically check published post quality
- **Workflow Updates**: Update n8n nodes and dependencies
- **Performance Optimization**: Monitor execution times

### Troubleshooting Common Issues

#### Workflow Fails to Execute
- Check all credentials are properly configured
- Verify n8n instance has required nodes installed
- Review workflow execution logs for specific errors

#### No Articles Being Approved
- Check RSS feed URL is accessible
- Review approval criteria in AI agent
- Verify article extraction is working correctly

#### Social Media Posts Not Publishing
- Confirm OAuth tokens are valid and not expired
- Check API rate limits haven't been exceeded
- Verify account permissions for posting

#### AI Responses Are Poor Quality
- Review and refine system message prompts
- Ensure sufficient context is being provided
- Consider upgrading to more capable AI models

## 🤝 Contributing

This is a template project designed for customization. Feel free to:

- Fork and modify for your specific needs
- Share improvements back to the community
- Create variations for different industries/topics
- Submit bug reports and feature requests

## 📝 License

This project is provided as-is for educational and personal use. Please ensure compliance with:

- OpenAI API Terms of Service
- LinkedIn API Terms of Use  
- Twitter API Terms of Service
- RSS Feed Terms (if applicable)
- Content licensing of source material

## ⚠️ Disclaimer

- This workflow publishes content automatically - always review outputs before going live
- Monitor API costs, especially OpenAI token usage
- Ensure compliance with platform posting policies
- Use responsibly and ethically
- The authors are not responsible for any misuse or issues arising from this template

## 🆘 Support

For issues related to:
- **n8n Setup**: Consult [n8n documentation](https://docs.n8n.io)
- **API Integration**: Check respective platform documentation
- **Workflow Logic**: Review the node configurations and connections
- **Customization**: Modify prompts and parameters to fit your needs

---

**Happy Automating!** 🚀

Remember to always test thoroughly before activating automated publishing to social media platforms.