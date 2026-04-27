# Hermes Agent Setup Guide for Umbrel

**Complete installation and configuration guide for Hermes Agent on Umbrel**

**Version:** 1.0.0  
**Last Updated:** 2026-04-21  
**Target Platform:** Umbrel (Home/Pro)  
**Hermes Version:** v0.9.0 (2026.4.13+)  
**Difficulty:** Intermediate  
**Time Required:** 30-60 minutes

---

## Table of Contents

1. [Introduction](#introduction)
2. [What is Hermes Agent?](#what-is-hermes-agent)
3. [Prerequisites](#prerequisites)
4. [Installation](#installation)
5. [Initial Configuration](#initial-configuration)
6. [Model Configuration](#model-configuration)
7. [File Permission Fix](#file-permission-fix)
8. [Verification](#verification)
9. [Troubleshooting](#troubleshooting)
10. [Cost Estimates](#cost-estimates)
11. [Next Steps](#next-steps)
12. [Security Considerations](#security-considerations)
13. [FAQ](#faq)

---

## Introduction

This guide provides step-by-step instructions for installing and configuring Hermes Agent on Umbrel. It includes solutions to common issues discovered during real-world deployment and aims to get you up and running in under an hour.

**What you'll accomplish:**
- ✅ Install Hermes Agent from Umbrel App Store
- ✅ Configure AI model provider (Anthropic, OpenRouter, Ollama, etc.)
- ✅ Fix common file permission issues
- ✅ Verify successful installation
- ✅ Understand cost implications

**Who this guide is for:**
- Umbrel users wanting to run an AI coding agent locally
- Self-hosters looking for alternatives to GitHub Copilot/Cursor
- Developers building on Bitcoin/Lightning infrastructure who want AI assistance
- Anyone seeking privacy-focused AI tools

---

## What is Hermes Agent?

**Hermes Agent** is an open-source autonomous AI agent developed by Nous Research. It provides:

- **27+ Tool Categories:** Code execution, file operations, web browsing, automation, smart home control, and more
- **75+ Skills:** Pre-built capabilities for common tasks (GitHub integration, data science, creative work, etc.)
- **Persistent Memory:** Remembers context across sessions
- **Multi-Provider Support:** Works with Anthropic, OpenAI, Google, local models via Ollama, and more
- **Terminal & Web UI:** Flexible interaction modes
- **Cron Automation:** Schedule recurring tasks
- **Subagent Spawning:** Parallel task execution

**Key Differentiators:**
- **Privacy-First:** Runs on your hardware, no data leaves your network (when using local models)
- **Highly Extensible:** Skills system for custom capabilities
- **Cost Control:** Choose between expensive cloud models or free local models
- **Self-Hosted:** Full control over your AI assistant

---

## Prerequisites

### Required

1. **Umbrel Device**
   - Umbrel Home or Umbrel Pro
   - Minimum 8 GB RAM (16 GB recommended)
   - 10+ GB free storage

2. **SSH Access**
   - Enabled SSH on your Umbrel device
   - SSH client (Terminal on Mac/Linux, PuTTY on Windows)

3. **AI Provider Account** (Choose ONE)
   - **Anthropic API Key** (Recommended for quality)
     - Sign up at: https://console.anthropic.com
     - $5+ credit balance recommended
     - Cost: ~$3-15 per million tokens
   - **OR OpenRouter Account** (100+ models)
     - Sign up at: https://openrouter.ai
     - Pay-as-you-go pricing
   - **OR Ollama** (Local, free)
     - Install Ollama from Umbrel App Store first
     - Download a model (llama3.2, qwen2.5, etc.)
     - Cost: $0 (uses local resources)

4. **Network Access**
   - Ability to access Umbrel web UI
   - Stable internet connection (for cloud model providers)

### Optional But Recommended

- **OpenClaw installed** (for multi-agent workflows)
- **Basic command-line knowledge**
- **Understanding of AI model pricing**

---

## Installation

### Step 1: Install from Umbrel App Store

1. Open your Umbrel dashboard (e.g., `http://umbrel.local`)
2. Navigate to **App Store**
3. Search for **"Hermes Agent"**
4. Click **Install**
5. Wait 2-5 minutes for installation to complete

**Expected Result:**
- Hermes Agent appears in your installed apps
- Status shows "Running"
- Access button appears

### Step 2: Verify Installation

Check that Hermes containers are running:

```bash
# SSH to your Umbrel device
ssh umbrel@umbrel.local
# (or umbrel.local, or your Umbrel IP address)

# Check running containers
sudo docker ps | grep hermes
```

**Expected Output:**
```
523d4a8e0f9b   ghcr.io/getumbrel/hermes-agent-umbrel:v2026.4.13   ...   hermes-agent_web_1
59af6d2c96da   getumbrel/app-proxy:1.0.0                          ...   hermes-agent_app_proxy_1
4ee967fe1220   nousresearch/hermes-agent:latest                   ...   hermes-agent_gateway_1
```

✅ **Checkpoint:** You should see 3 Hermes-related containers running.

---

## Initial Configuration

### Step 3: Access Hermes Web UI

1. From Umbrel dashboard, click **Open** on Hermes Agent
2. You'll be redirected to: `http://umbrel.local:18790` (or your device's hostname)
3. You should see the Hermes ASCII art logo and terminal interface

**If you see:** "No user allowlists configured. All unauthorized users will be denied."

**Fix:** Enable open access (safe for local Umbrel deployment):

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Access Hermes container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate Python environment
. .venv/bin/activate

# Add access control setting
echo 'GATEWAY_ALLOW_ALL_USERS=true' >> /opt/data/.env

# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1

# Wait 10 seconds
sleep 10
```

**Refresh the Hermes web UI.** The warning should be gone.

---

## Model Configuration

### Step 4: Choose Your AI Provider

Hermes supports multiple providers. Choose based on your priorities:

| Provider | Cost | Quality | Privacy | Setup Difficulty |
|----------|------|---------|---------|------------------|
| **Anthropic** | $$$ | Excellent | Low | Easy |
| **OpenRouter** | $-$$$ | Varies | Low | Easy |
| **Ollama (Local)** | Free | Good | High | Medium |
| **OpenAI** | $$$ | Excellent | Low | Easy |
| **Google Gemini** | $-$$ | Good | Low | Easy |

**Recommendation for beginners:** Start with Anthropic (Claude) for quality, then switch to Ollama for cost savings once comfortable.

---

### Step 5A: Configure Anthropic (Claude) - Recommended

**Obtain API Key:**

1. Go to: https://console.anthropic.com/settings/keys
2. Click **"Create Key"**
3. Name it: `Hermes-Umbrel`
4. Copy the key (starts with `sk-ant-api03-...`)

**Add API Key to Hermes:**

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Access container as correct user (IMPORTANT!)
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate Python environment
. .venv/bin/activate

# Add API key to .env file
echo 'ANTHROPIC_API_KEY=sk-ant-api03-YOUR-KEY-HERE' >> /opt/data/.env

# Verify it was added
tail -2 /opt/data/.env

# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
sleep 10
```

**Configure Model:**

```bash
# Access container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate environment
. .venv/bin/activate

# Run model setup
./hermes setup model
```

**Follow the prompts:**

1. **Select provider:** Arrow down to `Anthropic`, press ENTER
2. **Credentials:** Choose `1` (Use existing credentials)
3. **Select model:** Arrow down to `claude-sonnet-4-6`, press ENTER
4. **Fallback credentials:** Type `N`, press ENTER
5. **Vision backend:** Press ENTER (skip for now)
6. **TTS provider:** Press ENTER (keep Edge TTS default)

**Expected Output:**
```
✓ Model & Provider configuration complete!
```

```bash
# Exit container
exit

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
sleep 10
```

---

### Step 5B: Configure Ollama (Local) - Free Alternative

**Prerequisites:**

1. Install Ollama from Umbrel App Store
2. Download a model via Ollama web UI or CLI:

```bash
# Example: Download llama3.2 (3GB)
docker exec -it ollama_server_1 ollama pull llama3.2

# Or download qwen2.5 (4.7GB)
docker exec -it ollama_server_1 ollama pull qwen2.5
```

**Configure Hermes to use Ollama:**

```bash
# Access container as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh

# Activate environment
. .venv/bin/activate

# Run model setup
./hermes setup model
```

**Follow the prompts:**

1. **Select provider:** Arrow down to `Ollama`, press ENTER
2. **Ollama URL:** Press ENTER (auto-detects `http://ollama:11434`)
3. **Select model:** Choose `llama3.2` or `qwen2.5`, press ENTER
4. **Vision/TTS:** Press ENTER to skip both

```bash
# Exit
exit

# Restart
sudo docker restart hermes-agent_gateway_1
```

**Pros of Ollama:**
- ✅ Completely free
- ✅ No API keys needed
- ✅ Privacy-preserving (data never leaves your device)
- ✅ No usage limits

**Cons of Ollama:**
- ❌ Lower quality than Claude/GPT-4
- ❌ Slower inference (CPU-based on most Umbrel devices)
- ❌ Requires 4-8GB RAM per model

---

## File Permission Fix

### Step 6: Fix Ownership Issues (CRITICAL!)

**Why this matters:** Hermes runs as user ID 10000, but some config files may be created with root ownership, causing "Permission denied" errors.

**Symptoms:**
- Repeated warnings: `Failed to load config: [Errno 13] Permission denied: /opt/data/config.yaml`
- Model configuration doesn't persist after restart
- Hermes shows "unknown" model in UI

**Solution:**

```bash
# SSH to Umbrel
ssh umbrel@umbrel.local

# Fix ownership of ALL Hermes data files
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Verify fix
sudo docker exec hermes-agent_gateway_1 ls -la /opt/data/ | head -10

# Restart Hermes
sudo docker restart hermes-agent_gateway_1
```

**Expected Output from `ls` command:**
```
drwx------ 17 10000 10000   33 Apr 21 14:16 .
drwxr-xr-x  1 root  root     3 Apr 15 07:11 ..
-rw-------  1 10000 10000 18384 Apr 21 13:49 .env
-rw-r--r--  1 10000 10000   483 Apr 21 13:41 .hermes_history
...
```

✅ **All files should show `10000 10000` ownership.**

---

## Verification

### Step 7: Test Hermes

1. Open Hermes web UI: `http://umbrel.local:18790/terminal`
2. Type a test message: `Hello! What's your name?`
3. Press ENTER

**Expected Response:**
```
─ ⚕ Hermes ─────────────────────────────────────────

Hey there! I'm Hermes, an AI assistant. How can I help you today?

────────────────────────────────────────────────────
⚕ claude-sonnet-4-6 │ 2.3K/1M │ [░░░░░░░░░░] 0% │ 8s
```

✅ **Success Indicators:**
- Response appears within 5-15 seconds
- Model name displays correctly in footer
- No error messages
- Token usage displays

### Step 8: Test Key Capabilities

Try these commands to verify Hermes is fully functional:

**File Operations:**
```
What files are in my current directory?
```

**Code Execution:**
```
Create a Python script that prints "Hello from Hermes!"
```

**Web Search (if enabled):**
```
What's the latest Bitcoin price?
```

**Tool List:**
```
/help
```

---

## Troubleshooting

### Common Issues & Solutions

#### Issue 1: HTTP 401 - "invalid x-api-key"

**Symptoms:**
- Error: `AuthenticationError [HTTP 401]`
- Message: "invalid x-api-key"

**Causes:**
- Wrong API key format
- Key not properly added to `.env`
- Trailing whitespace in key

**Solution:**

```bash
# Check current API key
sudo docker exec hermes-agent_gateway_1 cat /opt/data/.env | grep ANTHROPIC_API_KEY

# If incorrect, fix it:
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Remove old key and add correct one
sed -i '/^ANTHROPIC_API_KEY=/d' /opt/data/.env
echo 'ANTHROPIC_API_KEY=sk-ant-api03-YOUR-CORRECT-KEY' >> /opt/data/.env

exit
sudo docker restart hermes-agent_gateway_1
```

---

#### Issue 2: HTTP 404 - "model not found"

**Symptoms:**
- Error: `NotFoundError [HTTP 404]`
- Message: "model: claude-3-haiku-20240307"

**Causes:**
- Model name doesn't exist
- Your API key doesn't have access to that model

**Solution:**

**Valid Anthropic models (as of 2026-04-21):**
- `claude-opus-4-6` (most capable)
- `claude-sonnet-4-6` (balanced, recommended)
- `claude-haiku-4-5-20251001` (fast, cheap)

**Reconfigure to valid model:**

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Remove broken config
rm /opt/data/config.yaml

# Run setup again
./hermes setup model
# Select valid model from list

exit
sudo docker restart hermes-agent_gateway_1
```

---

#### Issue 3: Permission Denied Errors

**Symptoms:**
- Warning: `Failed to load config: [Errno 13] Permission denied`
- Repeated on every interaction

**Cause:**
- Config files created with wrong ownership (root instead of UID 10000)

**Solution:**

```bash
# Fix all file permissions
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Remove broken config
sudo docker exec -u 10000:10000 hermes-agent_gateway_1 rm /opt/data/config.yaml

# Recreate as correct user
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate
./hermes setup model
# Complete setup prompts
exit

sudo docker restart hermes-agent_gateway_1
```

---

#### Issue 4: "No user allowlists configured"

**Symptoms:**
- Warning: "All unauthorized users will be denied"
- Cannot send messages

**Solution:**

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate
echo 'GATEWAY_ALLOW_ALL_USERS=true' >> /opt/data/.env
exit
sudo docker restart hermes-agent_gateway_1
```

---

#### Issue 5: Container Won't Start

**Check logs:**

```bash
sudo docker logs hermes-agent_gateway_1 --tail 50
```

**Common fixes:**

```bash
# Restart all Hermes containers
sudo docker restart hermes-agent_gateway_1 hermes-agent_web_1 hermes-agent_app_proxy_1

# If still broken, reinstall from Umbrel App Store
```

---

#### Issue 6: Slow Responses with Ollama

**Causes:**
- CPU-only inference (no GPU)
- Model too large for available RAM
- Other apps consuming resources

**Solutions:**

1. **Use smaller models:**
   - Try `llama3.2:1b` instead of `llama3.2:8b`
   - Try `qwen2.5:3b` instead of `qwen2.5:7b`

2. **Close other Umbrel apps** to free RAM

3. **Switch to cloud provider** (Anthropic/OpenRouter) for faster responses

---

## Cost Estimates

### Anthropic (Claude) Pricing

| Model | Input Cost | Output Cost | Use Case | Est. Monthly Cost |
|-------|-----------|-------------|----------|-------------------|
| **Claude Opus 4.6** | $15/MTok | $75/MTok | Complex reasoning | $50-100 |
| **Claude Sonnet 4.6** | $3/MTok | $15/MTok | Balanced (recommended) | $10-30 |
| **Claude Haiku 4.5** | $1/MTok | $5/MTok | Fast, cheap tasks | $3-10 |

**Typical usage:**
- **Light** (10-20 interactions/day): $3-10/month
- **Moderate** (50-100 interactions/day): $10-30/month
- **Heavy** (200+ interactions/day): $30-100/month

**Tips to reduce costs:**
- Use Haiku for simple tasks
- Use Sonnet for complex work
- Switch to Ollama for experimentation

---

### OpenRouter Pricing

**Varies by model:**
- **Free tier models:** $0 (Llama 3.2 3B, Mistral 7B)
- **Mid-tier:** $0.10-1.00 per million tokens (Gemini, Claude Haiku)
- **Premium:** $3-15 per million tokens (Claude Sonnet, GPT-4)

**Advantage:** Access 100+ models with one account, pay only for what you use.

---

### Ollama (Local) - FREE

**Cost:** $0

**Trade-offs:**
- Slower inference (CPU-based)
- Lower quality responses than Claude/GPT-4
- Uses ~4-8 GB RAM per model
- Requires model download (3-7 GB disk space)

**Best for:**
- Experimentation
- Privacy-sensitive tasks
- Cost-conscious users
- Offline operation

---

## Next Steps

### Explore Hermes Capabilities

**Try these commands:**

1. **Code Generation:**
   ```
   Write a Python function to calculate Fibonacci numbers
   ```

2. **File Operations:**
   ```
   Create a README.md file for a Bitcoin wallet project
   ```

3. **Web Research:**
   ```
   Find the latest Umbrel app releases
   ```

4. **Task Planning:**
   ```
   Break down the task: "Deploy a Node.js app on Umbrel"
   ```

5. **Cron Automation:**
   ```
   /help cronjob
   ```

---

### Configure Messaging Platforms

Connect Hermes to Discord, Telegram, or Slack:

```bash
sudo docker exec -u 10000:10000 -it hermes-agent_gateway_1 /bin/sh
. .venv/bin/activate

# Run full setup wizard
./hermes setup

# Follow prompts to add messaging platforms
```

**Supported platforms:**
- Discord
- Telegram
- Slack
- Matrix
- Email (IMAP/SMTP)
- And more...

---

### Set Up Persistent Memory

Hermes has built-in memory for remembering context:

```
Remember: I prefer Python over JavaScript for backend work
```

Check what Hermes remembers:

```
What do you remember about my coding preferences?
```

---

### Explore Skills

View available skills:

```
/help skills
```

**Useful skill categories:**
- **autonomous-ai-agents:** claude-code, codex, hermes-agent
- **github:** GitHub integration, code reviews, PR management
- **software-development:** Planning, architecture, code generation
- **productivity:** Google Workspace, Notion, Linear
- **media:** Image generation, video processing, audio transcription
- **mlops:** Model training, fine-tuning, deployment

---

## Security Considerations

### Network Security

1. **Firewall Rules:**
   - Hermes runs on port 18790
   - By default, only accessible on local network
   - Do NOT expose port 18790 to the internet without authentication

2. **API Key Storage:**
   - API keys stored in `/opt/data/.env` (inside Docker container)
   - Not accessible from Umbrel dashboard
   - Back up securely if needed: `sudo docker exec hermes-agent_gateway_1 cat /opt/data/.env > hermes-backup-env.txt`

3. **Access Control:**
   - `GATEWAY_ALLOW_ALL_USERS=true` is safe for single-user Umbrel deployments
   - For multi-user setups, configure allowlists per messaging platform

---

### Data Privacy

**When using cloud providers (Anthropic, OpenAI, etc.):**
- ❌ Your prompts and Hermes responses are sent to provider servers
- ❌ API provider may log/train on your data (check their privacy policy)
- ⚠️ Avoid sending sensitive personal information (passwords, private keys, etc.)

**When using Ollama (local):**
- ✅ All inference happens on your Umbrel device
- ✅ No data leaves your network
- ✅ Complete privacy and control

**Recommendation:** Use Ollama for sensitive tasks, cloud models for convenience.

---

### Backup & Recovery

**Important files to backup:**

```bash
# Backup Hermes config and memory
sudo docker exec hermes-agent_gateway_1 tar -czf /tmp/hermes-backup.tar.gz /opt/data/

# Copy to Umbrel host
sudo docker cp hermes-agent_gateway_1:/tmp/hermes-backup.tar.gz ~/hermes-backup-$(date +%Y%m%d).tar.gz
```

**Restore from backup:**

```bash
# Copy backup into container
sudo docker cp ~/hermes-backup-20260421.tar.gz hermes-agent_gateway_1:/tmp/

# Extract (WARNING: Overwrites current data!)
sudo docker exec hermes-agent_gateway_1 tar -xzf /tmp/hermes-backup-20260421.tar.gz -C /

# Fix permissions
sudo docker exec hermes-agent_gateway_1 chown -R 10000:10000 /opt/data/

# Restart
sudo docker restart hermes-agent_gateway_1
```

---

## FAQ

### Q: Can I run multiple AI agents simultaneously?

**A:** Yes! You can run:
- **Hermes Agent** (this guide)
- **OpenClaw** (from npm, different container)
- **Codex** (GitHub's coding agent)
- **Any other agent** on different ports

They can even work together via subagent spawning or API calls.

---

### Q: How much RAM does Hermes need?

**A:** Depends on model choice:
- **Cloud models (Anthropic/OpenAI):** ~500 MB - 1 GB (Hermes overhead only)
- **Local models (Ollama):** 4-12 GB (model size + Hermes overhead)

**Recommendation:** 8 GB RAM minimum for cloud models, 16 GB minimum for local models.

---

### Q: Can I switch models after initial setup?

**A:** Yes! Run `./hermes setup model` anytime to change providers or models.

---

### Q: Does Hermes work offline?

**A:** Partially:
- ✅ With Ollama (local models): Fully offline
- ❌ With cloud providers: Requires internet connection

---

### Q: Can I use Hermes for Bitcoin/Lightning development?

**A:** Absolutely! Hermes has:
- Terminal access (can run `bitcoin-cli`, `lightning-cli`, etc.)
- File operations (read/write wallet configs, scripts)
- Web browsing (fetch blockchain data, documentation)
- Code generation (write Lightning Network apps, wallet integrations)

**Caution:** Never paste private keys or seed phrases into cloud-based AI models!

---

### Q: How do I update Hermes?

**A:** Umbrel handles updates automatically:

1. Go to Umbrel App Store
2. Check for Hermes Agent updates
3. Click "Update" when available

**To force update:**

```bash
# Stop Hermes
sudo docker stop hermes-agent_gateway_1 hermes-agent_web_1 hermes-agent_app_proxy_1

# Pull latest image
sudo docker pull nousresearch/hermes-agent:latest

# Restart from Umbrel dashboard
```

---

### Q: Can I run Hermes on Umbrel Home (not Pro)?

**A:** Yes, but:
- Umbrel Home has less RAM (typically 8 GB vs Pro's 16 GB)
- Local models (Ollama) will be slower
- Cloud models (Anthropic) work fine
- Expect higher resource contention with other apps

---

### Q: Is Hermes better than GitHub Copilot?

**A:** Different use cases:

| Feature | Hermes Agent | GitHub Copilot |
|---------|--------------|----------------|
| **IDE Integration** | No | Yes (native) |
| **Autonomous Tasks** | Yes | No |
| **File Operations** | Yes | Limited |
| **Web Browsing** | Yes | No |
| **Cron Automation** | Yes | No |
| **Local Inference** | Yes (Ollama) | No |
| **Cost** | $0-30/mo | $10-19/mo |
| **Privacy** | Full control | GitHub servers |

**Verdict:** Hermes is for broader automation and autonomous work. Copilot is for in-editor code suggestions. Use both!

---

## Conclusion

You now have a fully functional Hermes Agent installation on your Umbrel device!

**What you've accomplished:**
- ✅ Installed Hermes Agent from Umbrel App Store
- ✅ Configured AI model provider (cloud or local)
- ✅ Fixed file permissions for stable operation
- ✅ Verified successful installation
- ✅ Understand cost and security implications

**Next steps:**
1. Explore Hermes capabilities with example prompts
2. Configure messaging platforms (optional)
3. Set up cron automation for recurring tasks
4. Integrate with other Umbrel apps (Bitcoin, Lightning, etc.)

---

## Community & Support

**Official Resources:**
- Hermes GitHub: https://github.com/NousResearch/hermes-agent
- Nous Research Discord: https://discord.gg/nousresearch
- Hermes Documentation: https://hermes-agent.nousresearch.com

**Umbrel Resources:**
- Umbrel Community: https://community.getumbrel.com
- Umbrel Telegram: https://t.me/getumbrel
- Umbrel GitHub: https://github.com/getumbrel

**Questions or Issues?**
- Check troubleshooting section first
- Search Nous Research Discord
- File GitHub issue with logs

---

## Changelog

**v1.0.0 (2026-04-21)**
- Initial release
- Covers Hermes Agent v0.9.0 (2026.4.13)
- Includes comprehensive troubleshooting from real-world deployment
- Tested on Umbrel Pro with Anthropic and Ollama providers

---

## License

This guide is provided under **CC BY-SA 4.0** (Creative Commons Attribution-ShareAlike 4.0 International).

You are free to:
- **Share** — copy and redistribute in any medium or format
- **Adapt** — remix, transform, and build upon the material

Under the following terms:
- **Attribution** — Credit the original author
- **ShareAlike** — Distribute your adaptations under the same license

---

## Author

Created by a self-hosting enthusiast after 3+ hours of real-world troubleshooting.

**Acknowledgments:**
- Nous Research team for Hermes Agent
- Umbrel team for the platform
- The Bitcoin/Lightning self-hosting community

---

**Happy coding with Hermes! 🚀**
