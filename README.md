# ROOTS AI MAIN REPO

## Start here

Every AI must read CARTE_GAME.md first.

Then read only the folder related to its task:

- Story: 01_CANON
- Gameplay: 02_GAMEPLAY
- Unity/code: 03_TECHNICAL
- Map/assets: 04_MAP_AND_ASSETS
- AI workflow: 05_AI_WORKFLOW
- Tasks/roadmap/QA: 06_PRODUCTION

## Authority

The original ROOTS story is the canon. Do not use ROOTS V2/MVP to rewrite it.

The AI must propose what to do, list files it plans to change, and wait for the
owner's approval before implementing a new feature.

## Agent output

Every AI response must include:
- summary;
- proposed task;
- files to change;
- dependencies;
- acceptance test;
- risks;
- result;
- next step.

If a fact or dependency is missing, the AI must report BLOCKED instead of
inventing content.

## Main repository rules

Use relative paths only. Do not commit secrets, local user paths, Unity
Library/Temp/Logs, generated builds or personal files. One integrator merges
changes. No two agents edit the same scene/class/data file simultaneously.

## First requested result

Before coding, the AI must return:
1. its understanding of ROOTS;
2. a proposed task list;
3. the first task;
4. files that will change;
5. how the owner can approve or reject the task.

No code should be written until the owner approves the first task.

