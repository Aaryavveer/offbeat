<div align="center">
  <img src="assets/wordmark.svg" alt="Offbeat.fm" width="280" />
  <h3>Music discovery, one record at a time.</h3>
  <p>A personalized music discovery and recommendation platform.</p>
  <p><a href="https://offbeat.aaryavveer-offbeat.workers.dev/">Explore Offbeat ↗</a></p>
</div>

## Overview

Offbeat starts with music you already love. Select 2–10 favourite songs and explore a personalized queue of recommendations, with the ability to refine your taste as you discover new tracks.

The project explores how catalogue metadata, musical relationships and explicit listening feedback can support music discovery without requiring a trained audio model.

## Application walkthrough

Screenshots from a recorded Offbeat session.

### 01 / Start with your favourites

Select between two and ten tracks to establish the initial listening profile.

![Favourite track selection](assets/screenshots/favourites.jpg)

### 02 / Find music

Search the catalogue by song or artist and add tracks to the selection.

![Song search](assets/screenshots/search.jpg)

### 03 / Discover a recommendation

Explore suggested tracks with contextual explanations and release information.

![Personalized recommendation](assets/screenshots/recommendation.jpg)

### 04 / Listen and refine

Preview a track using the vinyl-inspired player, give feedback, save it to a playlist or open it in Apple Music or Spotify.

![Record player and feedback controls](assets/screenshots/player.jpg)

### 05 / Explore your saved tracks

Review tracks in the saved collection without leaving the discovery experience.

![Saved track list](assets/screenshots/track-list.jpg)

### 06 / A changing visual experience

The interface changes its palette as the discovery session progresses.

![Dark recommendation interface](assets/screenshots/dark-discovery.jpg)

## Features

- **Multi-seed discovery:** recommendations based on multiple favourite tracks rather than a single song.
- **Adaptive taste profiling:** weighted genre preferences and session feedback refine subsequent recommendations.
- **Artist exploration:** musical relationships and catalogue evidence help retrieve related tracks while maintaining artist diversity.
- **Explainable recommendations:** contextual information helps users understand why a track was suggested.
- **Interactive player:** record-inspired interface, preview playback and dynamic colour transitions.
- **Personal library:** save tracks and synchronize account data using Google sign-in.
- **Resilient discovery:** metadata caching, catalogue fallback and automatic recommendation queue recovery.

## How recommendations work

1. Resolve selected songs to catalogue identities and gather available metadata.
2. Build a preference profile using genre, artist and track relationships.
3. Retrieve candidate tracks from catalogue and discovery sources.
4. Rank candidates using relevance, diversity and preference signals.
5. Update subsequent recommendations using session feedback.

The engine uses metadata-driven retrieval and rule-based ranking, not a trained neural network.

## System architecture

```mermaid
flowchart TD
    U[Listener] --> F[Browser interface]
    F --> R[Recommendation engine]
    R --> Q[Personalized queue]
    Q --> F
    F -->|Session feedback| R
    R --> C[Catalogue and metadata APIs]
    F --> A[Firebase Google authentication]
    F --> W[Cloudflare Worker]
    C --> W
    W --> D[(Cloudflare D1)]
    W --> E[External music metadata services]
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript ES modules |
| Recommendation | Metadata-based retrieval, weighted preference profiles, rule-based ranking |
| Backend | Cloudflare Workers |
| Storage | Cloudflare D1, browser storage |
| Authentication | Firebase Authentication, Google sign-in |
| Development and testing | Node.js, npm, Wrangler, regression and integration tests |

## Engineering focus

The project addresses recording identity resolution, artist diversity, incomplete metadata, recommendation queue exhaustion and account synchronization. Offline evaluation and regression tests cover discovery behavior and supporting application components. Candidate availability alone is not a measure of subjective musical relevance.

## Live demo

[offbeat.aaryavveer-offbeat.workers.dev](https://offbeat.aaryavveer-offbeat.workers.dev/)

## Source code & ownership

This repository is a public portfolio showcase. The core implementation is maintained privately. No open-source license is granted for the original project code. Third-party assets and services retain their respective rights and terms.
