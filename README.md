# AI-Powered Stock Market Intelligence & Sentiment Analysis System

## Overview
This project is an advanced automation system designed to manage market research. It transforms raw financial information into structured, actionable investment insights, combining historical price data and sentiment analysis through a single automated workflow using n8n and Agentic AI.

## The Challenge
Investors and traders often spend hours collecting market data, reviewing historical price movements, analyzing news articles, and evaluating market sentiment before making informed decisions.

## The Solution
Developed an AI-powered market intelligence system that automatically gathers stock market information, analyzes historical trends, evaluates market sentiment, and generates actionable report & insights through a single automated workflow.

## Key Features
* Input Processing: Accepts a stock symbol or company name as input.
* Data Collection: Collects recent market data and historical price information.
* Technical Analysis: Analyzes price movements and trend patterns.
* News Retrieval: Retrieves and evaluates relevant financial news and market updates.
* Sentiment Analysis: Performs AI-powered sentiment analysis on news articles and public market discussions.
* Insight Generation: Generates technical and sentiment-based market insights.
* Report Production: Produces structured reports summarizing market conditions and potential opportunities.

## Tech Stack
* Automation Platform: n8n
* AI Engine: OpenAI API
* Integrations: Financial Data APIs, Web Search Automation
* Core Concepts: AI Agents, Sentiment Analysis, Market Intelligence, Workflow Automation

## Workflow Architecture
![Workflow Diagram](stock.png)

## Business Impact
* Time Efficiency: Reduces manual market research time significantly.
* Consolidated Workflow: Consolidates multiple research sources into a single AI workflow.
* Faster Analysis: Provides faster market intelligence for investors and analysts.
* Enhanced Decisions: Improves decision-making through combined technical and sentiment analysis.
* Real-Time Delivery: Delivers real-time market insights automatically.

## Setup Instructions
1. Download the stock-market-intelligence.json file from this repository.
2. Import the file into your n8n dashboard.
3. Configure the required API credentials for OpenAI, Financial Data APIs, and Web Search integrations.
4. Activate the workflow to start automating your market intelligence system.

## Important Security Note:
"For security reasons, this JSON file does not include pre-configured credentials. To run this workflow, you must connect your own OpenAI API Key, Financial Data API keys, and search integration credentials within your n8n instance under the 'Credentials' settings."
