# vibe-teaching

English | [中文](README.md)

A cross-agent, hands-on teaching skill: the AI doesn't just lecture, and it doesn't finish the project for you either. It guides you through building a small real project so you actually learn to use a technology.

## How it works

1. **Interview**: Prefer the current agent's structured questioning/option mechanism to learn what you want to learn, why, your relevant background, and the small project you'd like to build. Fall back to natural conversation when no such mechanism exists. No quizzes, no forms.
2. **Plan**: Propose an outline split into **Core lessons** and **Advanced lessons**, and write it to `AGENTS.md` in the project root once you confirm. Core lessons are organized around working project milestones, not one grammar point per lesson. Advanced lessons are listed as a title and a one-line payoff; details are worked out only when you pick one. The number of lessons follows the actual needs, and advanced lessons are offered as electives after all core lessons are finished. `AGENTS.md` opens with an explicit requirement: teaching in this project uses the `vibe-teaching` skill, and an agent in a new conversation should load it before continuing.
3. **Lesson loop**: `Explain → Practice → Outcome check → Wrap-up`.
   - The AI explains the concepts and key code for the lesson, using a concrete demo to show what it does and why it works that way. Explanations stay natural and complete, and the AI won't cut essential reasoning just to keep them short. Once the idea is clear, you get the keyboard. When a lesson has several steps, the AI may explain one step and let you try it before the next. The exercise is similar but different, and by default you write the code yourself.
   - When you say you're done, the AI reads your real code from disk, then actually starts the project and runs tests or real operations against the acceptance criteria. It tells you what works, what doesn't, and what could be improved. You fix the problems yourself unless you ask it to edit directly, and the AI re-checks after fixes.
   - If you ask for the answer, want to skip a step, or want the AI to write it for you, it follows your lead and records how the lesson was completed truthfully.
4. **Automatic notes**: When a lesson wraps up, the AI appends an entry to `Teaching-Notes.md`: the concept, key code, pitfalls you actually hit, and real runtime evidence. Visuals fit the lesson rather than a fixed template: Mermaid diagrams when a structure or flow is worth drawing, real screenshots when a UI shows the result directly, and real command output for APIs and CLIs. Simple lessons aren't forced to include a diagram. The AI also updates the outline status and current progress in `AGENTS.md`.
5. **Git history**: Before teaching starts, the AI makes sure the project is tracked by Git: it runs `git init` when the directory is not already in a repository and reuses an existing one otherwise. From then on it automatically commits teaching-related changes to the local repository when the plan or scaffolding is created or adjusted, when a lesson wraps up, and when it edits project code directly. It does not push automatically, and it leaves unrelated changes, secrets, and build artifacts out of those commits.

No self-test questions, no exams, and no time estimates. If you leave mid-way, an agent in a new conversation loads this skill as `AGENTS.md` requires, then resumes from `AGENTS.md` and `Teaching-Notes.md`.

## Layout

```text
vibe-teaching/
├── SKILL.md                          # Entry point: teaching stance, two entry modes, full workflow
├── LICENSE                           # MIT License
├── README.md                         # Chinese README
├── README_en.md                      # This file
├── references/
│   ├── interview.md                  # Interview and project selection
│   ├── coaching.md                   # Syllabus design and per-lesson guidance
│   ├── verification.md               # Outcome check: code review and actually running tests
│   └── notes.md                      # Note requirements, diagrams, screenshots and honesty rules
└── assets/
    ├── AGENTS.template.md            # Teaching agreement + syllabus + progress
    ├── Teaching-Notes.template.md    # Notes file header
    └── lesson-note.template.md       # Single-lesson notes block
```

`SKILL.md` stays lean; the details live in `references/` and are loaded on demand. The skill only relies on general file reading/writing, conversation, and command execution. It doesn't depend on any agent-specific tool; for screenshots, it falls back to asking the learner when the agent has no automation capability.

## Usage

After cloning or downloading this repository, place the whole `vibe-teaching/` directory into your agent's skills directory; see that agent's documentation for the exact location and how to invoke it. Then tell a fresh agent `teach me <technology>` or explicitly invoke `vibe-teaching`. It will create and maintain `AGENTS.md` and `Teaching-Notes.md` inside your project.

## License

[MIT License](LICENSE) © 2026 SpeakingBottle
