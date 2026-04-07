# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts

### strawberry-ai (Mobile App — Expo)
- **Path**: `artifacts/strawberry-ai/`
- **Purpose**: AI-powered strawberry crop disease monitoring mobile app
- **Language**: Arabic RTL interface
- **Screens**:
  - Home (الرئيسية): Field overview dashboard with stats and alerts
  - Inspect (الفحص): Live camera inspection with YOLOv12 AI detection (real camera)
  - Upload (رفع): Upload images/videos for AI analysis
  - Store (المتجر): Agricultural products store
  - Vehicle (المركبة): Ground vehicle control dashboard
- **Colors**: Deep forest green (#1B5E20) primary, strawberry red (#B71C1C) accent
- **Dependencies**: expo-camera, expo-image-picker, expo-haptics

### api-server
- **Path**: `artifacts/api-server/`
- **Purpose**: Shared Express API backend

### mockup-sandbox
- **Path**: `artifacts/mockup-sandbox/`
- **Purpose**: UI component prototyping sandbox

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
