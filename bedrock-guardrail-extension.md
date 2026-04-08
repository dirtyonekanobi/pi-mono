# Bedrock Guardrail Extension for PI

This document describes a production-friendly way to apply AWS Bedrock Guardrails to PI requests via a PI extension, using environment variables for configuration.

## Extension file

Save this as either:

- project-local: `.pi/extensions/bedrock-guardrail.ts`
- global: `~/.pi/agent/extensions/bedrock-guardrail.ts`

```ts
import type { ExtensionAPI } from "@mariozechner/pi-coding-agent";

function getOptionalEnv(name: string): string | undefined {
	const value = process.env[name]?.trim();
	return value ? value : undefined;
}

export default function (pi: ExtensionAPI) {
	pi.on("before_provider_request", (event) => {
		const payload = event.payload as Record<string, unknown>;

		// Bedrock Converse / ConverseStream payloads use modelId.
		if (typeof payload.modelId !== "string") return;

		const guardrailIdentifier = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_ID");
		const guardrailVersion = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_VERSION");

		// Disabled unless both required vars are set.
		if (!guardrailIdentifier || !guardrailVersion) return;

		const trace = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_TRACE") ?? "enabled";
		const streamProcessingMode = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_STREAM_MODE") ?? "sync";

		return {
			...payload,
			guardrailConfig: {
				guardrailIdentifier,
				guardrailVersion,
				trace,
				streamProcessingMode,
			},
		};
	});
}
```

## Environment variables

Set these before launching `pi`:

```bash
export AWS_BEDROCK_GUARDRAIL_ID="gr-abc123def456"
export AWS_BEDROCK_GUARDRAIL_VERSION="DRAFT"
```

Optional:

```bash
export AWS_BEDROCK_GUARDRAIL_TRACE="enabled"          # disabled | enabled | enabled_full
export AWS_BEDROCK_GUARDRAIL_STREAM_MODE="sync"       # sync | async
```

Then run:

```bash
pi
```

Or for one-off testing:

```bash
AWS_BEDROCK_GUARDRAIL_ID="gr-abc123def456" \
AWS_BEDROCK_GUARDRAIL_VERSION="DRAFT" \
pi
```

## Recommended shell profile setup

Add to `~/.zshrc` or `~/.bashrc`:

```bash
export AWS_BEDROCK_GUARDRAIL_ID="gr-abc123def456"
export AWS_BEDROCK_GUARDRAIL_VERSION="1"
export AWS_BEDROCK_GUARDRAIL_TRACE="enabled"
export AWS_BEDROCK_GUARDRAIL_STREAM_MODE="sync"
```

Reload shell:

```bash
source ~/.zshrc
```

## Quick verification option

If you want lightweight logging during rollout, use this version instead:

```ts
import { appendFileSync, mkdirSync } from "node:fs";
import { dirname, join } from "node:path";
import type { ExtensionAPI } from "@mariozechner/pi-coding-agent";

function getOptionalEnv(name: string): string | undefined {
	const value = process.env[name]?.trim();
	return value ? value : undefined;
}

export default function (pi: ExtensionAPI) {
	const logFile = join(process.cwd(), ".pi", "bedrock-guardrail.log");
	mkdirSync(dirname(logFile), { recursive: true });

	pi.on("before_provider_request", (event) => {
		const payload = event.payload as Record<string, unknown>;
		if (typeof payload.modelId !== "string") return;

		const guardrailIdentifier = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_ID");
		const guardrailVersion = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_VERSION");
		if (!guardrailIdentifier || !guardrailVersion) return;

		const trace = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_TRACE") ?? "enabled";
		const streamProcessingMode = getOptionalEnv("AWS_BEDROCK_GUARDRAIL_STREAM_MODE") ?? "sync";

		const nextPayload = {
			...payload,
			guardrailConfig: {
				guardrailIdentifier,
				guardrailVersion,
				trace,
				streamProcessingMode,
			},
		};

		appendFileSync(
			logFile,
			`${new Date().toISOString()} guardrail applied to modelId=${String(payload.modelId)}\n`,
			"utf8",
		);

		return nextPayload;
	});
}
```

## Testing the CLI extension method

1. Create the extension in `.pi/extensions/bedrock-guardrail.ts` or `~/.pi/agent/extensions/bedrock-guardrail.ts`.
2. Set the required environment variables.
3. Start `pi`.
4. Select a Bedrock model with `/model` if needed.
5. Send a simple prompt such as `say hello in one sentence`.
6. If using the logging version, inspect `.pi/bedrock-guardrail.log`.
7. Optionally use an invalid guardrail ID once to confirm Bedrock rejects the request, proving the field reached AWS.

## Notes

- If the env vars are unset, the extension does nothing.
- This affects only Bedrock requests.
- If you use non-Bedrock models in the same PI session, they are untouched.
- If the extension is in an auto-discovered extensions directory, you can update it and run `/reload` inside PI.
