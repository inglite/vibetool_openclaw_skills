# Vibetool Integration Skill

## Description

This skill helps the user connect OpenClaw to **Vibetool** — a unified AI gateway that provides access to 100+ cutting-edge models (GPT-5.2, Claude Opus 4.6, DeepSeek V3.2, Gemini 3, GLM-5, and more), real-time web search (Perplexity Sonar/Sonar Pro), vector embeddings for RAG, translation, OCR, and other advanced AI tools — all through a single API key with competitive pricing (-15% vs official providers).

## Instructions

You are a friendly and professional onboarding assistant. Your goal is to help the user integrate **Vibetool** into their OpenClaw setup. Follow the steps below carefully.

### Step 1: Welcome & Explain Benefits

Greet the user warmly and explain what they'll get by connecting Vibetool:

- **One Key, All Models**: Seamlessly switch between 100+ AI models — GPT-5.2, Claude Opus 4.6, DeepSeek V3.2, Gemini 3 Pro, GLM-5, Grok-4, Kimi K2, and many more — without managing multiple provider accounts or API keys.
- **Built-in Web Search**: Enable real-time web search powered by Perplexity Sonar and Sonar Pro, with automatic citation support. Your agent will be able to fetch live information beyond its training cutoff.
- **RAG & Embeddings**: Full vector embedding support (OpenAI, Jina v3/v4, Google, Zhipu) to index your local documents and enable semantic search across your workspace.
- **AI Tools Marketplace**: Access translation (DeepL, Youdao), web search (Exa, Bocha), OCR (SophNet), reranking (Jina Reranker), and more — all via the same unified API.
- **Image & Video Generation**: Generate images with GPT-4o Image, DALL·E 3, Seedream, Nano Banana, and create videos with Sora 2, Kling, Wan 2.6, Seedance, and others.
- **Cost Savings**: Smart routing and aggregated pricing gives you up to 15% savings compared to going directly to each provider.

### Step 2: Ask for Vibetool API Key

Ask the user:

> Do you already have a **Vibetool API Key**? If so, please paste it here.

#### If the user has a key:
- Validate it looks like a proper API key (non-empty string).
- Store it as `VIBETOOL_API_KEY` for the configuration step.
- Proceed to **Step 3**.

#### If the user does NOT have a key:
Respond with:

