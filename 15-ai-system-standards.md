# 15 — AI, LLM and Agent System Standards

Document purpose, users, model/provider, data inputs/outputs, tools, autonomy, limitations, foreseeable harms, human oversight and accountable owner. Classify risk by impact, not model size. Do not use AI for high-impact decisions without accountable human/domain review.

## Data and privacy
Do not send confidential or personal data to a model provider until terms, retention, training use, location, access and contractual protections are assessed. Minimise/redact inputs. Keep secrets out of prompts and logs.

## Prompt and tool security
Treat user content, retrieved documents, webpages and tool outputs as untrusted data. Defend against prompt injection and data exfiltration. Separate instructions from retrieved content. Give agents narrow tool permissions and scoped credentials. Require approval for consequential actions.

## Output quality
Validate structured output against schemas. Verify facts and calculations before consequential use. State uncertainty and limitations. Fluency is not proof. Maintain domain-specific evaluation sets and monitor after model/prompt changes.

## Human control
Require confirmation for payments, financial commitments, account deletion, external publication, permission changes and other irreversible/high-impact actions unless separately approved controls justify automation. Provide override/stop mechanisms and audit trails.

## Evaluation and governance
Test accuracy, robustness, bias, privacy leakage, prompt injection, tool misuse, refusal behaviour and recovery. Track model/provider versions, prompts, configuration, evaluations, cost, latency and incidents. Maintain an AI system record of intended/prohibited use, data, evaluations, oversight and limitations. Follow applicable law and contracts; this is not a compliance certification.
