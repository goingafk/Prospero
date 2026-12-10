# Prospero

A small FastAPI service I wrote for the University of Westminster Fabrication Lab. It lets staff switch the lab's Unreal Engine nDisplay setup between saved Switchboard presets with one click from a browser, without opening Switchboard or editing config files by hand.

## What it does

Calling `/apply/{preset}`:

1. copies `preset{n}.json` over Switchboard's active config,
2. closes any running Switchboard processes (found with `psutil`),
3. waits briefly, then relaunches Switchboard so it loads the new preset.

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/status` | Shows whether the preset folder, target config and Switchboard launcher exist |
| GET/POST | `/switch/{preset}` | Swaps the config only |
| POST | `/kill-switchboard` | Closes Switchboard |
| POST | `/launch-switchboard` | Starts Switchboard |
| GET/POST | `/apply/{preset}` | Swaps the config, closes and relaunches Switchboard |

GET is allowed on `/switch` and `/apply` so staff can trigger them from a browser bookmark.

## Run it

This runs on Windows, on the machine that hosts Switchboard. Edit the paths at the top of `main.py` to match your Unreal Engine install and preset folder, then:

```sh
pip install fastapi uvicorn psutil
uvicorn main:app --host 0.0.0.0 --port 8000
```

Only run it on a trusted local network: it has no authentication.
