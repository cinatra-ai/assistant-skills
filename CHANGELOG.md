# Changelog

All notable changes to this extension are documented here. This project adheres
to [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.1.4
- The chat-agent-authoring skill states that an agent step names a model only when it needs that one, and no longer says that every llm-bridge step must declare a model or fails at run time.

## 0.1.3
- The chat-agent-authoring skill states that each subflow agent is declared as a dependency with kind agent and that the chat and the author agent name the installed agent with its inputs and outputs without writing its steps; it no longer names the confirmation error code that no tool returns.

## 0.1.2
- Added a chat-extension-discovery skill (discovery ladder, installability buckets, scoped result language) and routed installability/availability questions to it, so the assistant no longer wrongly answers that no extensions exist.

## 0.1.1
- Version bump for the marketplace release.

## 0.1.0
- Initial release of the Cinatra chat assistant skills bundle.
