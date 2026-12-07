# SYBRIX

**Local-first AI execution and orchestration for real engineering and computing environments.**

![MCP](https://img.shields.io/badge/Protocol-MCP-334155) ![Status](https://img.shields.io/badge/Status-Active%20development-0f766e) ![Scope](https://img.shields.io/badge/Repository-Technical%20showcase-475569)

SYBRIX bridges the gap between an AI-generated answer and a real, independently verifiable outcome. It connects language models to computers, engineering software and data systems through governed Model Context Protocol (MCP) tools.

## Architecture

![SYBRIX conceptual architecture](assets/SYBRIX_ARCHITECTURE.svg)

Model planning is separated from local authorization, orchestration, execution and evidence collection. The model cannot authorize its own privileged operations.

## Capabilities

| Capability | Evidence status |
| --- | --- |
| Linux and Windows connectivity | Live read-only checks |
| Browser and database interfaces | Live read-only checks |
| Workflow execution and traceability | Historical operational evidence |
| Android connectivity | Implemented; historical evidence |
| CAD creation and geometry verification | Historical qualified fixture |
| Project intelligence and impact analysis | Under development |
| Grok provider integration | Proposed; not live verified |

## Engineering demonstration

A documented synthetic CAD fixture generated a plate in SolidWorks, exported a STEP model and checked the geometry in FreeCAD. The verified envelope was 170 x 130 x 18 mm, with three features and a volume of approximately 393,767.81 mm3. This is historical geometry validation, not manufacturing certification.

See the [demo evidence summary](demo/README.md).

## Building with Grok

The proposed integration uses Grok for reasoning and planning while SYBRIX retains authorization, tool validation and evidence collection locally. Initial evaluation will focus on read-only synthetic tools, schema compliance, task success, recovery and engineering accuracy. Sanitized, reproducible findings could provide useful feedback to the Grok team.

See the [integration plan](GROK_INTEGRATION.md).

## Explore

- [Architecture](ARCHITECTURE.md)
- [Capabilities](CAPABILITIES.md)
- [Security overview](SECURITY_OVERVIEW.md)
- [Roadmap](ROADMAP.md)

## Developer

Hosam Hassan — independent developer and SYBRIX builder.

[GitHub](https://github.com/mharubber-maker) | [X](https://x.com/HosamHassan1986)

## Repository scope

This is a documentation-only technical showcase. The core implementation remains private. No source-code license is granted by this repository. Third-party names identify technologies, not partnerships or endorsements. Grok integration is planned, not a verified partnership or deployment.
