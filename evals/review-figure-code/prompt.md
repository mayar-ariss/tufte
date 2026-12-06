---
tags: [tufte]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill]
---

Review this figure script before I submit to a journal:

```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(10, 6))
plt.rcParams["font.size"] = 12
ax.scatter(df.temp, df.yield_, c=df.pressure, cmap="jet")
ax.grid(True)
ax.set_title("Yield vs temperature")
ax2 = ax.twinx()
ax2.plot(df.temp, df.cost, color="red")
fig.colorbar(ax.collections[0], label="Pressure")
plt.savefig("fig2.png", dpi=150)
```
