# Project Proposal Workflow Flowchart

## Visual Flowchart Diagram

```text
                       [ Start ]  (Oval / Terminator)
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ Set Brief Proposal Format in System &   │  (Rectangle / Process)
      │ Assign Coordinator                      │
      └─────────────────────────────────────────┘
                           │
                           ▼
      ╱─────────────────────────────────────────╱
     ╱  Coordinator Sends Format to PI          ╱  (Parallelogram / I/O)
    ╱   (Email / Internet)                     ╱
   ╱─────────────────────────────────────────╱
                           │
                           ▼
      ╱─────────────────────────────────────────╱
     ╱  PI Submits Brief Proposal in Format    ╱  (Parallelogram / I/O)
    ╱─────────────────────────────────────────╱
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ Coordinator Presents Brief Proposal in  │  (Rectangle / Process)
      │ Review Meeting                          │
      └─────────────────────────────────────────┘
                           │
                           ▼
                          ╱ ╲
                        ╱     ╲
                      ╱ Approve ╲        No       ┌──────────────────────────┐
                    ╱  Project?   ╲ ────────────► │ Update Status: Rejected  │ (Rectangle)
                    ╲             ╱               │ in System                │
                      ╲         ╱                 └──────────────────────────┘
                        ╲     ╱                                │
                          ╲ ╱                                  ▼
                           │ Yes                            [ End ] (Oval)
                           ▼
      ┌─────────────────────────────────────────┐
      │ Assign Project Employee to Work with PI │  (Rectangle / Process)
      └─────────────────────────────────────────┘
                           │
                           ▼
      ╱─────────────────────────────────────────╱
     ╱  Request Detailed Proposal from PI      ╱  (Parallelogram / I/O)
    ╱─────────────────────────────────────────╱
                           │
                           ▼
      ╱─────────────────────────────────────────╱
     ╱  PI Shares Detailed Proposal via        ╱  (Parallelogram / I/O)
    ╱   Internet                               ╱
   ╱─────────────────────────────────────────╱
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ Feed Detailed Proposal into System      │  (Rectangle / Process)
      └─────────────────────────────────────────┘
                           │
                           ▼
      ╱─────────────────────────────────────────╱
     ╱  Send Detailed Proposal to HQR          ╱  (Parallelogram / I/O)
    ╱─────────────────────────────────────────╱
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ HQR Reviews Details (Dates, Cost, etc.) │  (Rectangle / Process)
      │ & Approves Project                      │
      └─────────────────────────────────────────┘
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ HQR Generates Sanction Letter           │  (Document / Wavy Base)
      └─────────────────────────────────────────┘
                           │
                           ▼
      ┌─────────────────────────────────────────┐
      │ Update Status: Sanctioned in System     │  (Rectangle / Process)
      └─────────────────────────────────────────┘
                           │
                           ▼
                 [ Project Sanctioned ]  (Oval / Terminator)
```

---

## Step-by-Step Shape & Connector Blueprint

| Step # | Flowchart Shape | Exact Label Text | Connector Path |
| :--- | :--- | :--- | :--- |
| **1** | **Terminator** (Oval) | `Start` | Down to Step 2 |
| **2** | **Process** (Rectangle) | `Set Brief Proposal Format in System & Assign Coordinator` | Down to Step 3 |
| **3** | **Data** (Parallelogram) | `Coordinator Sends Format to PI (Email / Internet)` | Down to Step 4 |
| **4** | **Data** (Parallelogram) | `PI Submits Brief Proposal in Format` | Down to Step 5 |
| **5** | **Process** (Rectangle) | `Coordinator Presents Brief Proposal in Review Meeting` | Down to Step 6 |
| **6** | **Decision** (Diamond) | `Approve Project?` | **Yes** → Down to Step 7<br>**No** → Right to Step 6A |
| **6A** | **Process** (Rectangle) | `Update Status: Rejected in System` | Down to Step 6B |
| **6B** | **Terminator** (Oval) | `End` | *(Terminal End)* |
| **7** | **Process** (Rectangle) | `Assign Project Employee to Work with PI` | Down to Step 8 |
| **8** | **Data** (Parallelogram) | `Request Detailed Proposal from PI` | Down to Step 9 |
| **9** | **Data** (Parallelogram) | `PI Shares Detailed Proposal via Internet` | Down to Step 10 |
| **10** | **Process** (Rectangle) | `Feed Detailed Proposal into System` | Down to Step 11 |
| **11** | **Data** (Parallelogram) | `Send Detailed Proposal to HQR` | Down to Step 12 |
| **12** | **Process** (Rectangle) | `HQR Reviews Details (Dates, Cost, etc.) & Approves Project` | Down to Step 13 |
| **13** | **Document** (Wavy Bottom) | `HQR Generates Sanction Letter` | Down to Step 14 |
| **14** | **Process** (Rectangle) | `Update Status: Sanctioned in System` | Down to Step 15 |
| **15** | **Terminator** (Oval) | `Project Sanctioned` | *(Terminal End)* |