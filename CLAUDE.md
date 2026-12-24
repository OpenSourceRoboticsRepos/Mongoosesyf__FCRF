# CLAUDE.md

Guidance for working with this repository.

## What it is

FCRF (IROS 2025): self-reflection for household task planning with a language model, tested in the AlfWorld text
environment. It extends `alfworld_runs/` of Reflexion. An Actor writes one action at a time; after a failed trial a
Mentor writes a reflection (valuable experience, failure lesson, plan) that is added to the prompt of the next trial.

- `main.py`: loop over trials; `alfworld_trial.py`: one trial over all games (at most 49 steps each).
- `generate_reflections.py`: prompts of the Mentor. `flexible_update_memory()` is the entry point of the method.
- `utils.py`: requests to OpenRouter (paid) through a local proxy. `env_history.py`: prompt of the Actor.
- `constructivism_prompts/`, `prompts/`: examples, with recorded trajectories. `LLM_pool.txt` (lesson pool) is empty.

`base_config.yaml` and `reflexion_few_shot_examples.txt` are opened but not included; they are in the Reflexion repository.

## Docker (replication files)

```bash
docker build -t osrr/mongoosesyf__fcrf:demo .
docker run --rm --network none osrr/mongoosesyf__fcrf:demo
```

No language model, no GPU. Two parts, one `[demo] RESULT:` line:

1. `docker/replay_recorded.py`: replays the trajectories recorded in the prompt files and compares each observation.
   `docker/recorded_games.json` names the public game of each one (made with `--search` and all games).
2. `docker/demo.py`: runs the unchanged upstream loop on the 134 unseen games with `docker/scripted_llm.py`, which
   replaces `openai.OpenAI`. It tests the loop, not the method.

The demo ends with `RESULT: FAIL` (exit code 1), as expected: one recorded trajectory marked `STATUS: OK`
(`lesson_examples.txt`, apple in fridge) does not solve its game, because it never opens the fridge. The criterion was
written before the first run and is kept.

Other files: `docker/fetch_data.py` (game files), `docker/games.py` (environment), `docker/example_games.txt` (training
games to keep in the image), `docker/video_trajectories.json` (action lists from a deleted upstream file).

AlfWorld must be older than 0.4: that release renamed the action `put X in/on Y`, used in all the prompts, to `move X to Y`.
