# Roblox Animation Skill for Claude Code

A Claude Code skill for building polished Roblox animations and motion systems with Luau.

It helps Claude design and implement:
- UI transitions, button feedback, menus, and HUD motion
- Character animation systems using `Animator` and `AnimationTrack`
- Props, doors, mechanisms, and environmental motion
- Camera movement, smoothing, and restrained camera shake
- Procedural motion and reusable TweenService controllers

The focus is professional motion design: clean easing, intentional timing, readable movement, responsive feedback, and maintainable code.

## Install

### Option 1: Add to a Roblox project

Copy the `.claude/skills/roblox-animation` folder into the root of your Roblox project:

```text
your-roblox-project/
└── .claude/
    └── skills/
        └── roblox-animation/
            └── SKILL.md
```

Claude Code can then use the skill in that project.

### Option 2: Install for your user account

Copy the `roblox-animation` folder to:

- macOS / Linux: `~/.claude/skills/roblox-animation/`
- Windows: `%USERPROFILE%\.claude\skills\roblox-animation\`

The resulting path should end in `roblox-animation/SKILL.md`.

## Usage

Ask Claude Code for a Roblox animation task, for example:

```text
Use the roblox-animation skill to make this shop UI open with a smooth,
professional transition. Add a subtle overshoot and make it safe to spam.
```

Or:

```text
Use the roblox-animation skill to build a reusable door animation module
with smooth easing, sound timing hooks, and safe cancellation.
```

Claude Code may also choose the skill automatically when the task matches its description.

## What the skill emphasizes

- Choosing the right tool: TweenService, AnimationTrack, constraints, or RunService
- Smooth easing and purposeful timing
- Motion hierarchy, anticipation, follow-through, and restraint
- Reusable Luau architecture and configurable motion tokens
- Cleanup, cancellation, respawn handling, and performance
- Correct client/server responsibilities
- Honest testing claims and clear Studio placement instructions

## Repository structure

```text
.
├── .claude/
│   └── skills/
│       └── roblox-animation/
│           └── SKILL.md
├── examples/
│   └── ui-button-feedback.luau
├── LICENSE
└── README.md
```

## Notes

- The skill does not provide animation assets or asset IDs.
- Replace `rbxassetid://YOUR_ANIMATION_ID` with an animation your experience is allowed to use.
- Always test the final behavior in Roblox Studio, including interruption and respawn cases.

## License

MIT. See [LICENSE](LICENSE).
