---
version: alpha
name: TaskFlow
description: Operate-mode dark glassmorphic task workspace with crisp hierarchy, tabular metrics, and fast keyboard/mouse triage.
colors:
  primary: "#4f8cff"
  primary-hover: "#3069f0"
  primary-active: "#2558d9"
  secondary: "#8b5cf6"
  secondary-hover: "#6d5df6"
  cyan: "#22d3ee"
  background: "#0a0e17"
  surface: "#121a2b"
  surface-alt: "#172136"
  surface-elevated: "#1d2942"
  border: "#a5b9e1"
  text-primary: "#e9eef8"
  text-secondary: "#a7b3c9"
  text-muted: "#7f8eaa"
  white: "#ffffff"
  success: "#34d399"
  success-strong: "#10b981"
  success-ink: "#06281d"
  warning: "#fbbf24"
  rose: "#fb7185"
  danger: "#f87171"
  danger-strong: "#dc2626"
  danger-deep: "#b91c1c"
  danger-rose: "#e11d48"
  danger-light: "#fca5a5"
  focus: "#93b8ff"
  shadow: "#020610"
typography:
  h1:
    fontFamily: IBM Plex Sans
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.025em
  h2:
    fontFamily: IBM Plex Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.02em
  h3:
    fontFamily: IBM Plex Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.3
  body-md:
    fontFamily: IBM Plex Sans
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.55
  body-sm:
    fontFamily: IBM Plex Sans
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.45
rounded:
  xs: 6px
  sm: 10px
  md: 14px
  lg: 18px
  full: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
---

## Overview

**Surface Mode:** Operate. Opens directly into the live task workspace with interactive status-filter metrics, inline search, and GPU-composited progress tracking.

## Colors

Deep obsidian-navy canvas (`#0a0e17`) paired with translucent slate surfaces (`#121a2b` / `#172136`), `#4f8cff` primary focus/CTA accent, `#34d399` completion status, and `#f87171` destructive/overdue states.

## Typography

Single versatile family (**IBM Plex Sans**) across weights with `font-variant-numeric: tabular-nums` for task counters, completion percentages, and dates.

## Components & States

Interactive stat cards act as 1-click board filters (`aria-pressed`), checkboxes enforce 44×44px pointer hit areas, and progress indicators animate via `transform: scaleX(...)` with `prefers-reduced-motion` support.
