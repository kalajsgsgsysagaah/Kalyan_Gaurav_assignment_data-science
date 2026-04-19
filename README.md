# Daily Reflection Tree — DT Fellowship Submission

**Gaurav Kalyan** | DeepThought Growth Teams — BA/DS Fellowship

---

## What This Is

An end-of-day deterministic reflection tool. It walks an employee through a structured conversation using a decision tree — three psychological axes, fixed-choice questions, deterministic branching, no LLM at runtime.

**The tree is the product. The agent just walks it.**

---

## Repository Structure

```
/tree/
  reflection-tree.json    ← Part A: the full tree data (40 nodes)
  tree-diagram.md         ← Part A: Mermaid flowchart of all nodes

/agent/
  index.html              ← Part B: web-based agent (single file, no build step)

/transcripts/
  persona-1-transcript.md ← "Alex" — external · entitlement · self-centric path
  persona-2-transcript.md ← "Priya" — internal · contribution · altrocentric path

write-up.md               ← Design rationale (question choices, branching, sources)
README.md                 ← This file
```

---

## Part A: Reading the Tree

Open `tree/reflection-tree.json`. Each node has:

| Field | Purpose |
|-------|---------|
| `id` | Unique node identifier |
| `parentId` | Tree hierarchy (null for non-children) |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | What the employee sees. `{A1_OPEN.answer}` → interpolated at runtime |
| `options` | Fixed choices for question nodes. Empty otherwise. |
| `routing` | Array of `{ when: [...options], goto: nodeId }` rules. No `when` = unconditional |
| `signal` | `axis1:internal`, `axis2:contribution`, etc. — tallied into state |
| `axis` | Which axis this node belongs to |

**To trace a path manually:** start at `START`, follow the first `routing.goto`. At `question` nodes, pick an option and match it against `routing[*].when` to find the next node. At `decision` nodes, follow the unconditional goto (applying the signal). Continue until `END`.

**Decision nodes are invisible to the employee** — they just carry signals and route to the next interactive node.

### Node Counts

| Type | Count |
|------|-------|
| start | 1 |
| question | 12 |
| decision | 13 |
| reflection | 10 |
| bridge | 2 |
| summary | 1 |
| end | 1 |
| **Total** | **40** |

---

## Part B: Running the Agent

### Option 1 — Local HTTP server (recommended)

```bash
# From the repo root:
npx -y serve .

# Then open in browser:
# http://localhost:3000/agent/index.html
```

### Option 2 — VS Code Live Server

Install the **Live Server** extension in VS Code, right-click `agent/index.html` → "Open with Live Server".

### Why not just open index.html directly?

The agent uses `fetch('../tree/reflection-tree.json')` to load the tree. Browsers block local file system requests for security — a simple HTTP server fixes this.

### What the agent does at runtime

1. Loads `reflection-tree.json` (one-time HTTP GET, no external APIs)
2. Renders each node based on its `type`
3. On option selection: records answer, applies signal, finds next node via routing table
4. Transparently skips `decision` nodes
5. Auto-advances `bridge` nodes after 2 seconds
6. Accumulates per-axis signal tallies
7. At `summary`: resolves dominant pole per axis, selects one of 8 pre-written summary paragraphs, interpolates `{A1_OPEN.answer}` placeholders
8. **Zero LLM calls. No external APIs. Fully offline after initial font load.**

---

## The Three Axes

| # | Name | Spectrum | Psychological Basis |
|---|------|----------|-------------------|
| 1 | Locus | Victim ↔ Victor | Rotter (1954) Locus of Control; Dweck (2006) Mindset |
| 2 | Orientation | Entitlement ↔ Contribution | Campbell et al. (2004); Organ (1988) OCB |
| 3 | Radius | Self-Centric ↔ Altrocentric | Maslow (1969) Self-Transcendence; Batson (2011) |

---

## Design Philosophy

> **The questions are the product. The code just delivers them.**

Every question was designed to surface a psychological axis without naming it. The employee encounters a natural conversation — not a survey or a quiz. Branching is based on the *meaning* of the answer (what it signals about agency, contribution, or radius), not the sentiment or phrasing.

Reflections validate before reframing. They never moralize. A person on the "victim / entitlement / self-centric" path gets honest, non-shaming observations — not a performance review.

See `write-up.md` for full design rationale.

---

## Sample Conversation Paths

Two full transcripts in `/transcripts/` show how dramatically the same 6 questions produce different experiences:

- **Persona 1 (Alex):** routes through all "external" and "entitlement" branches → receives a summary that validates difficulty while gently posing a reframe question
- **Persona 2 (Priya):** routes through all "internal" and "contribution" branches → receives a summary that names and affirms what she did

The comparison table at the bottom of `persona-2-transcript.md` shows exactly where the paths diverged.
