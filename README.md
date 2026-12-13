# Liberu Browser Game — Laravel Rust

> A persistent browser-based game (PBBG) platform built on the Liberu Laravel foundation.

Liberu Browser Game is the deployable host for a persistent browser-based game. It combines the Liberu Composer ecosystem with game-domain systems for players, quests, combat, crafting, inventory, guilds, marketplace trading, achievements, rewards, notifications, and leaderboards.

[Laravel Filament reference](https://github.com/liberusoftware/project-browser-game-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the Rust implementation track for Liberu Browser Game. It follows Liberu's Laravel-style modular application architecture while using a compiled Rust backend. The Rust application owns domain rules, persistence, authentication, tenancy, authorization, jobs, and web delivery.

The planned runtime is Rust stable with Tokio, Axum and Tower, SQLx or SeaORM, and the Inertia.js v3 server protocol. The existing Inertia React and Vue frontend specifications remain the presentation layer; this repository does not introduce a separate frontend architecture.

## Planned product scope

The following capabilities summarize the Laravel Filament reference application and describe the intended scope for this implementation:

- Jetstream authentication, profiles, sessions, two-factor authentication, passkeys, and social login
- Filament admin and account panels assembled from optional presentation modules
- Organisations, teams, roles, permissions, audit trails, settings, and feature flags
- Messaging, notifications, localisation, search, files, webhooks, integrations, analytics, and import/export foundations
- Queue, scheduler, Horizon, Pulse, Telescope, Octane, Reverb, backup, and observability support
- Independently versioned modules installed into tracked `/modules` directories
- Independently versioned themes installed into tracked `/themes` directories with inheritance and safe fallback
- Architecture tests for manifests, dependency direction, package ownership, and presentation boundaries
- Game-domain services, API endpoints, Filament administration, and Livewire gameplay components
- Tenant- and team-aware authorization for player and guild activity

## Module architecture

Product capabilities are intended to live in independent `module-*-laravel-rust` packages. The project repository composes those modules and owns host-specific configuration, application shell, migrations, and cross-module integration. Modules should depend on public contracts rather than on the host application.

## Repository status

This is a public project skeleton. The README records the product scope and intended runtime direction; application code, migrations, frontend assets, tests, and CI have not yet been added. The scope above is a plan, not a claim of implemented feature parity.

## References

- [Laravel Filament product reference](https://github.com/liberusoftware/project-browser-game-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
