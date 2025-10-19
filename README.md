
---

## 4 — Immutable Event Store (Append-only) (`src/immutable_event_store.py`)

**Code**
```python
#!/usr/bin/env python3
"""
Immutable Event Store (append-only JSONL)
- Provides append, snapshot, and simple projection capabilities
Run: python3 src/immutable_event_store.py
"""
import json, os, time
from typing import Dict, Any, Iterator

STORE = "events.jsonl"

def append(evt: Dict[str,Any]):
    evt_all = {"ts": int(time.time()), **evt}
    with open(STORE, "a", encoding="utf8") as f:
        f.write(json.dumps(evt_all) + "\n")
    return evt_all

def iter_events():
    if not os.path.exists(STORE):
        return
    with open(STORE, "r", encoding="utf8") as f:
        for line in f:
            yield json.loads(line)

def user_balance_projection():
    bal = {}
    for e in iter_events():
        if e.get("type")=="credit":
            bal[e["user"]] = bal.get(e["user"],0) + e.get("amount",0)
        if e.get("type")=="debit":
            bal[e["user"]] = bal.get(e["user"],0) - e.get("amount",0)
    return bal

def demo():
    append({"type":"credit","user":"alice","amount":100})
    append({"type":"debit","user":"alice","amount":30})
    print("Balances:", user_balance_projection())

if __name__ == "__main__":
    demo()
