# vibe-teaching

English | [中文](README.md)

A cross-agent, hands-on teaching skill: the AI guides you through building a small real project so you actually learn to use a technology. The skill states the teaching stance and a few rules that matter; how to split lessons, how big each one should be, and how to explain things are left to the model's judgment for the technology and the learner at hand.

## How it works

1. **Interview and proposal**: Prefer the current agent's structured questioning/option mechanism to learn what you want to learn, why, your relevant background, and the small project you'd like to build. Fall back to natural conversation when no such mechanism exists. Once the picture is clear enough, the AI proposes a plan in plain language you can follow: what you'll be able to build at the end, and roughly what each lesson does, what you'll make, and how it counts as done. The plan is written to `AGENTS.md` in the project root once you confirm. `AGENTS.md` opens with an explicit requirement: teaching in this project uses the `vibe-teaching` skill, and an agent in a new conversation should load it before continuing.
2. **One lesson at a time**: `Explain → Practice → Real verification → Wrap-up`.
   - Concepts are introduced when the project needs them, in plain words before jargon. Neither the number nor the size of lessons is fixed: a small step that truly lands beats a big lesson stuffed with unfamiliar ideas, and the AI may explain one piece and let you try it before the next. The exercise uses the same idea in a different setting, and by default you write the code yourself.
   - When you say you're done, the AI reads your real code from disk, then actually starts the project and runs tests or real operations against the acceptance criteria. It tells you what works, what doesn't, and what could be improved. You fix the problems yourself unless you ask it to edit directly, and the AI re-checks after fixes.
   - If you ask for the answer, want to skip a step, or want the AI to write it for you, it follows your lead and records how the lesson was completed truthfully.
3. **Automatic notes**: When a lesson wraps up, the AI appends an entry to `Teaching-Notes.md`: the concept, the key code you wrote, pitfalls you actually hit, and real runtime results. Visuals fit the lesson rather than a fixed template: Mermaid diagrams when a structure or flow is worth drawing, real screenshots when a UI shows the result directly, and real command output for APIs and CLIs. Simple lessons aren't forced to include a diagram. The AI also updates the outline status and current progress in `AGENTS.md`.
4. **Git history**: Before teaching starts, the AI makes sure the project is tracked by Git: it runs `git init` when the directory is not already in a repository and reuses an existing one otherwise. From then on it automatically commits teaching-related changes to the local repository when the plan or scaffolding is created or adjusted, when a lesson wraps up, and when it edits project code directly. It does not push automatically, and it leaves unrelated changes, secrets, and build artifacts out of those commits.

The skill doesn't estimate or promise how long learning will take. If you leave mid-way, an agent in a new conversation loads this skill as `AGENTS.md` requires, then resumes from `AGENTS.md` and `Teaching-Notes.md`.

## Layout

```text
vibe-teaching/
├── SKILL.md                          # Entry point: teaching stance, two entry modes, default rhythm, key rules
├── LICENSE                           # MIT License
├── README.md                         # Chinese README
├── README_en.md                      # This file
├── references/
│   ├── interview.md                  # Interview and project selection
│   ├── coaching.md                   # Splitting lessons, explaining, hands-on work, wrap-up
│   ├── verification.md               # Outcome check: read real code, actually run it, give feedback
│   └── notes.md                      # What notes contain; Mermaid diagrams and screenshots
└── assets/
    ├── AGENTS.template.md            # Teaching agreement + outline + progress
    ├── Teaching-Notes.template.md    # Notes file header
    └── lesson-note.template.md       # Single-lesson notes block
```

`SKILL.md` stays lean and says what matters; `references/` holds practices and experience to consult on demand, not a checklist to follow line by line. The skill only relies on general file reading/writing, conversation, and command execution. It doesn't depend on any agent-specific tool; for screenshots, it falls back to asking the learner when the agent has no automation capability.

## Usage

After cloning or downloading this repository, place the whole `vibe-teaching/` directory into your agent's skills directory; see that agent's documentation for the exact location and how to invoke it. Then tell a fresh agent `teach me <technology>` or explicitly invoke `vibe-teaching`. It will create and maintain `AGENTS.md` and `Teaching-Notes.md` inside your project.

## License

[MIT License](LICENSE) © 2026 SpeakingBottle
