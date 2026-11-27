# BIM X MCP

BIM workflow resources for dimension-led modeling in Autodesk Revit through the BIMweight/Revit MCP.

## BIMMCP skill

The reusable skill is in [`skills/bimmcp`](skills/bimmcp). It plans work by evidence, dependency, and BIM category; uses Revit MCP for model operations; and reserves computer use for Revit approval dialogs that the user has authorized.

Use `$bimmcp` with the drawing set and requested categories. The skill's planning guide is at [`skills/bimmcp/references/model-planning.md`](skills/bimmcp/references/model-planning.md).

## Companion family creator

BIMMCP uses [`revit-family-creator`](https://github.com/sdg-xs/revitxgpt-family-creator-skill) when you ask it to create a missing loadable family. That skill builds the family through a Dynamo graph. BIMMCP then loads, places, and verifies it in the project through the Revit MCP.

## Installation

Install both skills in your agent skills folder. The folder names must match the skill names. On Windows PowerShell:

```powershell
$skills = Join-Path $HOME ".agents\skills"
$source = Join-Path $HOME "src\bim-x-mcp"
git clone https://github.com/sdg-xs/bim-x-mcp.git $source
New-Item -ItemType Directory -Force $skills | Out-Null
Copy-Item -Recurse (Join-Path $source "skills\bimmcp") (Join-Path $skills "bimmcp")
git clone https://github.com/sdg-xs/revitxgpt-family-creator-skill.git (Join-Path $skills "revit-family-creator")
```

To update existing installations, set `$skills` and `$source` as above, then run:

```powershell
git -C $source pull
Copy-Item -Recurse -Force (Join-Path $source "skills\bimmcp\*") (Join-Path $skills "bimmcp")
git -C (Join-Path $skills "revit-family-creator") pull
```

The family creator targets Revit 2027 with Dynamo for Revit.
