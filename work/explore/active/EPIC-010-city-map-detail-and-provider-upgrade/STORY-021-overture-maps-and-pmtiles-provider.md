---
id: STORY-021
type: story
title: Provider-agnostic MapFeatureProvider & Overture Maps + PMTiles migration
status: draft
signals:
  - SIG-042
epic: EPIC-010
iteration: 3
domains:
  - map-studio
repos:
  - be
owner: "@zhy1co"
date: 2026-12-27
---

# STORY-021: Provider-agnostic MapFeatureProvider & Overture Maps + PMTiles migration

## Value Statement
**As a** workshop operator and buyer, **I want** map feature ingestion decoupled behind a `MapFeatureProvider` interface backed by **Overture Maps + self-hosted PMTiles** (with Overpass kept only as fallback during transition), **so that** generation is fast, immune to public Overpass `429`/timeouts, and includes richer building footprints and height estimates under commercially permissive licenses.

## Scope (Draft — Refine After Iteration 2)
- Define `MapFeatureProvider` interface returning normalized `CityData` (buildings, roads, bridges, water, parks, pitches, parking).
- Benchmark Overture Maps extracts (Serbia/Europe) packed as PMTiles on Belgrade, Novi Sad, Bela Crkva, Zlatibor, and Tara.
- Keep commercial license compliance strict (ODbL / CDLA-Permissive; no Google/Mapbox offline STL extraction).
