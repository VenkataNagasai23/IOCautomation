# OTX Threat Intel Workflow Setup Guide

## Overview
This n8n workflow automates threat intelligence alerts from AlienVault OTX and generates KQL queries for Microsoft Sentinel/Defender.

## Prerequisites
1. n8n installed and running
2. AlienVault OTX API key (get one at https://otx.alienvault.com/)
3. Slack webhook URL (create one at https://api.slack.com/messaging/webhooks)

## Environment Variables
Set these in your n8n environment:

- `OTX_API_KEY`: Your AlienVault OTX API key
- `SLACK_WEBHOOK_URL`: Your Slack webhook URL

## Installation
1. Import the `otx-threat-intel-workflow.json` file into n8n
2. Set the environment variables in n8n settings
3. Enable either the Manual Trigger or Cron Trigger (default: Manual Trigger enabled, Cron disabled)
4. Test the workflow using the Manual Trigger

## Workflow Features
- Fetches IOCs from subscribed OTX pulses
- Deduplicates IOCs by value
- Sorts by newest first
- Generates KQL queries automatically for:
  - IPs (IPv4/IPv6) → `SecurityEvent` table
  - Domains/Hostnames → `DeviceNetworkEvents` table
  - File Hashes (SHA256, MD5, SHA1) → `DeviceFileEvents` table
  - URLs → `DeviceNetworkEvents` table
- Limits output to 25 IOCs
- Sends formatted Slack message with blocks and mrkdwn

## Cron Trigger Configuration
The Cron Trigger is set to run every 6 hours. To enable it:
1. Disable the Manual Trigger node
2. Enable the Cron Trigger node
3. Adjust the interval as needed

## Slack Message Format
The workflow sends a Slack message with:
- Header with alert icon
- Summary statistics (total IOCs, displayed count, types breakdown)
- Top 25 IOCs grouped by type
- KQL query for each IOC
- Source and timestamp information

## Customization
You can modify the KQL queries in the Code node to match your specific table schema or add additional IOC types.
