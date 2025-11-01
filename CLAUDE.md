# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Vue 3 + TypeScript + Vite project. It uses Vue 3's Composition API with `<script setup>` syntax in Single File Components (SFCs).

## Development Commands

```bash
# Start development server with hot module replacement (HMR)
npm run dev

# Type-check and build for production
npm run build

# Preview production build locally
npm run preview
```

## TypeScript Configuration

The project uses a composite TypeScript configuration:
- `tsconfig.json` - Root configuration that references other configs
- `tsconfig.app.json` - App code configuration (extends `@vue/tsconfig/tsconfig.dom.json`)
- `tsconfig.node.json` - Node/build tool configuration

The app config has strict type checking enabled with additional linting options (`noUnusedLocals`, `noUnusedParameters`, etc.).

## Project Structure

```
src/
├── main.ts          - Application entry point, creates and mounts Vue app
├── App.vue          - Root component
├── components/      - Vue components
└── assets/          - Static assets (images, etc.)
```

## Vue Component Guidelines

- All components use `<script setup lang="ts">` syntax
- Props are typed using `defineProps<{ ... }>()`
- Reactive state is created with `ref()` from `vue`
- Components are Single File Components (.vue) with separate `<script>`, `<template>`, and `<style>` sections
- Use `scoped` styles to avoid CSS conflicts between components

## Build Tool

Vite is used as the build tool and dev server. Configuration is in `vite.config.ts`, which currently only includes the Vue plugin (`@vitejs/plugin-vue`).
