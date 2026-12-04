# My First Agent: Chemistry Study Buddy 🧪

A simple AI agent built in **n8n**. It answers chemistry questions in plain English and uses a calculator tool for exact numbers, so it does not guess at arithmetic.

This is my first AI agent project.

---

## What it does

- You chat with it inside n8n.
- It explains chemistry topics simply, with real-life examples.
- For calculations (molar mass, moles, concentration, gas laws), it **uses a Calculator tool** and shows each step with units.
- It **remembers the last 10 messages**, so you can ask follow-up questions.
- It politely refuses questions that are not about chemistry.

**Example questions:**
- "What is a mole, explained simply?"
- "Calculate the molar mass of H2SO4."
- "How many moles are in 36 g of water?"
- "Why does ice float on water?"

---

## How it works

```
 [Chat message] ──► [AI Agent] ──► reply
                      │   │   │
          ┌───────────┘   │   └───────────┐
   [Gemini model]  [Simple Memory]  [Calculator tool]
   (the brain)     (last 10 msgs)   (exact maths)
```

| Node | Job |
|------|-----|
| **When chat message received** | Starts the workflow whenever a user sends a chat message |
| **AI Agent** | Reads the message, follows the system prompt, and decides whether to use a tool |
| **Google Gemini Chat Model** | The language model that thinks and writes the answer (`gemini-2.5-flash`) |
| **Simple Memory** | Keeps the recent conversation so follow-up questions make sense |
| **Calculator** | A tool the agent calls for any arithmetic |

---

## How to run it

1. Open n8n (cloud or self-hosted).
2. Create a new workflow, click the **⋯** menu, and choose **Import from File**. Select `my-first-agent.json`.
3. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
4. Open the **Google Gemini Chat Model** node and create a new credential with your API key.
5. Click **Open chat** (bottom of the canvas) and ask a chemistry question.

> 🔒 No API keys are stored in this repo. You add your own credential inside n8n.

---

## What I learned

- The difference between a normal workflow and an **AI agent** (an agent decides for itself when to use a tool).
- How to connect a **model**, **memory**, and **tools** to an AI Agent node.
- How a **system prompt** controls an agent's behaviour.

## Ideas for next versions

- [ ] Add a periodic-table lookup tool
- [ ] Connect it to Telegram or WhatsApp so students can use it on their phones
- [ ] Add a RAG knowledge base from class notes or textbook chapters
- [ ] Generate a short quiz at the end of each topic

---

**Built by:** Javed Gabol · Indus AI Studio
**Tools:** n8n, Google Gemini
