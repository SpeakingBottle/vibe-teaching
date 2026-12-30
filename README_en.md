# vibe-teaching

English | [中文](README.md)

A cross-agent, hands-on teaching skill: the AI doesn't just lecture, and it doesn't finish the project for you either. It guides you through building a small real project so you actually learn to use a technology.

> Currently developed in `C:\Users\Deki\Desktop\vibe-teaching` and not yet installed into any agent.

## How it works

1. **Interview**: Prefer the current agent's structured questioning/option mechanism to learn what you want to learn, why, your relevant background, and the small project you'd like to build. Fall back to natural conversation when no such mechanism exists. No quizzes, no forms.
2. **Plan**: Propose an outline split into **Core lessons** and **Advanced lessons**, and write it to `AGENTS.md` in the project root once you confirm. Core lessons are organized around working project milestones, not one grammar point per lesson. Advanced lessons are listed as a title and a one-line payoff; details are worked out only when you pick one. The number of lessons follows the actual needs, and advanced lessons are offered as electives after all core lessons are finished.
3. **Lesson loop**: `Explain → Practice → Review → Run and verify`.
   - The AI explains only what you need for this hands-on step, walks through a minimal demo with line-by-line commentary, and hands over as soon as the idea is clear. When a lesson has several steps, it may explain one step and let you try it before explaining the next. Explanations stay clear and complete: what gets cut is side trails and repetition, not the reasoning you need. The exercise is similar but different, and by default you write the code yourself.
   - The AI reads your real code and points out what's right, what needs fixing, and what could be improved.
   - You start the project and verify it yourself: curl for APIs, real interaction and screenshots for UIs, and a suitable verification method for every other kind of technology.
   - If you ask for the answer, want to skip a step, or want the AI to write it for you, it follows your lead and records how the lesson was completed truthfully.
4. **Automatic notes**: When a lesson wraps up, the AI appends an entry to `Teaching-Notes.md`: the concept, key code, pitfalls you actually hit, and real runtime evidence. Visuals fit the lesson rather than a fixed template: Mermaid diagrams when a structure or flow is worth drawing, real screenshots when a UI shows the result directly, and real command output for APIs and CLIs. Simple lessons aren't forced to include a diagram. The AI also updates the outline status and current progress in `AGENTS.md`.

No self-test questions, no exams, and no time estimates. If you leave mid-way, the next invocation resumes from `AGENTS.md` and `Teaching-Notes.md`.

## Layout

```
vibe-teaching/
├── SKILL.md                          # Entry point: teaching stance, two entry modes, full workflow
├── README.md                         # Chinese README
├── README_en.md                      # This file
├── references/
│   ├── interview.md                  # Interview and project selection
│   ├── coaching.md                   # Syllabus design and per-lesson guidance
│   ├── verification.md               # How to verify different kinds of technology
│   └── notes.md                      # Note requirements, diagrams, screenshots and honesty rules
└── assets/
    ├── AGENTS.template.md            # Teaching agreement + syllabus + progress
    ├── Teaching-Notes.template.md    # Notes file header
    └── lesson-note.template.md       # Single-lesson notes block
```

`SKILL.md` stays lean; the details live in `references/` and are loaded on demand. The skill only relies on general file reading/writing, conversation, and command execution. It doesn't depend on any agent-specific tool; for screenshots, it falls back to asking the learner when the agent has no automation capability.

## Usage

Not installed yet. To install, place the whole `vibe-teaching/` directory into your agent's skills directory; see that agent's documentation for the exact location. Then tell a fresh agent "teach me <technology>" or explicitly invoke `vibe-teaching`. It will create and maintain `AGENTS.md` and `Teaching-Notes.md` inside your project.

## License

[MIT License](LICENSE) © 2026 SpeakingBottle
