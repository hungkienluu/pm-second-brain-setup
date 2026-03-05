# The PM Second Brain: Proactive Intelligence for Product Leaders

**The Problem:** Most AI adoption fails because it adds "work about the work." PMs spend hours copy-pasting context into chat boxes, only to get generic results.

**The Solution:** A **PM Second Brain** is a reproducible, agentic vault that transforms AI from a "chat box" into a **Proactive Chief of Staff**. It passively ingests your ecosystem (Calendar, Gmail, Drive, Slack) and automatically generates a "Strategic Pulse" every morning, allowing you to move from "Backlog Manager" to "Product Editor."

> **Pro-Tip for Product Leaders:** Use the Daily and Weekly brief templates to hard-code your squad\s operating culture. By customizing the AI\s "Strategic Altitude," you can automatically reinforce principles—like choosing **outcomes over shipping**, prioritizing **product sense over over-analysis**, or balancing **quant with qualitative feedback** in every automated update.

---

## 1. Quick Start: One-Click Setup
If you have an agent harness installed, point it to a new, empty folder and run the setup recipe:

**Via Claude Code:**
```bash
claude "Run the setup-second-brain recipe found in this folder"
```

**Via Codex CLI:**
```bash
codex "Run the setup-second-brain recipe in this folder"
```

**Via Goose:**
```bash
goose run recipes/setup-second-brain.yaml
```

**Via Gemini CLI (preferred because of the cleanest Google Workspace Connection):**
```bash
gemini "Run the setup-second-brain recipe in this folder"
```

### **Prerequisites: The Infrastructure**
To ensure your Second Brain is portable and human-readable, set up these three components first:
1.  **Storage:** Create your folder in **Google Drive** for backup and cross-device sync.
2.  **Local Path:** Use **Google Drive Desktop** to ensure the agent has a local file path to read/write context.
3.  **Interface:** Point **[Obsidian](https://obsidian.md/)** to the folder for a clean, searchable UI to read your briefs and edit your scratchpad.

---

## 2. The High-Leverage Feedback Loop
The Second Brain moves you from "Backlog Manager" to **Product Editor** through a self-reinforcing loop of automation and strategic conversation.

### **Core Automations: The Strategic Pulse**
The system eliminates the "work about the work" by keeping you focused on leverage:
*   **The Daily Pulse (Mon-Fri, 7:00 AM):** The AI synthesizes your Calendar, Gmail, and Slack to identify the top 3 moves that actually drive your OKRs. 
*   **The Weekly Recap (Fri, 4:00 PM):** The AI scans your daily briefs and project docs to summarize the week’s momentum and prepare you for Monday.

### **Conversational Leverage: Talking to your Brain**
Because the AI has your full role context, you can talk to it to collapse ambiguity or find alignment:
*   **Meeting Pre-Mortem:** *"Prep me for this product review. Stress-test it against my OKRs and help me think through the 'Hard Questions\ leadership will ask."*
*   **Framing Ambiguity:** *"I'm working through an ambiguous problem regarding [X]. Help me clarify how to frame this for the engineering leads based on our technical constraints."*
*   **Finding Common Ground:** *"I'm talking to [Person] who sees this differently. What is the common denominator where we can find common ground based on their priorities?"*
### **The Mandatory Mantra (The Memory)**
For the system to work, every agent interaction follows a strict protocol:
1.  **Start with Context:** The agent reads `_AI_CONTEXT.md` to understand your strategic altitude.
2.  **End with a Log:** The agent automatically summarizes the session into a **Session Log**. This ensures the morning "Pulse" is always accurate and the memory is evergreen.

---
## 3. What the Setup Does
1.  **Scaffolds Folders:** Creates `Context`, `Projects`, `Briefs`, and `Notes`.
2.  **Initializes Instructions:** Sets the "Mandatory Mantra" for Claude, Codex, Goose, and Gemini.
3.  **Connects Inputs:** Prompts you to link **Gmail, Calendar, Drive, Slack, and Jira/Linear** via MCP.
4.  **Executes Context Interview:** The AI scans your ecosystem and interviews you to learn your OKRs, stakeholders, and schedule constraints. *Pro-tip: Use a voice dictation app like **Wispr Flow** for your responses to capture high-fidelity context without the typing friction.*

---

## 4. Why This Scales
*   **Agent Agnostic:** The logic lives in the vault (Markdown/YAML), not the tool. You can switch between Claude, Gemini, or Goose and your "Brain" remains intact.
*   **Zero-Friction Ingest:** By giving the AI "eyes" into your workspace (Gmail/Calendar/Drive), you never have to manually "teach" it your context again.
*   **Institutional Memory:** When a team standardizes on this setup, onboarding a new PM takes minutes, not weeks—they simply "onboard" to the existing Second Brain.
*   **Self-Reinforcing Context:** Because the system provides immediate daily value, users are naturally incentivized to keep the AI updated, ensuring context never goes stale.

---
**Status:** Ready for Team Rollout
**Author:** Hung Kien Luu w/ Gemini