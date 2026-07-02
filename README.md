<div align="center">

<img src="assets/hero.svg" alt="Projection Mapping Master — 光雕投影大師" width="100%" />

# Projection Mapping Master

**A guided, instructor-style AI skill that teaches anyone to create a real, projectable projection-mapping piece — from first concept to final mapped output.**

**🌐 English** · [繁體中文](README.zh-TW.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-3b82f6.svg)](CONTRIBUTING.md)
[![Claude Skill](https://img.shields.io/badge/Claude-Agent%20Skill-8b5cf6.svg)](#-installation)
[![Docs: EN + 繁中](https://img.shields.io/badge/docs-EN%20%2B%20繁中-0ea5e9.svg)](README.zh-TW.md)
[![Topic: Projection Mapping](https://img.shields.io/badge/topic-projection%20mapping-f59e0b.svg)](#)

[Overview](#-overview) · [Quick Start](#-installation) · [Workflow](#-the-5-step-workflow) · [Contributing](#-contributing)

</div>

---

## ✨ Overview

**Projection Mapping Master** is an instructor-style skill for AI agents (Claude / Cowork). Instead of doing the work *for* you, it teaches *you* — like a patient mentor — to design and produce a real projection-mapping piece: concepts first, then on-site hardware engineering, then hands-on content production, ending with a pure-black, effects-only video ready to be mapped onto a physical object.

It turns an intimidating craft into **small steps anyone can follow**: understand what projection mapping is and *why* it works, learn how to calculate and rig a projector, and build a projectable light-effects video — step by step, *why* before *how*, with a quick comprehension check before each move.

---

## 📑 Table of Contents

- [Why this skill](#-why-this-skill)
- [What you'll learn](#-what-youll-learn)
- [The Three Iron Rules](#-the-three-iron-rules)
- [The 5-Step Workflow](#-the-5-step-workflow)
- [Installation](#-installation)
- [Usage](#-usage)
- [Repository structure](#-repository-structure)
- [Compatible tools](#-compatible-tools)
- [Classic references](#-classic-references)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🤔 Why this skill

Most tutorials teach you to make a *pretty video*. But a projection-mapping video has hard constraints that, if missed, produce something **beautiful that simply cannot be projected**: the camera must never move, effects must stay inside the object's outline, and the final output must be pure black with light only. This skill is built around those constraints from the very first lesson.

---

## 🎓 What you'll learn

```
①  Concepts            →   ②  Setup Engineering    →   ③  5-Step Production
─────────────              ─────────────                ─────────────
What is mapping            Throw-ratio / light path     Base image
The 3 components           Projection-area calc         Style & concept
Why the iron rules         Lumen estimation             Keyframes
Use cases & pipeline       Rigging · cabling · light    Motion
Beginner pitfalls          control                      Effects-only output
```

It ends with **on-site mapping** (warping + masking) to project the result back onto the real object.

---

## ⚖️ The Three Iron Rules

These are not arbitrary rules — they are **physical consequences** of how projectors work. The skill teaches the *why*, so learners reason rather than memorize.

| # | Rule | Why |
|---|---|---|
| 1 | **Lock the camera** | The footage is the object's "skin". Any camera move and the skin slips. |
| 2 | **Keep effects inside the outline** | The projector cone is fixed; light outside the object is wasted. |
| 3 | **Output pure-black, effects-only** | Projector black = no light; the real object is already there, you only *add* light. |

---

## 🛠️ The 5-Step Workflow

| Step | What | Key output |
|---|---|---|
| **① Base Image** | Shoot from the projector position → cut out background, pure black `#000000`, trace outline | The "base image": black + object + outline |
| **② Style & Concept** | Style / theme / scene breakdown / keywords + capture aspect ratio | Creative concept + scene table |
| **③ Keyframes** | Generate each segment's "look" from the base image (locked camera, denoise) | One keyframe per segment |
| **④ Motion** | Animate elements along the outline (line-flow play style) | Moving light-effect clips |
| **⑤ Effects-Only** | Keep object black on the generation side + luma-key in post | Final projectable mapping video |

Every step delivers a **ready-to-paste prompt** (with `locked camera`, `denoise`, in-outline constraints baked in), explained line by line. A one-page [cheat sheet](references/cheatsheet.md) summarizes the whole flow.

---

## 🚀 Installation

This is an **Agent Skill** for Claude / Cowork.

**Option A — Install the packaged skill**
1. Download [`dist/projection-mapping-master.skill`](dist/projection-mapping-master.skill).
2. In Claude desktop (Cowork), open the file and click **Save skill**, or add it via **Settings → Capabilities**.

**Option B — Use the source directly**
Copy `SKILL.md` and the `references/` folder into your agent's skills directory.

---

## 💬 Usage

Once installed, the skill triggers whenever you express intent like:

> "Teach me projection mapping" · "What is projection mapping?"
> "Turn this photo into a projection effect" · "How do I make a base image?"

Even just dropping a photo of a target object and saying *"make it move"* will trigger it.

---

## 📂 Repository structure

```
projection-mapping-master/
├── README.md                    ← you are here (English)
├── README.zh-TW.md              ← 繁體中文
├── LICENSE                      ← MIT
├── CONTRIBUTING.md
├── CHANGELOG.md
├── assets/
│   └── hero.svg
├── SKILL.md                     ← main flow: pedagogy + concepts + engineering + 5 steps
├── references/
│   ├── foundations.md           ← 7 concept mini-lessons
│   ├── setup-engineering.md     ← 6 engineering lessons (formulas)
│   ├── prompt-templates.md      ← base-image / keyframe / motion prompts
│   ├── effect-library.md        ← effect catalogue (★ outline-bound)
│   ├── loop-specs.md            ← effects-only output, seamless loop, mapping specs
│   └── cheatsheet.md            ← one-page quick reference
└── dist/
    └── projection-mapping-master.skill   ← installable package
```

Uses **progressive disclosure**: `SKILL.md` is the teaching spine; reference lessons load only when needed.

---

## 🧰 Compatible tools

**AI video / image** — Kling · Runway · Google Veo · Hailuo / MiniMax · Pika · Flux Kontext · Gemini image editing
**Mapping / playback** — MadMapper · Resolume · Watchout
**Post** — After Effects · DaVinci Resolve (luma key, ProRes 4444 alpha)

---

## 🏛️ Classic references

The course draws on textbook-grade works to build the learner's eye:

- **555 Kubik** — Hamburg, 2009, Urbanscreen — facade deconstruction
- **The 600 Years** — Prague Astronomical Clock, 2010, The Macula — heritage mapping
- **Ralph Lauren 4D Experience** — NYC / London, 2010 — brand facade
- **iMapp Bucharest** — Palace of the Parliament — the world's largest video-mapping competition
- **Vivid Sydney** & **Tokyo Station Projection Mapping** — landmark-scale public works

---

## 🤝 Contributing

Contributions are welcome — new effect recipes, prompt improvements, translations, case studies, or fixes. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 📄 License

Released under the [MIT License](LICENSE). Free to use, modify, and share — attribution appreciated.

---

<div align="center">

Made with care by **David Ni · 天衍互動 Tianyan Interactive**
*Teach the eye, master the light.*

⭐ If this helped you, consider starring the repo.

</div>
