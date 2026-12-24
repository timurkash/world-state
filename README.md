# Internal Documentation

This repository provides a structured knowledge base for understanding and evolving a complex information-intelligence and probabilistic forecasting system.

It brings together the system overview, domain model and glossary, architecture, data flows, APIs, infrastructure, diagrams, research notes, open questions, and development methodology.

The documentation connects the conceptual model with the actual implementation while keeping different levels of certainty explicit:

- **Confirmed facts** describe behavior verified in the implementation or authoritative sources.
- **Working models** capture interpretations that still require validation.
- **Hypotheses and target vision** describe possible directions, not existing capabilities.
- **Proposals** document potential changes and do not become decisions until approved.

The repository is a living map of the system: it supports shared understanding, technical investigation, architectural decisions, and controlled evolution. The implementation remains the source of truth for current system behavior.

## Architecture

Documents the system's logical contours, application structure, runtime, workers, integrations, APIs, infrastructure, and end-to-end data flows. It explains how the major processing areas interact, including knowledge formation, forecasting, trajectory analysis, signal analysis, and related capabilities. Architecture notes distinguish the current implementation from target-state designs and migration proposals.

## Domain Model

Describes the core concepts, entities, relationships, states, and lifecycle semantics used by the system. The domain model is supported by a logical database schema derived from migrations and a shared glossary. It distinguishes real-world entities, information claims and evidence, signals, forecasts, trajectories, and other analytical constructs. Database structure and domain meaning are documented separately.

## Technical Research

Collects engineering investigations, implementation walkthroughs, architecture reviews, mathematical research, and improvement proposals. Topics include probabilistic methods, forecasting quality and calibration, workflow orchestration, data storage and contracts, observability, provenance, analytics engineering, and AI-assisted processing. Research findings, risks, hypotheses, and proposed changes are not presented as approved decisions unless formally confirmed.

## Diagrams

Provides visual representations of architecture, domain relationships, component boundaries, and end-to-end workflows. Diagrams are maintained alongside the relevant Markdown documentation so that each visual model has explanatory context. They are conceptual or implementation-oriented as explicitly stated; a logical contour must not automatically be interpreted as a separate service, bounded context, or database.

## Open Questions

Tracks unresolved questions about domain semantics, data sources, processing behavior, API contracts, architecture, and operational constraints. Each question has a status:

- **OPEN** — no confirmed answer is available.
- **IN PROGRESS** — investigation or discussion is underway.
- **CONFIRMED** — the answer has been validated by an authoritative source or the system owner.

Confirmed answers should be moved into the relevant domain or technical documentation so that the open-question register remains focused on unresolved matters.
