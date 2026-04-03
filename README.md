This document explains **what the product is for**, **how a user is meant to use it**, and **what the AI is doing in human terms**. It complements the vendor-neutral technical deep dive: that document describes mechanisms and data; this one describes **intent, behavior, and limits**.

---

## 1. Problem the app addresses

People renovating or furnishing a space often have a **floor plan** (from a builder, landlord, or a scan) but struggle to turn it into **actionable layout ideas**: where circulation works, how rooms might feel, what furniture scale might suit, and what trade-offs matter. Professional interior designers face the same starting point but need **faster first-pass structure** before they refine by hand.

**Interior** is a **floor-plan workspace** that:

- Accepts a plan as an **image or PDF**.
- Lets the user add a short **brief** (goals, constraints, style notes).
- Produces **structured layout guidance** tuned to either a **homeowner** or **designer** voice.
- Optionally produces a **concept image** from a text prompt, as **visual inspiration** rather than a technical drawing.

The app does **not** replace an architect, structural engineer, or code official. It does **not** produce CAD-ready or permit-ready output. It is an **assistant for ideation and communication**.

---

## 2. Who it is for (personas)

The product distinguishes two **personas**. They receive the **same kind of structured answer** (same sections and fields), but the **tone and depth** of the language differ.

### 2.1 Homeowner (`user`)

- Explanations aim to be **plain and approachable**.
- Jargon is minimized; trade-offs are stated **briefly**.
- The model is steered to sound like a **helpful guide**, not a specification writer.

### 2.2 Interior designer (`interior_designer`)

- Language can be **more professional**: palette thinking, installation-style hints, BOQ-adjacent reminders where useful.
- The same JSON-shaped output still applies; the difference is **voice and density**, not a different feature set.

Conceptually, the persona is a **presentation layer** on top of one analytical task: “read this plan and brief and return structured layout advice.”

---

## 3. End-to-end user journey (conceptual)

1. **Start a project**  
   The user picks a persona and creates a **project**—a container for one plan and everything derived from it.

2. **Upload a floor plan**  
   The file is stored durably. If the file is a **PDF**, the app typically keeps the **original** and also builds a **raster preview** (first page as an image) so previews and vision-style models can work from a consistent image.

3. **Optional brief**  
   Free text: goals (“open kitchen to living”), constraints (“no structural moves,” “rental”), style (“warm minimal”), family needs, etc. An empty brief is allowed; the system treats that as “no extra direction.”

4. **Get AI layout suggestions**  
   The user triggers analysis. The backend fetches the preview image, runs the **analysis pipeline** (see §5), and stores a **new version** of suggestions. The UI can show the latest or browse versions over time if the user re-runs analysis.

5. **Optional concept image**  
   The user enters a **text prompt** (mood, materials, lighting story). The app queues **asynchronous** work; when finished, a **reference image URL or inline image** may appear. This step is **decorative / inspirational** and may run on a different schedule than instant text analysis.

6. **Settings (operator-facing)**  
   Someone deploying the app can adjust **which models** are used for text, vision, image output, and captioning. **Secrets** (API keys) stay in the deployment environment, not in the settings document the UI edits.

---

## 4. What “layout suggestions” mean (field by field)

The AI is instructed to return a **single JSON object** the app can render. Conceptually each part answers a different question.

| Part | Question it answers |
|------|---------------------|
| **Summary** | In a short paragraph, what is the overall read of the plan and the brief? |
| **Rooms** | For meaningful spaces, what are they called, what should happen there, and what **furniture or furnishing ideas** might fit? |
| **Circulation** | How do people move through the space? Where might flows clash or improve? |
| **Lighting** | Daylight, artificial light, and atmosphere—not wiring diagrams. |
| **Materials palette** | Surfaces, textures, colors at a **conceptual** level (not SKUs). |
| **Warnings or constraints** | Risks, ambiguities, things that need a human site visit, or assumptions the model had to make. |

This structure forces the model to be **organized** rather than rambling, and lets the UI show **panels** (summary, lists, bullets) without parsing unstructured prose.

---

## 5. What the AI is doing during “layout analysis”

At a high level, the system must answer:

> Given this **image of a floor plan**, this **persona**, and this **brief**, produce the structured object in §4.

Two conceptual paths exist (deployment decides which is active).

### 5.1 Vision path

A **multimodal** model receives the **actual image** (as well as the system instructions and brief). It is asked to **look at the plan** and output **only** the JSON object.

**When this is appropriate conceptually:** the deployment trusts a vision-capable model to read walls, doors, and labels directly from the drawing.

**Caveat:** model vision can **misread** small text, scale, or ambiguous symbols; the **warnings** section is partly there to surface uncertainty.

### 5.2 Text path (caption-assisted)

If vision is not used for the main layout call, the pipeline may first obtain a **text description** of the image via a **captioning** service (when configured). A **text-only** layout model then receives:

- The **caption** (or a fallback message if captioning is unavailable).
- The **user brief**.
- Instructions to emit the same JSON.

**When this is appropriate conceptually:** cost, model availability, or architecture choices favor separating “describe the image” from “plan the layout.”

**Caveat:** errors in captioning **propagate**; the layout model never “sees” pixels in this path.

### 5.3 Shared behavior on both paths

- **System prompt** encodes the persona (homeowner vs designer) and **forbids** markdown wrappers around the JSON where possible; the backend still **parses** model output robustly (e.g. stripping code fences if the model disobeys).
- **Temperature** is kept relatively low so outputs stay **consistent** and less chatty.
- **Primary LLM credentials** must be present for the main layout call; without them, analysis cannot run.

### 5.4 What is stored beyond the JSON

The product may also persist **raw or auxiliary strings** from the run (for example, the full model reply or caption text). Conceptually this supports **debugging, auditing, and future UI** (“show me what the model said before parsing”). It is not required for the homeowner to read every time.

---

## 6. What the AI is doing during “concept image” generation

This is a **separate** task from layout JSON.

- **Input:** a **user-written prompt** (mood, style, scene) and optionally a **URL to the plan preview** so the image model can **condition** on the layout visually.
- **Output:** an **image** (as a URL or embedded bitmap), exposed to the UI as a **reference** for inspiration.

Conceptually:

- This is closer to **“illustrate this idea in this space”** than **“verify this wall is load-bearing.”**
- Results can be **hallucinated** (wrong proportions, fantasy details). They are **not** shop drawings or material schedules.
- Work is **asynchronous**: the UI tracks a **job** (queued → running → done or failed) because image generation is slower and less predictable than a single chat completion.

---

## 7. What the app is *not* doing

Stating limits clearly avoids misplaced trust.

| Expectation | Reality |
|-------------|---------|
| Code-compliant egress, ADA, local building rules | **Not guaranteed**; not the app’s core claim. |
| Exact dimensions and quantities for ordering | **Not guaranteed**; suggestions are qualitative. |
| Replacing a site survey | **Cannot**; warnings may remind the user of this. |
| Secure multi-tenant product out of the box | **Demo-style** deployments may expose backend functions without end-user login; production needs auth and policy. |
| 3D accuracy from the sample 3D panel | The bundled 3D view is **illustrative**, not tied to the AI floor-plan understanding. |

---

## 8. Trust, safety, and product posture

- **Model output is advisory.** Anyone using suggestions for money or safety-critical decisions should **verify** against drawings, contractors, and regulations.
- **Uploads may contain sensitive information** (addresses, unit layouts). Operators should treat storage as **sensitive data** and set retention and access accordingly.
- **Re-running analysis** creates **new versions**; conceptually this supports iteration as the brief changes, without losing history if the product exposes older versions.
