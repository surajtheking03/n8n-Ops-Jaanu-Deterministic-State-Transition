🧠 Ops Jaanu — Deterministic State Transitions (Task 26)
📌 Overview

This workflow implements deterministic state control for an event ingestion system built in n8n with PostgreSQL.

It ensures:

✅ Idempotent event handling

✅ Controlled state transitions

✅ Hard guardrails against invalid updates

✅ Soft guardrails for duplicate or out-of-order events

This is an extension of Task 25 (Persistent State & Idempotent Ingestion), adding state-machine behavior.

🏗 Architecture Flow
Trigger
  ↓
Edit Fields (Incoming Event)
  ↓
Query Existing Record (Postgres)
  ↓
IF — Record Exists?
  ├── False → Insert
  └── True  → Deterministic State Check
                   ↓
                IF — Valid Transition?
                   ├── True  → Update Status
                   └── False → Mark as Ignored (Soft Guardrail)

🧠 Deterministic Rule Logic

This workflow enforces the following rule:

Only update an event if the current database status is "received" and the incoming status is "processed".

All other transitions are safely redirected to "ignored".

Expression used inside IF node (Boolean Mode):
{{$json.status === "received" && $node["Edit Fields"].json["status"] === "processed"}}


This guarantees:

No accidental overwrites

No backward transitions

No silent state corruption

🗄 Database Schema

Table used:

CREATE TABLE IF NOT EXISTS ops_events (
  id SERIAL PRIMARY KEY,
  event_id TEXT UNIQUE NOT NULL,
  event_name TEXT NOT NULL,
  source TEXT NOT NULL,
  status TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

🧪 How To Test
Scenario 1 — First Event (Insert Path)

Set status = "received" in Edit Fields

Run workflow

Confirm row is inserted

Scenario 2 — Valid Transition (received → processed)

Ensure DB row has status = "received"

Set status = "processed" in Edit Fields

Run workflow

Row updates successfully

Scenario 3 — Invalid Transition (processed → processed)

Ensure DB row has status = "processed"

Set status = "processed" again

Run workflow

Row is marked "ignored"

🛡 Guardrail Philosophy

This workflow avoids:

Blind updates

Silent overwrites

Open-ended IF branches

Ambiguous state logic

Every branch produces a deterministic outcome.

🔐 Security Notice (Before Publishing)

This workflow uses PostgreSQL credentials inside n8n.

Before pushing to GitHub:

Export workflow JSON.

Remove all "credentials" blocks from every node.

Recreate credentials manually after importing.

Never commit:

Credential IDs

Passwords

Local file paths

Database hostnames

Keep infrastructure private.

🚀 What This Teaches

Deterministic system design

Guardrail-based architecture

Idempotent ingestion patterns

State-machine thinking inside n8n

Production-safe update strategies

📦 Repository Structure
/workflow
  └── task-26-deterministic-state-transitions.json
README.md

🏁 Conclusion

This workflow transforms a basic ingestion pipeline into a controlled state engine.

It introduces discipline into event processing — ensuring every state transition is intentional, validated, and safe.

Made by Suraj with love and support from Agent Jaanu 💛✨