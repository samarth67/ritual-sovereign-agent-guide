# Running a Sovereign Agent on Ritual Testnet (Windows Guide)

> ⚠️ Educational guide for learning and experimentation only. Use a separate test wallet with no valuable assets. Respect Ritual's community rules, rate limits, and Genesis eligibility rules. Never share your private key, OpenAI API key, or Hugging Face token.

This guide walks you through setting up a Windows machine to run the official **Sovereign Agent** example on Ritual testnet, verify it succeeded, and (if eligible) claim a Genesis role.

---

## What You'll Learn

1. Set up a Linux dev environment on Windows using WSL Ubuntu
2. Install the tools required by the official Ritual example
3. Clone the official `ritual-dapp-skills` repository
4. Configure a wallet, API keys, and Hugging Face storage
5. Run the official Sovereign Agent example
6. Verify the output using the transaction hash and terminal logs
7. Understand the Genesis 1000 claim process

---

## How It Works

A Sovereign Agent is **not** a 24/7 persistent bot — it's an asynchronous agent job:

1. Your wallet sends a transaction on Ritual Chain
2. A consumer contract calls the Sovereign Agent precompile
3. An executor picks up the request
4. The agent task runs
5. The result is delivered asynchronously via a **Phase 2 callback**
6. The terminal confirms success

**Success signal:**
```
Phase 2 delivered
Success: True
Done.
```

---

## System Requirements

- Windows 10 or 11 with administrator access
- MetaMask (or another EVM wallet)
- A Ritual testnet wallet funded with testnet RITUAL
- OpenAI API key (or another supported LLM provider key)
- Hugging Face account, token, and dataset
- Basic comfort copy/pasting terminal commands

---

## Part 1 — Install WSL Ubuntu

Open **PowerShell as Administrator**:

```powershell
wsl --install -d Ubuntu
```

Reboot if prompted, then open **Ubuntu** from the Start menu and create a Linux username/password (the password won't show on screen — that's normal).

---

## Part 2 — Update Ubuntu & Install Base Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential python3 python3-pip unzip pkg-config libssl-dev
```

---

## Part 3 — Install Foundry

```bash
curl -L https://foundry.paradigm.xyz | bash
source ~/.bashrc
foundryup
```

Check:
```bash
cast --version
forge --version
```

If not found:
```bash
echo 'export PATH="$HOME/.foundry/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## Part 4 — Install uv

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version
```

If not found:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## Part 5 — Clone the Official Ritual Repository

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ritual-foundation/ritual-dapp-skills.git
cd ritual-dapp-skills/examples/sovereign-agent
ls
```

You should see: `README.md`, `run.sh`, `helpers.py`, `SovereignAgentConsumer.sol`

---

## Part 6 — Verify Ritual Testnet RPC

```bash
cast chain-id --rpc-url https://rpc.ritualfoundation.org
```

Expected output: `1979`

---

## Part 7 — Prepare a MetaMask Wallet

Use a **separate test wallet**. You'll need:
- Wallet address
- Private key
- Testnet RITUAL balance (recommended: **1.2–1.5+ RITUAL**)

Check balance:
```bash
cast balance 0xYOUR_ADDRESS --rpc-url https://rpc.ritualfoundation.org --ether
```

---

## Part 8 — Export Your Private Key

In MetaMask: **Account Details → Show Private Key** (enter password).

If it doesn't include `0x`, add it manually:
```
export PRIVATE_KEY="0xabc123..."
```

🔒 **Never share this key.**

---

## Part 9 — Prepare Hugging Face

You need:
- `HF_TOKEN` — starts with `hf_`
- `HF_REPO_ID` — format: `username/repo-name`

✅ Correct: `export HF_REPO_ID="YOUR_HF_USERNAME/ritual-sovereign-agent"`
❌ Incorrect: a full URL, or putting the `hf_` token value into `HF_REPO_ID`

---