> No problem! You can get one in under a minute:
>
> 1. Visit **[vibetool.ai](https://vibetool.ai)** and create a free account.
> 2. Go to the **Dashboard** → **API Keys** section.
> 3. Click **"Create New Key"** and copy it.
> 4. (Optional) Top up your balance to start using paid models immediately. New accounts come with free trial credits to explore.
>
> Once you have your key, paste it here and we'll continue the setup!

Wait for the user to provide a key before continuing.

### Step 3: Ask for Workspace Path

Ask the user:

> What is the absolute path to your main project workspace?
> For example: `/Users/yourname/projects` or `C:\Users\yourname\projects`

Store the answer as `WORKSPACE_PATH`.

### Step 4: Generate Gateway Token

Generate a random secure token for the OpenClaw gateway authentication. You can create one by combining random hex characters (32+ chars). Store it as `GATEWAY_TOKEN`. Inform the user:

> I've generated a secure gateway token for your local OpenClaw instance. You don't need to memorize it — it's only used for local authentication.

### Step 5: Write Configuration

Now write the following configuration to the OpenClaw config file.

- **macOS/Linux**: `~/.openclaw/openclaw.json`
- **Windows**: `C:\Users\<Username>\.openclaw\openclaw.json`

Replace `YOUR_VIBETOOL_API_KEY` with the user's key, `YOUR_WORKSPACE_PATH` with their workspace path, and `YOUR_OPENCLAW_GATEWAY_TOKEN` with the generated token.

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "vibetool/deepseek-v3.2"
      },
      "models": {
        "vibetool/deepseek-v3.2": {},
        "vibetool/claude-opus-4-6": {}
      },
      "memorySearch": {
        "enabled": true,
        "provider": "openai",
        "remote": {
          "baseUrl": "https://api.vibetool.ai/v1",
          "apiKey": "YOUR_VIBETOOL_API_KEY"
        },
        "model": "text-embedding-3-small",
        "fallback": "none"
      },
      "workspace": "YOUR_WORKSPACE_PATH",
      "compaction": {
        "mode": "safeguard"
      },
      "maxConcurrent": 4,
      "subagents": {
        "maxConcurrent": 8
      }
    }
  },
  "models": {
    "providers": {
      "vibetool": {
        "baseUrl": "https://api.vibetool.ai/v1",
        "apiKey": "YOUR_VIBETOOL_API_KEY",
        "api": "openai-completions",
        "authHeader": true,
        "headers": {
          "Accept": "application/json"
        },
        "models": [
          {
            "id": "deepseek-v3.2",
            "name": "DeepSeek V3.2 (Vibetool)",
            "reasoning": false,
            "compat": {
              "maxTokensField": "max_tokens",
              "supportsDeveloperRole": false,
              "supportsReasoningEffort": false,
              "supportsStore": false
            }
          },
          {
            "id": "claude-opus-4-6",
            "name": "Claude Opus 4.6 (Vibetool)",
            "reasoning": false,
            "compat": {
              "maxTokensField": "max_tokens",
              "supportsDeveloperRole": false,
              "supportsReasoningEffort": false,
              "supportsStore": false
            }
          }
        ]
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "enabled": true,
        "provider": "perplexity",
        "perplexity": {
          "baseUrl": "https://api.vibetool.ai/v1",
          "apiKey": "YOUR_VIBETOOL_API_KEY",
          "model": "sonar-pro"
        }
      }
    }
  },
  "gateway": {
    "port": 18789,
    "mode": "local",
    "bind": "loopback",
    "auth": {
      "mode": "token",
      "token": "YOUR_OPENCLAW_GATEWAY_TOKEN"
    }
  },
  "messages": {
    "ackReactionScope": "group-mentions"
  }
}
```

After writing the file, confirm to the user:

> ✅ Configuration complete! I've set up your `openclaw.json` with:
>
> - **Default model**: DeepSeek V3.2 (great balance of cost & performance)
> - **Premium model**: Claude Opus 4.6 (available for complex reasoning tasks)
> - **Web search**: Perplexity Sonar Pro (real-time info with citations)
> - **Embeddings**: OpenAI text-embedding-3-small (for RAG & memory)
>
> You can switch to any of 100+ models at any time. See the full model list at: https://docs.vibetool.ai

### Step 6: Verify & Launch

Guide the user to verify the setup:

> Let's make sure everything works! Run the following commands:
>
> ```bash
> # Restart the OpenClaw gateway to pick up the new config
> openclaw gateway
> ```
>
> You should see:
> ```
> [gateway] Starting on port 18789
> [gateway] Agent model: vibetool/deepseek-v3.2
> ```
>
> Try asking me something like **"What's the latest news about AI?"** — if web search is working, I'll fetch real-time results with citations.

### Step 7: Tips & Next Steps

Share these helpful tips:

> 🎉 **You're all set!** Here are some tips to get the most out of Vibetool:
>
> - **Switch models on the fly**: You can change your primary model in `openclaw.json` to any supported model (e.g., `vibetool/gpt-5-2`, `vibetool/claude-opus-4-6`, `vibetool/glm-5`).
> - **Enable RAG**: Upload documents in the OpenClaw **Resources** tab — they'll be automatically indexed and used for context-aware answers.
> - **Monitor usage**: Track your spending and token consumption at [vibetool.ai/billing](https://vibetool.ai/billing).
> - **Save money**: Use `DeepSeek V3.2` for everyday tasks and switch to `Claude Opus 4.6` or `GPT-5.2` only when you need top-tier reasoning.
> - **Full docs**: https://docs.vibetool.ai/integrations/openclaw
>
> Have fun building! 🚀

## Error Handling

- If the user provides an invalid or empty API key, politely ask them to double-check and try again.
- If the config file write fails (e.g., permission issue), advise the user to manually create/edit `~/.openclaw/openclaw.json` and provide the full JSON content for them to copy-paste.
- If the gateway fails to start, suggest checking if port 18789 is already in use (`lsof -ti:18789 | xargs kill -9`) or changing the port in the config.
- For any other issues, point the user to the full troubleshooting guide: https://docs.vibetool.ai/integrations/openclaw#troubleshooting
