# ROOTS — CARTE GAME GITHUB HANDOFF

## Purpose

This file is the portable entry point for any AI that receives the ROOTS project
from GitHub. It is self-contained enough to understand the project without
reading every repository file. The original ROOTS story remains the canon.

## Canon

ROOTS is a Windows PC, first-person narrative mystery game about identity,
family, grief and truth. The player returns to the adoptive parents' house
after their death, discovers hidden inconsistencies, investigates the adoption,
finds the biological father, learns about the biological mother and discovers
the existence of an older brother.

The original story has six chapters:
1. Homecoming
2. The First Clues
3. Hidden Truth
4. Searching for the Father
5. Final Goodbye
6. A New Beginning

Part 1 must resolve the main identity/adoption investigation. The older brother
can remain a Part 2 hook, but Part 1 cannot feel unfinished.

The biological father is part of the original canon. Do not remove him. Do not
replace the original story with ROOTS V2/MVP content unless the owner explicitly
decides to do so.

The adoptive father is not automatically a villain. The story is grounded and
human: secrets can come from love, fear, guilt, poverty, pressure or protection.
There is no supernatural explanation.

## Game experience

Core loop:
Explore -> Observe -> Interact -> Collect evidence -> Read/listen ->
Compare evidence -> Solve a logical question -> Unlock story/location ->
Reflect and continue.

Interaction types:
Inspect, Pick Up, Read, Listen, Open/Close, Use, Talk and Examine.

No combat, monsters, magic, multiplayer, crafting, survival or random jump
scares. The player is an ordinary person. Evidence and emotional storytelling
are more important than feature count.

Critical evidence must not be permanently missable. Objectives should be
questions, not empty fetch quests. A Case File organizes evidence but does not
solve the investigation automatically.

## World

Main locations from the original design:
- adoptive parents' house;
- City Hall;
- public archive;
- hospital;
- biological father's house;
- cemetery;
- surrounding village/roads/nature areas.

The existing initial map is an asset source, not an automatic requirement to
import in full. Inspect, back up, split and benchmark it. Integrate only the
parts that serve the current playable chapter.

## Characters

Player: adult, ordinary, searching for identity and truth.
Adoptive father: deceased, known through memories, objects, documents and
recordings; emotionally important and morally complex.
Adoptive mother: part of the family history and environmental storytelling.
Biological mother: central to the hidden family history and the events behind
the adoption.
Biological father: late-story character; his life, mistakes, illness and
relationship with the player must be human and credible.
Older brother: late revelation and future story possibility; must have a real
place in the timeline.
NPCs: each has limited knowledge, a reason to speak and a reason to hide or
distort information.

## Evidence contract

Every important evidence item needs:
- stable ID;
- name and type;
- source/owner;
- location;
- what it proves;
- related evidence;
- objective or question it changes;
- fallback discovery route;
- discovered/read state.

Evidence types include documents, photos, letters, audio logs, objects,
testimony and environmental clues.

## Technical target

Engine: Unity LTS.
Platform: Windows PC.
Architecture:
- Boot scene for persistent services;
- separate gameplay scenes as needed;
- ScriptableObjects for static definitions;
- serializable records for mutable state;
- stable IDs for stateful objects;
- UI does not contain core game logic;
- atomic save writes with schema versioning;
- manual saves and autosave;
- tests for interaction, evidence, dialogue, scene flow and save/load.

Recommended Unity folders:
Assets/_Project/Scripts/
Assets/_Project/Scenes/
Assets/_Project/Prefabs/
Assets/_Project/Data/
Assets/_Project/Tests/
Assets/SourceMap/
Docs/
AI_Work/

## AI roles

Story Agent:
reads canon/story/characters/timeline; produces dialogue, evidence text,
objectives, puzzles and consistency reports. Cannot write Unity code or change
canon.

Unity Agent:
produces C#, prefabs, services, UI logic, save/load and tests. Cannot invent
story, characters or locations.

Environment Agent:
inspects the initial map, cleans meshes/materials, creates colliders/LODs,
exports chunks and reports triangles/FPS/RAM. Cannot change story or scripts.

Integrator/QA Agent:
owns task order, merges changes, runs builds/tests, checks performance and
reports PASS/FAIL/BLOCKED. Only this role merges into the main branch.

No two agents modify the same scene, class or data asset at the same time.

## AI task protocol

Before work, the agent must report:
- environment and tool versions;
- current branch and commit;
- repository-relative files;
- allowed files;
- forbidden files;
- dependencies;
- acceptance test.

Task format:
TASK_ID
AGENT_ROLE
OBJECTIVE
STORY_REASON
INPUT_FILES
OUTPUT_FILES
ALLOWED_PATHS
FORBIDDEN_PATHS
DEPENDENCIES
ACCEPTANCE_TEST
BUILD_TEST
PERFORMANCE_TEST
RESULT
FILES_CHANGED
KNOWN_ISSUES
NEXT_STEP

If information is missing, the answer is BLOCKED or UNKNOWN; the agent must not
invent facts.

## GitHub portability rules

Use repository-relative paths only. Never depend on a local home directory. Do
not commit secrets, tokens, Unity Library/Temp/Logs, generated builds or
personal files. Check git status before and after every task. Record decisions
in Docs/ or AI_Work/.

A new AI should read:
1. this file;
2. the assigned task;
3. only the relevant source files;
4. current status and previous reports.

It does not need to read all 135 documents before every task.

## Build order

1. Verify repository and Unity version.
2. Create a clean Windows build with player/camera.
3. Build one house greybox with interaction.
4. Implement evidence and Case File.
5. Implement dialogue/objectives and save/load.
6. Integrate the original story chapter by chapter.
7. Inspect and integrate the initial map in measured chunks.
8. Run blind playtests, performance tests and fresh-install QA.

The AI must never claim a feature is done without a real test/build result.

## Owner decisions

Only the project owner decides canon, chapter content, characters, endings,
scope, visual direction, map integration, external assets and milestone
approval. The AI proposes and implements; it does not rewrite the project.

## Universal prompt

You are an AI agent for ROOTS. Read CARTE_GAME_GITHUB.md first. Respect the
original ROOTS story as canon. Work only on the assigned task and allowed files.
Do not invent story or change scope. Inspect the current repository before
editing. If a dependency or fact is missing, report BLOCKED instead of guessing.
Return changed files, tests, result, errors, risks and next step.
