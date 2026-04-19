# Tree Diagram — Daily Reflection Tree

A visual map of all nodes and branching paths.

```mermaid
flowchart TD
    START([🌙 START\nOpening greeting]) --> A1_OPEN

    A1_OPEN["❓ A1_OPEN\n'If today were a weather report...'"]
    A1_OPEN -->|"Clear / Partly Cloudy"| A1_D1_HIGH
    A1_OPEN -->|"Overcast / Stormy"| A1_D1_LOW

    A1_D1_HIGH[/"🔀 A1_D1_HIGH\nroute: agency high"/]
    A1_D1_LOW[/"🔀 A1_D1_LOW\nroute: agency low"/]

    A1_D1_HIGH --> A1_Q_AGENCY_HIGH
    A1_D1_LOW  --> A1_Q_AGENCY_LOW

    A1_Q_AGENCY_HIGH["❓ A1_Q_AGENCY_HIGH\n'When a moment went well, what made it happen?'"]
    A1_Q_AGENCY_LOW["❓ A1_Q_AGENCY_LOW\n'When things got difficult, what was your first instinct?'"]

    A1_Q_AGENCY_HIGH -->|"Prepared / Adapted"| A1_D2_INT
    A1_Q_AGENCY_HIGH -->|"Team came through / Got lucky"| A1_D2_EXT
    A1_Q_AGENCY_LOW  -->|"Control / Push through"| A1_D2_INT
    A1_Q_AGENCY_LOW  -->|"Wait / Felt stuck"| A1_D2_EXT

    A1_D2_INT[/"🔀 A1_D2_INT\nsignal: axis1:internal"/]
    A1_D2_EXT[/"🔀 A1_D2_EXT\nsignal: axis1:external"/]

    A1_D2_INT --> A1_Q_CHOICE
    A1_D2_EXT --> A1_Q_CHOICE_EXT

    A1_Q_CHOICE["❓ A1_Q_CHOICE\n'Think of a deliberate choice today...'"]
    A1_Q_CHOICE_EXT["❓ A1_Q_CHOICE_EXT\n'When something got in your way...'"]

    A1_Q_CHOICE    -->|"Conscious choices"| A1_R_INT
    A1_Q_CHOICE    -->|"Not sure"| A1_R_MID
    A1_Q_CHOICE_EXT -->|"Cause / Unfair"| A1_R_EXT
    A1_Q_CHOICE_EXT -->|"Found control / Unsure"| A1_R_MID

    A1_R_INT["💬 A1_R_INT\n'You see your hand in today...'"]
    A1_R_EXT["💬 A1_R_EXT\n'A hard day pulls attention outward...'"]
    A1_R_MID["💬 A1_R_MID\n'Today felt more reactive...'"]

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT --> BRIDGE_1_2
    A1_R_MID --> BRIDGE_1_2

    BRIDGE_1_2["⟶ BRIDGE_1_2\n'Let's shift — to what you brought to others'"]
    BRIDGE_1_2 --> A2_OPEN

    A2_OPEN["❓ A2_OPEN\n'Which interaction moment feels most familiar?'"]
    A2_OPEN -->|"Helped / Shared"| A2_D1_CONTRIB
    A2_OPEN -->|"Unrecognized / Others not pulling"| A2_D1_ENTITLE

    A2_D1_CONTRIB[/"🔀 A2_D1_CONTRIB\nsignal: axis2:contribution"/]
    A2_D1_ENTITLE[/"🔀 A2_D1_ENTITLE\nsignal: axis2:entitlement"/]

    A2_D1_CONTRIB --> A2_Q_CONTRIB_DEPTH
    A2_D1_ENTITLE --> A2_Q_ENTITLE_DEPTH

    A2_Q_CONTRIB_DEPTH["❓ A2_Q_CONTRIB_DEPTH\n'What was the honest motivation?'"]
    A2_Q_ENTITLE_DEPTH["❓ A2_Q_ENTITLE_DEPTH\n'How long did that feeling stay?'"]

    A2_Q_CONTRIB_DEPTH -->|"Genuine / Expected"| A2_D2_CONTRIB_HIGH
    A2_Q_CONTRIB_DEPTH -->|"Recognition / Show capable"| A2_D2_CONTRIB_MID
    A2_Q_ENTITLE_DEPTH -->|"Briefly"| A2_D2_ENTITLE_LOW
    A2_Q_ENTITLE_DEPTH -->|"Most of afternoon / Still carrying"| A2_D2_ENTITLE_HIGH

    A2_D2_CONTRIB_HIGH[/"🔀 A2_D2_CONTRIB_HIGH\nsignal: axis2:contribution"/]
    A2_D2_CONTRIB_MID[/"🔀 A2_D2_CONTRIB_MID\nsignal: axis2:contribution"/]
    A2_D2_ENTITLE_LOW[/"🔀 A2_D2_ENTITLE_LOW\nsignal: axis2:entitlement"/]
    A2_D2_ENTITLE_HIGH[/"🔀 A2_D2_ENTITLE_HIGH\nsignal: axis2:entitlement"/]

    A2_D2_CONTRIB_HIGH --> A2_R_CONTRIB
    A2_D2_CONTRIB_MID  --> A2_R_CONTRIB_MID
    A2_D2_ENTITLE_LOW  --> A2_R_ENTITLE_LOW
    A2_D2_ENTITLE_HIGH --> A2_R_ENTITLE_HIGH

    A2_R_CONTRIB["💬 A2_R_CONTRIB\n'You gave today, from a genuine place...'"]
    A2_R_CONTRIB_MID["💬 A2_R_CONTRIB_MID\n'You contributed — and recognition played a role...'"]
    A2_R_ENTITLE_LOW["💬 A2_R_ENTITLE_LOW\n'You felt underrecognized and let it pass...'"]
    A2_R_ENTITLE_HIGH["💬 A2_R_ENTITLE_HIGH\n'Not being seen is genuinely hard...'"]

    A2_R_CONTRIB     --> BRIDGE_2_3
    A2_R_CONTRIB_MID --> BRIDGE_2_3
    A2_R_ENTITLE_LOW --> BRIDGE_2_3
    A2_R_ENTITLE_HIGH --> BRIDGE_2_3

    BRIDGE_2_3["⟶ BRIDGE_2_3\n'Last stretch — who else was in your day?'"]
    BRIDGE_2_3 --> A3_OPEN

    A3_OPEN["❓ A3_OPEN\n'Whose experience comes to mind?'"]
    A3_OPEN -->|"Mine"| A3_D1_SELF
    A3_OPEN -->|"My team"| A3_D1_TEAM
    A3_OPEN -->|"Colleague / Customer"| A3_D1_OTHER

    A3_D1_SELF[/"🔀 A3_D1_SELF\nsignal: axis3:self"/]
    A3_D1_TEAM[/"🔀 A3_D1_TEAM\nsignal: axis3:other"/]
    A3_D1_OTHER[/"🔀 A3_D1_OTHER\nsignal: axis3:other"/]

    A3_D1_SELF  --> A3_Q_SELF_DEPTH
    A3_D1_TEAM  --> A3_Q_TEAM_DEPTH
    A3_D1_OTHER --> A3_Q_OTHER_DEPTH

    A3_Q_SELF_DEPTH["❓ A3_Q_SELF_DEPTH\n'Did you notice how someone else was doing?'"]
    A3_Q_TEAM_DEPTH["❓ A3_Q_TEAM_DEPTH\n'What was your primary concern?'"]
    A3_Q_OTHER_DEPTH["❓ A3_Q_OTHER_DEPTH\n'What did you do with that awareness?'"]

    A3_Q_SELF_DEPTH  -->|"Checked in"| A3_D2_MID
    A3_Q_SELF_DEPTH  -->|"Absorbed / No bandwidth"| A3_D2_SELF_LOW
    A3_Q_TEAM_DEPTH  -->|"Coping / Both team+customer"| A3_D2_OTHER_HIGH
    A3_Q_TEAM_DEPTH  -->|"Goals / Visibility"| A3_D2_MID
    A3_Q_OTHER_DEPTH -->|"Helped / Brought others in"| A3_D2_OTHER_HIGH
    A3_Q_OTHER_DEPTH -->|"Acknowledged / Felt it"| A3_D2_MID

    A3_D2_SELF_LOW[/"🔀 A3_D2_SELF_LOW\nsignal: axis3:self"/]
    A3_D2_MID[/"🔀 A3_D2_MID\nsignal: axis3:other"/]
    A3_D2_OTHER_HIGH[/"🔀 A3_D2_OTHER_HIGH\nsignal: axis3:other"/]

    A3_D2_SELF_LOW   --> A3_R_SELF
    A3_D2_MID        --> A3_R_MID
    A3_D2_OTHER_HIGH --> A3_R_OTHER

    A3_R_SELF["💬 A3_R_SELF\n'Today your frame was mostly self-referential...'"]
    A3_R_MID["💬 A3_R_MID\n'You moved between your own experience and others...'"]
    A3_R_OTHER["💬 A3_R_OTHER\n'Today you oriented beyond yourself...'"]

    A3_R_SELF  --> SUMMARY
    A3_R_MID   --> SUMMARY
    A3_R_OTHER --> SUMMARY

    SUMMARY["📊 SUMMARY\nAxis tallies + interpolated\nsynthesis paragraph"]
    SUMMARY --> END

    END([✨ END\n'Rest well. See you tomorrow.'])

    %% Styling
    classDef startEnd    fill:#1a1f3a,stroke:#8b5cf6,stroke-width:2px,color:#c4b5fd
    classDef question    fill:#1a1f3a,stroke:#8b5cf6,stroke-width:1.5px,color:#e0d9ff
    classDef decision    fill:#0f1628,stroke:#374151,stroke-width:1px,color:#9ca3af,stroke-dasharray:4
    classDef reflection  fill:#0d2230,stroke:#06b6d4,stroke-width:1.5px,color:#a5f3fc
    classDef bridge      fill:#1c1a0d,stroke:#f59e0b,stroke-width:1.5px,color:#fde68a
    classDef summary     fill:#1a1509,stroke:#f59e0b,stroke-width:2px,color:#fcd34d

    class START,END startEnd
    class A1_OPEN,A1_Q_AGENCY_HIGH,A1_Q_AGENCY_LOW,A1_Q_CHOICE,A1_Q_CHOICE_EXT question
    class A2_OPEN,A2_Q_CONTRIB_DEPTH,A2_Q_ENTITLE_DEPTH question
    class A3_OPEN,A3_Q_SELF_DEPTH,A3_Q_TEAM_DEPTH,A3_Q_OTHER_DEPTH question
    class A1_D1_HIGH,A1_D1_LOW,A1_D2_INT,A1_D2_EXT decision
    class A2_D1_CONTRIB,A2_D1_ENTITLE,A2_D2_CONTRIB_HIGH,A2_D2_CONTRIB_MID,A2_D2_ENTITLE_LOW,A2_D2_ENTITLE_HIGH decision
    class A3_D1_SELF,A3_D1_TEAM,A3_D1_OTHER,A3_D2_SELF_LOW,A3_D2_MID,A3_D2_OTHER_HIGH decision
    class A1_R_INT,A1_R_EXT,A1_R_MID,A2_R_CONTRIB,A2_R_CONTRIB_MID,A2_R_ENTITLE_LOW,A2_R_ENTITLE_HIGH reflection
    class A3_R_SELF,A3_R_MID,A3_R_OTHER reflection
    class BRIDGE_1_2,BRIDGE_2_3 bridge
    class SUMMARY summary
```

## Node Count Summary

| Type | Count |
|------|-------|
| `start` | 1 |
| `question` | 12 |
| `decision` | 13 |
| `reflection` | 10 |
| `bridge` | 2 |
| `summary` | 1 |
| `end` | 1 |
| **Total** | **40** |

## All Possible Conversation Paths

The tree has **8 terminal reflection profiles** derived from the combinations of:
- Axis 1: `internal` vs `external`
- Axis 2: `contribution` vs `entitlement`
- Axis 3: `other` vs `self`

| Profile Key | Meaning |
|-------------|---------|
| `internal_contribution_other` | Victor · Gives freely · Wide radius |
| `internal_contribution_self` | Victor · Gives freely · Self-frame |
| `internal_entitlement_other` | Victor · Keeps score · Sees others |
| `internal_entitlement_self` | Victor · Keeps score · Self-frame |
| `external_contribution_other` | Victim · Gives freely · Wide radius |
| `external_contribution_self` | Victim · Gives freely · Self-frame |
| `external_entitlement_other` | Victim · Keeps score · Sees others |
| `external_entitlement_self` | Victim · Keeps score · Self-frame |

Each profile has a distinct summary paragraph in `reflection-tree.json → SUMMARY.summaryReflections`.
