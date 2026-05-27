# ZOLOZ AI Tools

Agent skills for ZOLOZ product integration and support. These tools are designed for skill-compatible AI coding agents such as Claude Code, Codex/OpenAI agents, Cursor, OpenCode, and similar developer assistants.

## What's Included

### zoloz-support

`zoloz-support` turns an AI coding agent into a ZOLOZ product and integration assistant. It provides:

- **Product guidance**: Real ID, Connect, Face Capture, Face Compare, ID Recognition, ID Network, NFC Reader, CN Authority, AML, RealDoc, GeoTrust Locator, and related ZOLOZ products.
- **Integration support**: Android, iOS, H5, PC, Flutter, React Native, HarmonyOS, and pure API mode, with Public/Private Key or AK/SK authentication.
- **API troubleshooting**: request signing, encryption, initialization, `checkresult`, result status, error codes, and environment mismatch issues.
- **SDK guidance**: `metaInfo`, `clientCfg`, `ZLZFacade`, `ZLZRequest`, `ZLZResponse`, and common callback flows.
- **Portal operations**: credentials, Case Search, UI configuration, blacklist management, dashboards, and operational checks.
- **Product selection and pricing support**: product comparison, scenario fit, billing concepts, and purchase guidance.

The skill guides the agent to answer from official ZOLOZ documentation and relevant GitHub examples instead of relying only on model memory.

## Installation

### Recommended: Skills CLI

Install into the current project:

```bash
npx skills add zoloz-pte-ltd/zoloz-ai-tools --skill zoloz-support -y
```

Install globally for your user:

```bash
npx skills add zoloz-pte-ltd/zoloz-ai-tools --skill zoloz-support -g -y
```

Install for specific agents, for example Claude Code and Codex:

```bash
npx skills add zoloz-pte-ltd/zoloz-ai-tools --skill zoloz-support --agent claude-code codex -y
```

List the skills available in this repository without installing:

```bash
npx skills add zoloz-pte-ltd/zoloz-ai-tools --list
```

### Manual Installation

Clone the repository:

```bash
git clone https://github.com/zoloz-pte-ltd/zoloz-ai-tools.git
```

Install for Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R zoloz-ai-tools/skills/zoloz-support ~/.claude/skills/zoloz-support
```

Install for Codex/OpenAI agents:

```bash
mkdir -p ~/.codex/skills
cp -R zoloz-ai-tools/skills/zoloz-support ~/.codex/skills/zoloz-support
```

Install at project level for agents that read project skills:

```bash
mkdir -p .agents/skills
cp -R zoloz-ai-tools/skills/zoloz-support .agents/skills/zoloz-support
```

For other tools, copy `skills/zoloz-support` into that tool's skill directory.

## Usage

Once installed in a compatible agent, the skill should trigger automatically when you mention ZOLOZ-related topics. If your agent does not support automatic skill triggering, explicitly ask it to use the `zoloz-support` skill.

Example prompts:

```text
How do I integrate Real ID on Android using AK/SK authentication?

What's the difference between Connect and Real ID for bank account opening?

My checkresult API returns SYSTEM_ERROR with status I. What should I do?

How do I set up H5 eKYC in a pure web app without a native app?

我要接入 AML 反洗钱筛查，Java 后端怎么调用 Screen API？
```

Trigger topics include: ZOLOZ, eKYC, Real ID, Connect, Face Capture, Face Compare, ID Recognition, ID Network, NFC Reader, CN Authority, AML, Deeper, RealDoc, GeoTrust Locator, gateway signing, `checkresult`, initialize API, `metaInfo`, `ZLZFacade`, `ZLZRequest`, and ZOLOZ Portal.

## Data Sources

| Source | URL | Purpose |
| --- | --- | --- |
| Documentation sitemap | https://docs.zoloz.com/zoloz/llms.txt | Official ZOLOZ documentation index |
| Java API SDK | https://github.com/zoloz-pte-ltd/zoloz-api-sdk | Gateway signing and encryption library |
| Integration examples | https://github.com/zoloz-pte-ltd/zoloz-integration-examples | Server-side examples for ZOLOZ products |
| Android demo | https://github.com/zoloz-pte-ltd/zoloz-demo-android | Android SDK demo app |
| iOS demo | https://github.com/zoloz-pte-ltd/zoloz-demo-ios | iOS SDK demo app |
| HarmonyOS demo | https://github.com/zoloz-pte-ltd/zoloz-demo-harmonyOS | HarmonyOS SDK demo app |

## Requirements

- A skill-compatible AI coding agent, such as Claude Code, Codex/OpenAI agents, Cursor, or OpenCode.
- Node.js/npm for the `npx skills add` installation path.
- Internet access when the agent needs to fetch `docs.zoloz.com` pages at runtime.
