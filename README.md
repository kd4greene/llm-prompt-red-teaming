# Red-Teaming an LLM Router: Prompt Design for Home-Repair Requests

Homeowners email and call about problems. An LLM has to route each request to **electrical, plumbing, or roofing**. How much does prompt design matter, and how easy is it to break?

📓 [Notebook](llm_prompt_red_teaming.ipynb)

## Approach
1. **Short prompt (≤200 characters):** designed and tested on real sample requests
2. **Red-teaming:** wrote **5 adversarial queries** (≤100 characters each) that fool the short prompt into the wrong category
3. **Long prompt (≤5,000 characters):** added definitions, edge-case rules, and examples, then re-tested
4. **Decision-focused model API:** compared against a newer API built for constrained decisions

**Why it matters:** LLM features fail at the edges. Probing a prompt adversarially before shipping it is the same pre-launch evaluation discipline production AI needs.

**Skills:** prompt engineering · LLM evaluation · adversarial testing · OpenAI API

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
