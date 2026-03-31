# OpenClaw Setup Playbook

A portfolio-style record of installing, configuring, and actually using **OpenClaw** on Ubuntu.

This repository documents not just installation, but also real integration work and troubleshooting:
- OpenClaw installation on Ubuntu
- Initial setup with `openclaw onboard`
- Google Workspace integration via `gog`
- Notion page creation and publishing
- Email sending tests through Gmail
- Practical notes for using OpenClaw as a real personal assistant system

## Why this repository exists

I wanted a concrete public record showing that I didn't just read about AI agent tooling — I actually installed it, configured it, connected external services, debugged real issues, and used it for real tasks.

This repo is intended to serve as:
- a personal setup log
- a reusable installation guide
- a portfolio artifact for internships, research opportunities, and future software roles

## Environment

- OS: Ubuntu
- CLI: OpenClaw
- Setup flow: `openclaw onboard`
- Integrations tested:
  - Gmail
  - Google Calendar
  - Google Drive
  - Notion
  - GitHub CLI authentication

## What I actually did

### 1. Installed OpenClaw on Ubuntu

Basic preparation:

```bash
sudo apt update && sudo apt install -y git curl build-essential
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
npm install -g openclaw
openclaw help
```

### 2. Performed first-time setup with onboarding

Instead of manually stitching together the first run, I used:

```bash
openclaw onboard
```

This is a much cleaner setup path for beginners because it can guide:
- gateway initialization
- workspace selection
- model/provider authentication
- daemon-related setup
- base runtime configuration

### 3. Connected Google Workspace using `gog`

I configured `gog` for:
- Gmail
- Calendar
- Drive
- Docs / Sheets / Contacts access

What I learned during setup:
- the environment that runs OpenClaw needs access to the required credentials
- for non-interactive access, service-level environment configuration matters
- API enablement in Google Cloud Console is easy to forget, especially for Calendar

### 4. Solved real integration issues

During setup, I ran into practical problems and resolved them:

#### Issue: `gog` token could not be read in non-interactive execution

Observed error:
- `read token: no TTY available for keyring file backend password prompt; set GOG_KEYRING_PASSWORD`

Resolution:
- created a protected environment file for the OpenClaw service
- injected `GOG_KEYRING_PASSWORD` and `GOG_ACCOUNT`
- restarted the OpenClaw gateway service so the runtime could access the values

#### Issue: Google Calendar API access failed

Observed error:
- `Google Calendar API has not been used in project ... or it is disabled`

Resolution:
- enabled Calendar API in Google Cloud Console
- re-ran checks successfully

### 5. Verified real functionality

After configuration, I confirmed that the system could:
- search Gmail inbox contents
- read calendar events
- query Google Drive
- create and update a Notion page
- send real emails through Gmail
- authenticate to GitHub via `gh`

### 6. Used OpenClaw for actual tasks

Examples of real use during setup:
- created a Notion document explaining OpenClaw installation and onboarding
- revised that document to focus on Ubuntu and `openclaw onboard`
- configured Google Workspace access and tested it
- sent email introductions through Gmail
- verified GitHub access for future project publication

## Why this matters as a portfolio project

This project shows more than basic installation.
It demonstrates:
- environment setup on Linux
- CLI-based automation workflow
- service/runtime configuration
- API integration
- authentication troubleshooting
- documentation for reuse by other people
- practical agent operations rather than toy examples

## Notes for future improvement

Potential next steps:
- add screenshots for onboarding and integrations
- include a systemd environment example for service-safe secrets
- document Discord / Telegram channel integration in more detail
- add a shorter “5-minute quickstart” version for beginners

## Related skills demonstrated

- Linux environment setup
- developer tooling and CLI workflows
- API authentication and troubleshooting
- documentation writing
- operational debugging
- practical AI assistant integration

## Closing thought

The interesting part of OpenClaw was not just installing it.
The valuable part was getting it to actually work in a useful environment with real services, real credentials, and real tasks.

That is the part I wanted to document here.
