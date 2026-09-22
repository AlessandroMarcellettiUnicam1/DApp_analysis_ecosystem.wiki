The Real-Time Compliance page implements **CODA** (*Compliance mOnitoring for Decentralized Applications*): continuous monitoring of transactions produced by selected smart contracts, evaluation of user-defined **CoBlock** rules, and incremental update of the compliance state of the affected traces.

Open the page from the sidebar under **Analysis → Real Time Compliance**  
(route: `/data-analysis/real-time-compliance`).

The stack must be running (Backend, Frontend, CoBlockly backend, MongoDB, Redis, and the baseline worker). See the root [README](https://github.com/AlessandroMarcellettiUnicam1/DApp_analysis_ecosystem/blob/main/README.md) for configuration.

---

## Overview

The figure shows the Real-Time Compliance page and its main panels.

<img width="567" height="881" alt="image" src="https://github.com/user-attachments/assets/a8953c68-b766-4603-98c3-b8646ea9dc55" />

1. **Base log / XES setup**: chose to upload historical transactions or load them from MongoDB, map Case ID / Activity / Timestamp, and generate the session base log (empty if no log is uploaded).
2. **CoBlock rules**: define one or more compliance rules with the visual editor and add them to the session rule list.
3. **Contracts to monitor**: insert the smart contract address(es) whose confirmed transactions must be observed.
4. **Live monitor controls**: start/stop monitoring and inspect live (or playback) compliance results per rule.

Monitoring observes **newly confirmed blocks**, extracts matching transactions, appends them to the XES traces, and re-checks only the updated traces against the configured rules.

---

## 1. Upload logs or choose from DB (base log)

Before live monitoring starts, the tool builds a **base event log** (XES) for the session. Historical transactions can be included so that compliance already considers past behaviour; if no history is provided, the log starts empty and is filled only by live events.

<img width="563" height="154" alt="image" src="https://github.com/user-attachments/assets/ecb346bb-ad52-4426-ba1f-4d2d3fb3a756" />

1. **Data source**: choose transactions from the **database** (MongoDB collections) or upload a **JSON** file with extracted transaction logs.

2. **Mapping**:
   - **Case ID**: attribute used to group events into traces (e.g. sender → user-centric view, contract → contract-centric view);
   - **Activity**: attribute used as the event name (typically `functionName`);
   - **Timestamp**: attribute used for chronological order (typically the block/transaction time).
3. **Confirm / convert**: generates the base XES log and creates a **session ID** used by the rest of the monitoring flow.

> [!NOTE]
> Live monitoring cannot start until the base XES has been generated successfully (a valid session ID must exist).

---

## 2. Define CoBlock rules

Compliance requirements are expressed with **CoBlock**, a DSL tailored to blockchain execution data (functions, senders, inputs, storage, events, internal calls, temporal constraints, and control-flow patterns).

<img width="559" height="556" alt="image" src="https://github.com/user-attachments/assets/78382400-a083-4d83-83ca-fb7d16126d61" />

Puoi sostituire quel punto così:

1. **Visual editor**: model the rule in CoBlockly (unary constructs such as occurrence / non-occurrence / init / end, or binary constructs such as response / direct response, optionally with time or block-distance constraints).
2. **Rule text / parse**: you can also **type (or paste) the CoBlock rule directly as text** in the rule field, without using the visual editor. In both cases the text is parsed into the internal representation used by the compliance engine.
3. **Defined rules list**: each successfully parsed rule is added to the session list and can be removed if needed. Multiple rules can be monitored in the same session.

---

## 3. Insert a contract to monitor

<img width="562" height="159" alt="image" src="https://github.com/user-attachments/assets/c6eee12d-1e5d-4c20-9f90-5ec777b31d03" />

1. **Contract address**: enter a valid EVM address (`0x…`, 42 characters).
2. **Confirm**: add the address to the monitored set. Several contracts can be monitored together when an application spans multiple smart contracts.
3. **Monitored list**: shows the selected addresses; each entry can be deleted before starting the monitor.

Only transactions involving these contracts (in confirmed blocks) are extracted and forwarded to compliance checking.

---

## 4. Start live monitoring and inspect results

<img width="565" height="723" alt="image" src="https://github.com/user-attachments/assets/26a44c20-32fc-4305-8307-3ca248ac52b5" />

1. **START LIVE MONITOR**: starts the session. The backend listens for new confirmed blocks, extracts matching transactions involving the monitored contracts, updates the affected XES traces, and evaluates the CoBlock rules. While monitoring is active the button is disabled.
2. **STOP MONITOR**: stops the live session.
3. **ENTER PLAYBACK**: switches from the live view to a step-by-step history of already processed blocks (`Previous Step` / `Next Step`, or jump to a specific step). Use **BACK TO LIVE** to return to the latest live result.
4. **Per-rule result panels**: each configured rule is shown in its own panel, with:
   - the **rule text** (e.g. `txEndFunction(function == supply) end`);
   - the current **step** and the related **Confirmed Block** (`Block_<number>`);
   - five counters for the verification states: **COMPLIANT**, **TEMP COMPLIANT**, **TEMP NON-COMPL**, **NON-COMPLIANT**, and **IGNORED**;
   - the **Processed Traces** list for that step, where each entry shows the **Case ID** and its status label (for example *Temporarily Non-Compliant* or *Temporarily Compliant*). Expanding a Case ID shows the associated trace payload.

### Verification states

For each active trace and rule, CODA assigns one of five states:

| State | Meaning |
|-------|---------|
| **Compliant (C)** | The rule is satisfied and future events cannot violate it |
| **Non-Compliant (NC)** | The rule is violated and future events cannot restore compliance |
| **Temporarily Compliant (TC)** | Currently satisfied, but a future extension may cause a violation |
| **Temporarily Non-Compliant (TNC)** | Currently violated, but a future extension may restore compliance |
| **Ignored (I)** | The rule trigger / precondition has not occurred yet |

When a trace reaches a **definitive** state (Compliant or Non-Compliant) for a given rule, it is excluded from further evaluations of that rule.

Expanding a case in the result panel shows the trace payload associated with that compliance outcome for the current step.

---

## Typical workflow

1. Generate the **base XES** (empty or with historical transactions) and set Case ID / Activity / Timestamp.
2. Define one or more **CoBlock** rules and add them to the list.
3. Insert the **smart contract address(es)** to monitor.
4. Press **START LIVE MONITOR** and wait for confirmed blocks involving those contracts.
5. Inspect per-rule counters and traces; use **playback** to revisit earlier steps if needed.
6. Press **STOP MONITOR** when finished.

---

## Troubleshooting

### START LIVE MONITOR stays disabled

Check that:

- the base XES was generated (session ID present);
- at least one monitored contract was added;
- monitoring is not already running.

### No traces appear after start

- Confirm that new blocks actually contain transactions to the monitored contracts.
- Verify Web3 / WebSocket configuration in `Backend/.env` (live monitoring needs a working WebSocket endpoint such as `WS_ALCHEMY_MAINNET_URL`).
- Ensure Redis, the baseline worker, and the CoBlockly backend are running with the Compose stack.

### Empty or unexpected mapping

Case ID, Activity, and Timestamp must match attributes present in the uploaded / extracted log. An incorrect Case ID changes the analysis perspective (e.g. per-user vs per-contract traces).

### Proxy contracts

If storage-related fields are empty, the monitored address may be a proxy. Prefer the **implementation** contract address when the relevant logic and storage live there (same guidance as in the Extraction wiki).