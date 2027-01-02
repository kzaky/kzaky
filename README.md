# Khaled Zaky

Senior Director, AI Model & Agent Evaluation Platform at [@rbc](https://github.com/rbc). I build platforms for governing and evaluating AI. Before this role I led agentic AI platform engineering at RBC's [@BorealisAI](https://github.com/BorealisAI).

Earlier I was a Senior Product Manager (Technical) at [@aws](https://github.com/aws) on [AWS Identity](https://aws.amazon.com/identity/): sign-in security, MFA and passkeys for AWS IAM. I teach product management and AI at [BrainStation](https://www.coursereport.com/blog/learn-from-a-real-product-manager-at-brainstation-khaled-zaky).

I write about governing and evaluating AI agents, and about agent identity, at [khaledzaky.com](https://khaledzaky.com). Several posts come with working code I built to test the idea.

On the side, I maintain two [Homebridge](https://homebridge.io) plugins that run in my own house.

## Plugins I maintain

Both are [certified by Homebridge](https://github.com/homebridge/plugins/wiki/Certified-by-Homebridge) and live in the [@homebridge-plugins](https://github.com/homebridge-plugins) organization. I built and test them on my own thermostat and pool.

| Plugin | What it does | Status |
|---|---|---|
| [homebridge-carrier-infinity-plus](https://github.com/homebridge-plugins/homebridge-carrier-infinity-plus) | Carrier Infinity and Bryant Evolution thermostats in Apple Home. My maintained fork of homebridge-carrier-infinity. Starts in view-only mode, and reports a change as done only after Carrier accepts it. | [![npm](https://img.shields.io/npm/v/%40homebridge-plugins%2Fhomebridge-carrier-infinity-plus)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-carrier-infinity-plus) [![downloads](https://img.shields.io/npm/dw/%40homebridge-plugins%2Fhomebridge-carrier-infinity-plus)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-carrier-infinity-plus) [![verified](https://img.shields.io/badge/homebridge-verified-491F59)](https://github.com/homebridge/plugins) |
| [homebridge-omnilogic-pool](https://github.com/homebridge-plugins/homebridge-omnilogic-pool) | Hayward OmniLogic pool and spa controllers in Apple Home: heaters, pumps, lights and sensors, plus a pool page. | [![npm](https://img.shields.io/npm/v/%40homebridge-plugins%2Fhomebridge-omnilogic-pool)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-omnilogic-pool) [![downloads](https://img.shields.io/npm/dw/%40homebridge-plugins%2Fhomebridge-omnilogic-pool)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-omnilogic-pool) [![verified](https://img.shields.io/badge/homebridge-verified-491F59)](https://github.com/homebridge/plugins) |

## Experiments behind the posts

Each repo is the working code for something I wrote about.

| Repo | What it is | Post |
|---|---|---|
| [software-factory-starter](https://github.com/kzaky/software-factory-starter) | A software factory on GitHub. Agents plan, build and review. Plain scripts with no model in them decide what may merge and deploy. | [How I wired my software factory](https://khaledzaky.com/blog/how-i-wired-my-software-factory/) |
| [send-my-agent](https://github.com/kzaky/send-my-agent) | A demo airline site and test harness for sending an AI agent to book a flight, with hidden text on each page to test prompt injection. | [Your Customer Sent an Agent. Your Website Called It a Bot.](https://khaledzaky.com/blog/your-customer-sent-an-agent-your-website-called-it-a-bot/) |
| [shaper-eval](https://github.com/kzaky/shaper-eval) | A 20-mission test of how well a model turns a plain-English request into a bounded set of permissions. Results and a 45-minute protocol included. | [The Agent Stayed in Scope. My Definition of Scope Didn't.](https://khaledzaky.com/blog/the-agent-stayed-in-scope-my-definition-of-scope-didnt/) |
| [freshcart-agent](https://github.com/kzaky/freshcart-agent) | A demo analyst agent and the verification gate that catches the one claim it made up. Built for a BrainStation workshop. | |
| [khaledzaky.com](https://github.com/kzaky/khaledzaky.com) | The source for my site: an Astro site, plus the AI blog agent (AWS Lambda, Step Functions, Bedrock) that drafts and gates posts. | [My Blogging Agent Rejects Its Own Drafts](https://khaledzaky.com/blog/my-blogging-agent-rejects-its-own-drafts/) |

## Upstream contributions

- [dgreif/ring #1746](https://github.com/dgreif/ring/pull/1746): keep the 2FA code out of the Homebridge UI server log. Merged.
- [mlflow/mlflow #29694](https://github.com/mlflow/mlflow/issues/29694): a proposal to run judge-free built-in scorers in automatic evaluation. Open, and I have offered to build it.

## Identity and standards work

This work dates from my time at AWS, where I represented Amazon at the FIDO Alliance and W3C. I no longer hold those seats.

- [@fido-alliance](https://github.com/fido-alliance): the board, and the Enterprise Deployment, Consumer Deployment and Government Deployment working groups. Author of ["Replacing Password-Only Authentication with Passkeys in the Enterprise"](https://fidoalliance.org/white-paper-replacing-password-only-authentication-with-passkeys-in-the-enterprise/) (2023) and ["FIDO Attestation: Enhancing Trust, Privacy, and Interoperability in Passwordless Authentication"](https://fidoalliance.org/fido-attestation-enhancing-trust-privacy-and-interoperability-in-passwordless-authentication/) (2024, with three co-editors).
- [@w3c](https://github.com/w3c): the Web Authentication Working Group and the WebAuthn Adoption Community Group.
- [@passkeydeveloper](https://github.com/passkeydeveloper): early content for passkeys.dev, written with industry peers to teach developers about passkeys. I brought Amazon's and AWS's view as a large relying party, with feedback on passkey UX and security.
- [@IDPros](https://github.com/IDPros): co-author, with Dean H. Saxe, of ["Multi-factor Authentication"](https://bok.idpro.org/article/id/92/) in the IDPro Body of Knowledge (2022).

## Most read

- [Delegation Is the Real Identity Problem in Agentic AI](https://khaledzaky.com/blog/delegation-is-the-real-identity-problem-in-agentic-ai/)
- [Why Agentic AI Needs a Platform Mindset, Not Just Better Prompts](https://khaledzaky.com/blog/why-agentic-ai-needs-a-platform-mindset/)
- [Agents Are Not Software](https://khaledzaky.com/blog/agents-are-not-software/)
- [The IETF is now working on agent authentication. Here is what that means.](https://khaledzaky.com/blog/the-ietf-is-now-working-on-agent-authentication-here-is-what-that-means/)

New posts are at [khaledzaky.com/blog](https://khaledzaky.com/blog/).

## Support

The plugins are free. If one of them saved you time, you can chip in through [GitHub Sponsors](https://github.com/sponsors/kzaky) or [Ko-fi](https://ko-fi.com/kzaky).

## Find me

[khaledzaky.com](https://khaledzaky.com) · [About](https://khaledzaky.com/about/) · [LinkedIn](https://linkedin.com/in/khaledzaky) · [X](https://twitter.com/iamkhaledzaky)

These are personal projects, built on my own time. None were built for my employer or with its equipment, accounts or tools, and the views are my own. My university projects from 2013 are [archived here](https://github.com/kzaky?tab=repositories&type=archived).
