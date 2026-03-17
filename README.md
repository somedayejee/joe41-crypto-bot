\# JOE 41 - AI Crypto Analyst Bot 🤖



An AI-powered crypto market analyst and content creator built on OpenClaw, 

powered by OpenRouter AI and Binance public data.



\## What It Does



\- Fetches real-time crypto market data directly from Binance Public API

\- Analyzes price action, volume, trends, and key levels using AI

\- Writes casual, human-like crypto posts in CT (Crypto Twitter) style

\- Automatically publishes content to Binance Square via official Skill

\- Fully controlled via natural language commands



\## Demo Video



\[Watch Demo on X Post] (link in the form)



\## Tech Stack



\- OpenClaw AI Agent Framework

\- OpenRouter AI (model: auto)

\- Binance Public Market Data API (free, no key required)

\- Binance Square Skill (official)

\- Node.js



\## How It Works



1\. User types: "analyze SOL and post to Binance Square"

2\. Bot fetches live SOL/USDT data from Binance API

3\. OpenRouter AI analyzes data and writes a casual CT-style post

4\. Bot publishes directly to Binance Square via official Skill API

5\. Returns live post URL



\## Example Output



User:

> analyze SOL and write a Binance Square post



Bot response:

> SOL is at a crossroads right now and honestly this setup is 

> one of the most interesting I have seen in weeks...

> \[full analysis with price, levels, sentiment, hashtags]



\## Binance Square Posts



Live posts published by this bot:

\- https://www.binance.com/square/post/302532363677825

\- https://www.binance.com/square/post/302533147189329



\## Setup Guide



\### Requirements

\- Node.js v22+

\- OpenClaw installed

\- OpenRouter API key (free tier available)

\- Binance Square Creator API key



\### Installation



1\. Install OpenClaw:

npm install -g openclaw@latest



2\. Run setup wizard:

openclaw onboard



3\. Install Binance Square Skill in OpenClaw chat:

Help me install the following skill: https://github.com/binance/binance-skills-hub/tree/main/skills/binance/square-post



4\. Provide your Square API key when prompted



5\. Start the bot:

openclaw gateway start

openclaw tui



\### Usage



In OpenClaw TUI or Telegram, type:

\- "analyze BTC and post to Binance Square"

\- "analyze ETH market"  

\- "post to square: \[your content]" (work on TUI only)



\## Agent Configuration



The bot personality and behavior is defined in `AGENT.md` inside the 

OpenClaw workspace. It instructs the AI to write in CT style with:

\- Short punchy sentences

\- Thread-style formatting

\- Personal opinion and takes

\- Engagement questions for followers



\## Competition Entry



Built for the Binance OpenClaw AI Competition 2026.

Category: Marketing and Education + Trading Strategy Tools



\## License



MIT

