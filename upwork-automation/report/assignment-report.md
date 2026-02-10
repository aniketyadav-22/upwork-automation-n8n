# Upwork Automation Workflow – Report

## Overview
This assignment involved setting up, debugging, and enhancing an existing n8n automation pipeline to identify and score relevant Upwork job postings for AI engineering and automation work.

## Issues Identified & Fixed
1. Missing and misconfigured API credentials (Apify, Groq, Airtable)
2. Airtable permission restrictions preventing base and table access
3. LLM responses returning unstructured text
4. Downstream parsing failures due to non-JSON outputs

## Fixes Implemented
- Configured proper API credentials and access scopes
- Enforced strict JSON-only responses from the LLM
- Added structured parsing before persisting data
- Used Base ID and Table ID mapping for Airtable reliability

## Sample Scored Jobs
| Job Title | Score | Priority | Reasoning |
|----------|-------|----------|----------|
| AI Workflow Automation | 9 | High | Strong focus on LLM-based automation |
| n8n Integration Expert | 8 | High | Heavy workflow orchestration requirements |
| Chatbot Developer | 7 | Medium | Partial automation relevance |
| Backend Engineer | 4 | Low | Limited AI workflow scope |
| General VA | 2 | Low | No automation requirements |

## Future Improvements
- Slack/email alerts for high-priority jobs
- Budget and experience-level pre-filtering
- Multi-agent scoring for higher precision
- Automatic proposal drafting based on job data
