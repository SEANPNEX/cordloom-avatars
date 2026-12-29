# cordloom-avatars

Public static avatar assets for Cordloom agents.

## Current Avatars

| Agent ID | File | Raw URL |
| :--- | :--- | :--- |
| `planner` | `avatars/planner.jpg` | `https://raw.githubusercontent.com/SEANPNEX/cordloom-avatars/main/avatars/planner.jpg` |
| `executor` | `avatars/executor.jpg` | `https://raw.githubusercontent.com/SEANPNEX/cordloom-avatars/main/avatars/executor.jpg` |
| `reviewer` | `avatars/reviewer.png` | `https://raw.githubusercontent.com/SEANPNEX/cordloom-avatars/main/avatars/reviewer.png` |

## Adding More Avatars

Place new image files (`.png` / `.jpg` / `.webp`) under `avatars/`, commit and push to `main`, then set the agent's `avatar_url` to:

```text
https://raw.githubusercontent.com/SEANPNEX/cordloom-avatars/main/avatars/<filename>
```
