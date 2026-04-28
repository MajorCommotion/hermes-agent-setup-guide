# Hermes Agent Setup Guide for Umbrel

**Languages:** [English](README.md) | [한국어 (Korean)](README.ko.md)

---

**Complete installation and configuration guide for Hermes Agent on Umbrel**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Hermes Agent](https://img.shields.io/badge/Hermes-v0.9.0-blue.svg)](https://github.com/NousResearch/hermes-agent)
[![Platform: Umbrel](https://img.shields.io/badge/Platform-Umbrel-orange.svg)](https://getumbrel.com)

## 📖 Overview

This guide provides **step-by-step instructions** for installing and configuring **Hermes Agent** on Umbrel. It includes **solutions to common issues** discovered during real-world deployment and aims to get you up and running in **under an hour**.

### What is Hermes Agent?

**Hermes Agent** is an open-source autonomous AI agent developed by **Nous Research**. It provides:

- **27+ Tool Categories**: Code execution, file operations, web browsing, automation, smart home control
- **75+ Skills**: Pre-built capabilities (GitHub integration, data science, creative work, etc.)
- **Persistent Memory**: Remembers context across sessions
- **Multi-Provider Support**: Anthropic, OpenAI, Google, Ollama (local), and more
- **Terminal & Web UI**: Flexible interaction modes
- **Cron Automation**: Schedule recurring tasks
- **Subagent Spawning**: Parallel task execution

---

## 🎯 Who This Is For

- **Umbrel users** wanting to run an AI coding agent locally
- **Self-hosters** looking for alternatives to GitHub Copilot/Cursor
- **Privacy-conscious developers** seeking local AI inference
- **Automation enthusiasts** building autonomous workflows

---

## ✨ What You'll Accomplish

- ✅ Install Hermes Agent from Umbrel App Store
- ✅ Configure AI model provider (Anthropic, OpenRouter, Ollama)
- ✅ Fix common file permission issues
- ✅ Verify successful installation
- ✅ Understand cost implications
- ✅ Explore 27+ tool categories

**Time Required**: 30-60 minutes

---

## 🚀 Quick Start

### Prerequisites

1. **Umbrel Device** (Home or Pro)
   - Minimum 8 GB RAM (16 GB recommended)
   - 10+ GB free storage

2. **SSH Access** to your Umbrel device

3. **AI Provider Account** (choose ONE):
   - **Anthropic API Key** (Recommended) - $5+ credit
   - **OR OpenRouter** - Pay-as-you-go
   - **OR Ollama** (Local, free) - Requires Ollama app installed

### Installation Steps

1. **Install from Umbrel App Store**: Search "Hermes Agent" → Install
2. **Enable open access**: Fix "unauthorized users" warning (see guide)
3. **Configure AI provider**: Choose Anthropic, OpenRouter, or Ollama
4. **Fix file permissions**: Critical step to prevent config errors
5. **Test Hermes**: Send first message, verify response

**[Read the full guide →](./HERMES-AGENT-SETUP-GUIDE.md)**

---

## 🔧 Key Features

### Multi-Provider Support

| Provider | Cost | Quality | Privacy | Setup |
|----------|------|---------|---------|-------|
| **Anthropic (Claude)** | $$$ | Excellent | Low | Easy |
| **OpenRouter** | $-$$$ | Varies | Low | Easy |
| **Ollama (Local)** | Free | Good | High | Medium |
| **OpenAI** | $$$ | Excellent | Low | Easy |
| **Google Gemini** | $-$$ | Good | Low | Easy |

### Cost Estimates

**Typical monthly usage:**

- **Light** (10-20 interactions/day): $3-10/month
- **Moderate** (50-100 interactions/day): $10-30/month
- **Heavy** (200+ interactions/day): $30-100/month
- **Ollama (local)**: $0/month (privacy-first)

---

## 🛠️ Troubleshooting Included

This guide provides **real-world solutions** to common issues:

- ✅ HTTP 401 "invalid x-api-key"
- ✅ HTTP 404 "model not found"
- ✅ Permission denied errors
- ✅ "No user allowlists configured"
- ✅ Container won't start
- ✅ Slow responses with Ollama

Each issue includes:
- **Symptoms**: What you'll see
- **Causes**: Why it happens
- **Solution**: Step-by-step fix

---

## 📚 What's Inside

1. **Introduction**: What is Hermes Agent?
2. **Prerequisites**: Requirements and account setup
3. **Installation**: Umbrel App Store installation
4. **Initial Configuration**: Web UI access, open access setup
5. **Model Configuration**: Anthropic, OpenRouter, Ollama setup
6. **File Permission Fix**: Critical ownership fix
7. **Verification**: Test commands and capabilities
8. **Troubleshooting**: Common issues and solutions
9. **Cost Estimates**: Budget planning
10. **Next Steps**: Explore capabilities, automation, skills
11. **Security Considerations**: Network security, data privacy, backups
12. **FAQ**: Answers to common questions

**[Read the full guide →](./HERMES-AGENT-SETUP-GUIDE.md)**

---

## 💡 Use Cases

### Code Generation
```
Write a Python function to calculate Fibonacci numbers
```

### File Operations
```
Create a README.md file for a web scraper project
```

### Web Research
```
Find the latest Umbrel app releases
```

### Task Planning
```
Break down the task: "Deploy a Node.js app on Umbrel"
```

### Automation
```
Set up a cron job to check Bitcoin price daily
```

---

## 🔒 Security Considerations

### Network Security
- Hermes runs on port **18790** (local network only by default)
- **DO NOT expose to internet** without proper authentication
- API keys stored securely inside Docker container

### Data Privacy

**Cloud Providers (Anthropic, OpenAI)**:
- ❌ Prompts sent to provider servers
- ❌ May log/train on your data
- ⚠️ Avoid sensitive information (passwords, private keys)

**Ollama (Local)**:
- ✅ All inference on your device
- ✅ No data leaves your network
- ✅ Complete privacy and control

**Recommendation**: Use Ollama for sensitive tasks, cloud models for convenience.

---

## 🤝 Contributing

Found an issue? Have improvements? **Pull requests welcome!**

1. Fork this repo
2. Test your changes on Umbrel
3. Submit a pull request

---

## 📜 License

This guide is licensed under **CC BY-SA 4.0** (Creative Commons Attribution-ShareAlike 4.0 International).

You are free to:
- **Share**: Copy and redistribute
- **Adapt**: Remix and build upon

Under the following terms:
- **Attribution**: Credit the original author
- **ShareAlike**: Same license for adaptations

[Full license text](./LICENSE)

---

## 🙏 Acknowledgments

- **Nous Research Team**: For Hermes Agent
- **Umbrel Team**: For the platform
- **Self-Hosting Community**: For testing and feedback

---

## 📞 Support

- **Hermes GitHub**: https://github.com/NousResearch/hermes-agent
- **Nous Research Discord**: https://discord.gg/nousresearch
- **Umbrel Community**: https://community.getumbrel.com

---

## ⭐ Star This Repo

If this guide helped you get Hermes running on Umbrel, **please star this repo!**

---

**Version**: 1.0.0  
**Last Updated**: 2026-04-27  
**Author**: MajorCommotion  
**Based on**: Real deployment experience (3+ hours troubleshooting)
