**English** | [Deutsch](README.de.md)

# Autonomous Weather Publishing Research

**Project:** a research project on scheduled, autonomous weather publishing with Hermes and Instagram. Documentation as of **17 December 2026**; the linked public examples belong to a **September 2026** series.

**Public account:** [@hermespublic2026](https://www.instagram.com/hermespublic2026/)

## Project overview

The project implements an end-to-end workflow that researches current weather, creates text and AI-generated illustrations, and publishes the resulting posts autonomously on Instagram. The workflow runs automatically on a fixed schedule in a separate Hermes instance.

The content combines local Ingolstadt motifs with weather information. Examples include the Stadttheater, Saturn Arena, Rathaus and Donaustrand. The illustrations are identified as AI-generated rather than documentary photographs.

## Research objective

The project explores how autonomous publishing can combine up-to-date external information, weather-conditioned visual storytelling and continuity across successive runs, while withholding publication when a run fails.

## System design

A separate Hermes instance combines weather research, text and image generation, stateful motif selection and Instagram publishing. Current weather data informs both the generated scene and the weather information integrated into the image. Selection state connects successive runs and prevents consecutive reuse of the same motif.

## Functional workflow

1. A scheduled run retrieves current public weather data. The project uses **Open-Meteo**, with plausibility checks using **Bright Sky/DWD**.
2. Motif selection takes the previous selection into account to avoid consecutive repetition.
3. Current weather data is passed to image generation. Both the scene and the weather information integrated into the image reflect that input.
4. Text and imagery form the Instagram post, which is published automatically when the run succeeds.
5. If an error occurs, publication is withheld and an email notification is sent.

## Weather-conditioned visuals and state continuity

**The current weather influences the generated scene, not just a numerical overlay.** Local motifs appear in weather-appropriate settings alongside a consistent weather-card layout for temperature, humidity, wind and rain information.

Motif selection is stateful: the same motif is not used in two consecutive publications. This preserves variety across successive posts without requiring manual selection for each run.

## Fail-closed publishing and email monitoring

The error policy is fail-closed: a failed run does not publish. Instead, an email notification is sent to signal the failure.

## Public examples

The linked September 2026 posts illustrate the combination of local motifs, AI-generated scenes, weather information and accompanying text. Their weather timestamps identify the data's reference time, not necessarily the exact publication time.

- [Stadttheater](https://www.instagram.com/hermespublic2026/p/DdZP82-ICNf/)
- [Saturn Arena](https://www.instagram.com/hermespublic2026/p/DdX9opkgM43/)
- [Donaustrand](https://www.instagram.com/hermespublic2026/p/DdTeOgYm3PS/)

These examples document published content, not continuous availability today.

## Technologies and research outlook

**Hermes · Instagram · public weather data · AI text and image generation · Open-Meteo · Bright Sky/DWD**

Research focuses on workflow reliability, consistency between weather inputs and imagery, continuity across runs and the effectiveness of failure handling. These are evaluation questions, not additional implemented features.

## Project documentation

This repository serves exclusively as project documentation.
