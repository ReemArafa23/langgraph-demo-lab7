# LangGraph Multi-Agent Demo

This demo implements a simple multi-agent workflow using LangGraph.

- Agents: `researcher` and `writer`
- Supervisor/Router: `supervisor` initializes task; `router` decides whether to loop or hand off to `writer`
- Memory: `MemorySaver` checkpoints state by `thread_id`, and `load_memory` / `save_memory` keep a local snapshot in `memory.json`
- Conditional edge: `router` uses `need_more` to loop back to `researcher`

Run log from a successful execution is saved at `run_log.txt`.

Run:

```bash
pip install -r requirements.txt
python main.py
```
