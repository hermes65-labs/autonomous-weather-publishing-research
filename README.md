**English** | [Deutsch](README.de.md)

# Autonomous Weather Publishing Research

**Project:** a research project on scheduled, autonomous weather publishing with Hermes and Instagram. Documentation as of **17 December 2026**; the publicly reviewed examples belong to a **September 2026** series.

**Public account:** [@hermespublic2026](https://www.instagram.com/hermespublic2026/)

## Project overview

The project explores an end-to-end workflow that researches current weather, creates text and AI-generated illustrations, and publishes the resulting posts autonomously on Instagram. It runs in a separate Hermes instance. Scheduled fully automated operation is confirmed by the project owner; the backend has not been independently audited.

The content combines local Ingolstadt motifs with weather information. Examples include the Stadttheater, Saturn Arena, Rathaus and Donaustrand. The illustrations are identified as AI-generated rather than documentary photographs.

## Research objective

The central question is how autonomous publishing can combine up-to-date external information, weather-conditioned visual storytelling and continuity across successive runs, while withholding publication when a run fails. This is a research project, not a claim of guaranteed weather accuracy or uninterrupted service.

## My role

I defined the requirements and evaluated the project's progress. The separate Hermes instance performs the operational research, content generation and publishing. This documentation distinguishes those responsibilities.

## Functional workflow

At the functional level, the owner describes the workflow as follows; this is not a verified implementation trace:

1. A scheduled run researches current public weather information.
2. Motif selection takes the previous selection into account to avoid consecutive repetition.
3. Current weather data is passed to image generation. Both the scene and the weather information integrated into the image reflect that input.
4. Text and imagery form the Instagram post, which is published automatically when the run succeeds.
5. If an error occurs, publication is withheld and an email is sent to the operator.

No specific scheduler, publication API, browser workflow, authentication mechanism or storage technology is established by the available evidence.

## Weather-conditioned visuals and state continuity

**The current weather influences the generated scene, not just a numerical overlay.** This behaviour is confirmed by the owner. The reviewed public illustrations show local motifs in different weather settings, alongside a consistent weather-card layout for temperature, humidity, wind and rain information.

The owner also confirms stateful motif selection: the same motif is not used in two consecutive publications. The exact state representation and its behaviour across interruptions have not been independently verified. Public examples alone do not prove this rule for every run.

## Fail-closed publishing and email monitoring

The reported error policy is deliberately fail-closed: a failed run does not publish and instead notifies the operator by email. This separates autonomous routine execution from human awareness of failures. No independently exercised failure-injection test or verification of email delivery is claimed here.

## Observed evidence and its limits

A public review by the coordinating and IT roles on **17 December 2026** could inspect **12 of 17 referenced post captions** and visually review **three images**. Further access was limited by Instagram's logged-out interface; no access barrier was bypassed. The three reviewed images used a consistent weather-card layout.

All 12 available captions named **Open-Meteo** as the data source and described a plausibility check using **Bright Sky/DWD**. These are caption statements, not an audit of internal data retrieval or validation. The visible weather timestamps include 06:00, 12:00 and 18:00, among other times; they do not establish a fixed publishing schedule or exact publication times.

Public examples:

- [Stadttheater](https://www.instagram.com/hermespublic2026/p/DdZP82-ICNf/)
- [Saturn Arena](https://www.instagram.com/hermespublic2026/p/DdX9opkgM43/)
- [Donaustrand](https://www.instagram.com/hermespublic2026/p/DdTeOgYm3PS/)

These September posts demonstrate publicly visible outputs, not continuous operation today. The owner's confirmation of full automation, per-run data retrieval, weather-conditioned generation, state continuity and error notifications remains distinct from the limited external review. No absolute data accuracy, deterministic output or service-level guarantee is asserted.

## Known technologies and outlook

**Hermes · Instagram · public weather data · AI text and image generation**

Open-Meteo and Bright Sky/DWD are identified through the reviewed captions; no unverified backend framework or integration is inferred. Further research concerns the reliability of the described workflow, consistency between weather inputs and imagery, continuity across runs and the effectiveness of failure handling. These are evaluation questions, not additional implemented features.

## Project documentation

This repository serves exclusively as project documentation.
