<div align="center">

# Plant Stakeholder Dashboard

**[Live demo](https://choongmh.github.io/Plant-Stakeholder-Dashboard/)** 

<img width="2160" height="1350" alt="01-production-overview" src="https://github.com/user-attachments/assets/f6ffeb92-8942-4b02-8c18-c6d1b13202ad" />


</div>

> 🎓 Built during my **data science internship at an oil & gas company**.
> This public version keeps the real design and logic, but **all plant names, unit names, tags and values are synthetic**.

---

## 🚩 The problem

A large refinery and petrochemical site produces thousands of data points every day, but they were **spread across different platforms**:

| Where the data lived | What it held |
|---|---|
| 🔧 Process historian (PI) | Flows, temperatures and pressures for every unit |
| 📄 Daily shift reports | What happened and why (trips, rate cuts, maintenance) |
| 📊 Separate Excel trackers | Design capacities, utilities and flare numbers |

So a manager who wanted to know *"How is the plant doing today?"* had to:

- ❌ open several systems and piece the numbers together by hand
- ❌ work out for themselves whether a unit was running, starting up or shut down
- ❌ read long reports to find the **reason** behind a change

The result was **no single big-picture view** of the plant, and **no story behind the numbers**.

---

## ✅ The solution

One web page that brings **production, utilities and insight** together for all three complexes (Refinery, Steam Cracker, Petrochemical):

| What managers needed | How the dashboard delivers it |
|---|---|
| **One big picture** | Plant Utilisation (%) for each complex at the top of the page |
| **Unit health at a glance** | 32 colour-coded unit tiles showing Actual, Load % and Design, plus status (Running / Startup / Shutdown / Preservation) |
| **Utilities in the same place** | HP/MP/LP steam, hydrogen balance and flare loss for each complex |
| **The story, not just numbers** | Insight pages that explain *what happened, why, and what to watch*, written with an AI prompt from the data and shift reports |
| **Any time window** | Daily / Weekly / Monthly / Custom period filter that updates every box on the page |
| **Easy to share** | A single HTML file: no install and no server, and it opens in any browser |

---

## ⚙ How it works

```mermaid
flowchart TD
    A["🔧 Process historian (PI)"] -->|Daily PI DataLink pull| B["📊 Excel workbook: Raw_Data"]
    B --> C["🧮 Calc sheets: Units, Utilities, PU, status rules"]
    D["📄 Shift reports"] --> E["🤖 AI insight prompt: Copilot in Excel"]
    C --> E
    E --> F["💾 Stored insight: Daily, Weekly, Monthly"]
    C --> G["⚡ VBA macro: Export JS"]
    F --> G
    G -->|live_data.js| H["🌐 HTML dashboard"]
    H --> I["👔 Managers: one big view"]
```

1. **Pull:** one button pulls only the missing day from the historian and stores it as values.
2. **Calculate:** Excel formulas turn raw tags into production per unit, Load %, unit status and utilities totals.
3. **Explain:** an AI prompt reads the calculated data (plus shift reports) and writes short insight for each complex and period. Finished periods are locked so they are never overwritten.
4. **Publish:** a macro exports everything to one JavaScript data file that the HTML reads. No database or server is needed.
---

## 📖 How to use the dashboard

### 1️⃣ Pick your time window
Use the buttons at the top right: **DAILY**, **WEEKLY**, **MONTHLY** or **CUSTOM**.
Then pick a date, week or month from the box under them. **Every number on the page follows this choice.**

> 🟢 The green line under the date box shows how fresh the data is.

### 2️⃣ Read the big percentage
**Plant Utilisation** shows how much of each complex's capacity is in use. Think of it like a car's fuel gauge: the fuller it is, the harder the plant is working.

### 3️⃣ Scan the unit tiles

<img width="2160" height="1350" alt="02-unit-tiles" src="https://github.com/user-attachments/assets/458dae3d-5283-4df5-9159-1aabffc72885" />


Each tile is one plant unit:

| Part | Meaning |
|---|---|
| **ACT** | What the unit actually produced |
| **LOAD** | Actual ÷ Design, as a % |
| **DESIGN** | Maximum the unit is built for |
| 🟢 RUNNING · 🟠 STARTUP / PRESERVATION · 🔴 SHUTDOWN | Unit status, worked out automatically from the process data |

- **Click a tile** to highlight it. Click **RESET** to clear the highlights.
- **OVERVIEW →** and **INSIGHT →** on each purple column open that complex's detail.

### 4️⃣ Check the utilities

<img width="2160" height="1350" alt="03-utilities-monitoring" src="https://github.com/user-attachments/assets/d9f6540b-8c6c-4df8-8b91-ea37951e7096" />


Scroll down to **Utilities Monitoring** for steam (HP/MP/LP), hydrogen production and consumption, and flaring for each complex. Click **INSIGHT →** for the utilities story.

### 5️⃣ Read the story

<img width="2160" height="1350" alt="04-production-insight" src="https://github.com/user-attachments/assets/8d90f4ff-0138-4c10-ab8b-b8a4cde78636" />


Click **INSIGHT →** on any complex to see:

- a **headline** that sums up the period in one line
- **What happened, why, and the outlook** for Plant Utilisation
- a card for each unit that **pulled performance down**
- charts showing the **PU trend**, **unit load ranking** and a **unit status heatmap**

Switch complex or period with the filter bar, use ‹ › to step through days, or click **Export PDF** to share.

---

## 👤 Author

**Choong Ming Hang**

Data Science student, Universiti Malaya
