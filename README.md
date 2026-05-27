# ZOLOZ Support Skills

`zoloz-support` is an agent skill for ZOLOZ product integration and support. It helps skill-compatible AI coding agents answer practical ZOLOZ questions with official documentation and implementation examples.

Use it when you need help with:

- Choosing the right ZOLOZ product for an eKYC, biometric verification, OCR, AML, or risk-control scenario.
- Integrating ZOLOZ into Android, iOS, H5, PC, Flutter, React Native, HarmonyOS, or server-side API workflows.
- Understanding API flows such as initialize, `checkresult`, signing, encryption, idempotency, result handling, and error codes.
- Working with SDK concepts such as `metaInfo`, `clientCfg`, `ZLZFacade`, `ZLZRequest`, `ZLZResponse`, and callbacks.
- Troubleshooting environment, credential, signature, status, and Portal operation issues.
- Comparing products, planning rollout steps, and preparing customer-facing integration guidance.

The skill responds in the user's language. Ask in English, Chinese, Bahasa Indonesia, Vietnamese, Thai, Malay, or another language, and the agent should answer in that same language while keeping API names, SDK classes, parameters, and error codes in their original form.

Supported ZOLOZ topics include Real ID, Connect, Face Capture, Face Compare, ID Recognition, ID Network, NFC Reader, CN Authority, AML, Deeper, RealDoc, GeoTrust Locator, ZOLOZ Portal, and related integration topics.

The skill guides the agent to answer from official ZOLOZ documentation and relevant GitHub examples instead of relying only on model memory.

## Installation

### Claude Code

Install globally for Claude Code:

```bash
npx skills add https://github.com/zoloz-pte-ltd/zoloz-ai-tools/tree/master/skills/zoloz-support --agent claude-code --global --copy --yes
```

This installs the skill at `~/.claude/skills/zoloz-support`. If Claude Code was already running and the `~/.claude/skills` directory did not exist before installation, start a new Claude Code session before using the skill.

To install only for the current project, run this from the project root:

```bash
npx skills add https://github.com/zoloz-pte-ltd/zoloz-ai-tools/tree/master/skills/zoloz-support --agent claude-code --copy --yes
```

This installs the skill at `.claude/skills/zoloz-support` in the current project.

### Other Agents

Install globally for Codex/OpenAI agents:

```bash
npx skills add https://github.com/zoloz-pte-ltd/zoloz-ai-tools/tree/master/skills/zoloz-support --agent codex --global --copy --yes
```

Install for multiple agents:

```bash
npx skills add https://github.com/zoloz-pte-ltd/zoloz-ai-tools/tree/master/skills/zoloz-support --agent claude-code codex --global --copy --yes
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

Once installed in a compatible agent, the skill should trigger automatically when you mention ZOLOZ-related topics. In Claude Code, you can also invoke it directly with `/zoloz-support`.

Example prompts:

```text
How do I integrate Real ID on Android using AK/SK authentication?

What's the difference between Connect and Real ID for bank account opening?

My checkresult API returns SYSTEM_ERROR with status I. What should I do?

How do I set up H5 eKYC in a pure web app without a native app?

我要接入 AML 反洗钱筛查，Java 后端怎么调用 Screen API？

Bagaimana cara mengintegrasikan ZOLOZ Real ID untuk onboarding pengguna di Indonesia?

Tôi nên dùng Real ID hay Face Compare cho quy trình eKYC tại Việt Nam?

ในไทยควรใช้ Connect หรือ Real ID สำหรับการเปิดบัญชีธนาคารออนไลน์?

Bagaimana saya boleh menyemak ralat tandatangan gateway untuk integrasi AK/SK?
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