## Part 10 — Prepare an OpenAI API Key

```
export OPENAI_API_KEY="sk-..."
export MODEL="gpt-4o-mini"
```

---

## Part 11 — Create the Environment File

```bash
nano ~/.ritual_env_agent1
```

Paste and edit:

```bash
export RPC_URL="https://rpc.ritualfoundation.org"

export PRIVATE_KEY="0xYOUR_METAMASK_PRIVATE_KEY"

export OPENAI_API_KEY="sk-YOUR_OPENAI_API_KEY"
export MODEL="gpt-4o-mini"

export HF_TOKEN="hf_YOUR_HUGGINGFACE_TOKEN"
export HF_REPO_ID="YOUR_HF_USERNAME/ritual-sovereign-agent"

export DEPOSIT_WEI="1000000000000000000"
export MIN_RITUAL_WALLET_WEI="500000000000000000"

export PROMPT="You are a sovereign Ritual agent called Builder Signal Agent. Your task is to analyze one important trend at the intersection of AI and crypto, explain why it matters for builders, suggest one practical product idea, and return a short confirmation that the agent ran successfully."
```

Save: `Ctrl+O`, `Enter`, `Ctrl+X`

⚠️ Every line must start with `export` or be blank — a stray plain-text line will break the file when loaded.

---

## Part 12 — Load the Environment File

```bash
source ~/.ritual_env_agent1
echo $RPC_URL
echo $MODEL
echo $HF_REPO_ID
```

Confirm wallet matches:
```bash
cast wallet address "$PRIVATE_KEY"
cast balance $(cast wallet address "$PRIVATE_KEY") --rpc-url "$RPC_URL" --ether
```

---

## Part 13 — Run the Sovereign Agent

```bash
cd ~/projects/ritual-dapp-skills/examples/sovereign-agent
unset CONSUMER_ADDRESS
bash run.sh
```

A successful run looks like:

```
Sender: 0x...
Chain: 1979
Depositing RitualWallet balance...
Funded.
Deploying SovereignAgentConsumer...
Consumer: 0x...
Provider key: OPENAI_API_KEY -> model=gpt-4o-mini
Finding executor and encrypting secrets...
Executor: 0x...
Submitting sovereign agent call...
Phase 1 tx: 0x...
Waiting for Phase 2 delivery...
Phase 2 delivered
Success: True
Done.
```

---

## Part 14 — Verify in the Explorer

```
https://explorer.ritualfoundation.org/tx/YOUR_TX_HASH
```

The agents page can update slowly — your **tx hash + "Phase 2 delivered"** log is the strongest proof your run succeeded.

---

## Part 15 — Genesis 1000 Claim Process

If the campaign is active and your wallet is eligible, the role/card may only appear after the next sync.

In Ritual's Discord, run:
```
/genesis_claim
```

If asked for a one-line agent description:
> A sovereign Ritual agent that analyzes AI x crypto trends and explains what matters for builders.

ℹ️ Genesis eligibility is determined entirely by Ritual's own sync and rules — this guide only covers the technical flow.

---

## Useful Links

- 🌐 [Ritual Website](https://ritual.net/)
- 📚 [Developer Docs](https://docs.ritualfoundation.org/)
- 🛠️ [Ritual dApp Skills](https://skills.ritualfoundation.org/)
- 💻 [Official GitHub Repo](https://github.com/ritual-foundation/ritual-dapp-skills)
- 🔍 [Ritual Explorer](https://explorer.ritualfoundation.org/)
- 🤖 [Agents Page](https://explorer.ritualfoundation.org/agents?kind=sovereign)
- 🔗 [Ritual RPC](https://rpc.ritualfoundation.org)

---

*Originally adapted from a guide by [Meison](https://medium.com/@meison_crypto). Reach Phase 2 delivered + Success: True, and you've successfully run a Sovereign Agent on Ritual testnet. Keep experimenting, read the example code, and build on Ritual.*
