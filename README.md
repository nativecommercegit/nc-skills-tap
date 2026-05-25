     1|# NC Skills Tap
     2|
     3|A curated set of Hermes Agent skills for eBook production pipelines, content writing, and Notion workspace management.
     4|
     5|## Install
     6|
     7|```bash
     8|hermes skills tap add YOUR_ORG/nc-skills-tap
     9|hermes skills install ghostwriter
    10|hermes skills install layout-agent
    11|hermes skills install image-prompt
    12|hermes skills install style-guide-v4
    13|hermes skills install notion-architect
    14|```
    15|
    16|## Skills
    17|
    18|| Skill | Description |
    19||---|---|
    20|| `ghostwriter` | Two-phase eBook manuscript production. Adopts persona from 6 input docs. Phase 1 = outline, Phase 2 = full manuscript. |
    21|| `layout-agent` | Transforms approved manuscripts into PDF via WeasyPrint. Applies Cohesive Divergence design system. |
    22|| `image-prompt` | Generates production-ready image prompts from manuscript `[ILLUSTRATION]` tags. Model-agnostic JSON output. |
    23|| `style-guide-v4` | AI voice avoidance + Perry Belcher writing style reference. Injectable into any writing agent. |
    24|| `notion-architect` | Dual-mode Notion workspace designer and PM consultant. |
    25|
    26|## Setup
    27|
    28|Before running any skill, copy `.env.example` to your agent's env file and fill in your values:
    29|
    30|```bash
    31|cp .env.example ~/.hermes/.env
    32|```
    33|
    34|### Required env vars by skill
    35|
    36|**ghostwriter / layout-agent / image-prompt:**
    37|- `WORKSPACE_ROOT` — Absolute path to your workspace root (equivalent to `/workspace/` on the source server)
    38|- `FAL_KEY` — fal.ai API key for image generation (get one at fal.ai)
    39|- `NOTION_API_KEY` — Notion integration token (for eBook pipeline DB writes)
    40|- `WEASYPRINT_PYTHON` — Path to the Python binary with WeasyPrint installed
    41|
    42|**notion-architect:**
    43|- `NOTION_API_KEY` — Notion integration token
    44|
    45|## Placeholder Reference
    46|
    47|Skills use these placeholders where the source deployment had environment-specific values:
    48|
    49|| Placeholder | Replace With |
    50||---|---|
    51|| `{YOUR_WORKSPACE}` | Your workspace root path |
    52|| `{YOUR_ENV_PATH}` | Path to your `.env` file |
    53|| `{YOUR_VENV_PYTHON}` | Path to Python binary with WeasyPrint |
    54|| `{YOUR_SKILLS_PATH}` | Path to your skills directory |
    55|| `{YOUR_SERVER_IP}` | Your server IP (Telegram notifications) |
    56|| `{YOUR_ADMIN_USER}` | Your name / approval authority |
    57|| `{YOUR_EDITORIAL_QA_TEAM}` | Your editorial reviewers |
    58|| `{YOUR_COVER_DESIGNER}` | Person responsible for cover design |
    59|| `{YOUR_CONTENT_PIPELINE_DB_ID}` | Notion DB ID for content pipeline |
    60|| `{YOUR_EMAIL_PIPELINE_DB_ID}` | Notion DB ID for email pipeline |
    61|| `{YOUR_OPERATIONS_HUB}` | Notion Operations Hub page name |
    62|
    63|## WeasyPrint
    64|
    65|The layout-agent requires WeasyPrint 68.1+. Install in your agent's venv:
    66|
    67|```bash
    68|pip install weasyprint==68.1
    69|```
    70|
    71|Then set `{YOUR_VENV_PYTHON}` to that venv's Python binary path.
    72|