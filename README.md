### Zakhar Talai: Unity engineer, AI-native game development

I build mobile games and the systems that make them ship faster. Six years in Unity, on titles totalling **130M+ downloads**.

**What I work on**

- **Architecture that travels between games.** One module structure across projects, so a finished feature drops into another game in one step. In my previous team it cut new-game delivery from about 9 months to 4 with a single developer, three times in a row.
- **Agent pipelines on top of it.** A tracker ticket goes in, agents find the code and the design context, implement inside that architecture, and the result is checked against acceptance criteria written *before* the code. The order matters: agents write maintainable code only when the codebase underneath is uniform.
- **Shipping solo.** [Garage Simulator](https://github.com/zakhar-talai/garage-simulator-showcase): the first release built by hand in ~5 months part-time, then major updates in 2–3 developer-weeks each with the agent pipeline.

**Public tooling from that pipeline**

| Repo | What it is |
|---|---|
| [unity-project-mcp](https://github.com/zakhar-talai/unity-project-mcp) | MCP server: agents read prefabs, scenes, configs and localization without the Unity Editor, and catch wiring bugs that aren't compile errors |
| [unity-agent-skills](https://github.com/zakhar-talai/unity-agent-skills) | `/task` → `/verify` → `/localize`: ticket to verified feature, with evidence for every acceptance criterion |
| [unity-battlepass-module](https://github.com/zakhar-talai/unity-battlepass-module) | A feature packaged as a drop-in module: pure C# core, data-driven config, one interface to implement |
| [garage-simulator-showcase](https://github.com/zakhar-talai/garage-simulator-showcase) | How a solo mobile game was built and updated, with honest numbers |

**Stack:** Unity · C# · Zenject · UniTask · Addressables · URP · Python for tooling · MCP · Claude Code

Tashkent, Uzbekistan · remote, open to relocation · open to **Game AI Engineer / AI-Native Software Engineer** roles in mobile games
[LinkedIn](https://www.linkedin.com/in/zahar-talai/)
