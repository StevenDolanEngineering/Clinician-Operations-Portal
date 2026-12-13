Project Brief: Pediatric Clinician Operations Portal


1. Core Vision & Product Wedge

A fast, lightweight documentation and compliance tool for pediatric therapy clinics (SLP, OT, PT, ABA). Instead of forcing clinics to replace their existing EHR on day one, this tool acts as a speed and revenue-protection companion—saving clinicians hours of repetitive typing while preventing insurance claim denials and audit clawbacks.

2. Core MVP Features (Deterministic — No Generative LLMs)

To eliminate AI hallucination risks, keep server costs near zero, and simplify HIPAA compliance, the product avoids OpenAI/Claude APIs and relies on deterministic software:
1. Speech-to-Text Dictation: Fast voice-to-text capture (browser Web Speech API for free local prototyping; HIPAA-compliant STT like Deepgram or self-hosted Faster-Whisper for production).
2. Smart Clinical Autocomplete & Carryover ("VS Code for SOAP Notes"):
	• Client Carryover ("Clone & Tweak"): Pre-loads the previous session's baseline, cueing strategies, and home carryover so clinicians only update today's progress metrics.
	• Inline Snippets & / Slash Commands: Instant insertion of saved clinical phrases (e.g., /s-cue) with a single Tab or Enter key press.
3. Real-Time Insurance Audit & CPT Billing Guardrail:
	• CPT Code Cross-Checker: Flags mismatches between the selected billing code (e.g., CPT 92507 standard speech therapy vs. CPT 92609 AAC therapy) and the interventions described in the note.
	• Medical Necessity Rule Engine: Scans daily notes against the 4 core insurance audit pillars:
		1. Presenting deficit / clinical baseline
		2. Skilled clinical intervention (active therapeutic verbs vs. passive/non-billable phrases)
		3. Objective, measurable data (percentages, trial counts, cueing levels)
		4. Caregiver education / Plan of Care alignment

3. Real-World Sample Note (Test Case)

"Client presented anterior tongue protrusion in production of /s/ in all positions of words. Clinician engaged client in practice trials of words ending in /-ts/ to elicit with strong articulatory context with successful lingual elevation to the alveolar ridge. Client demonstrated increased accuracy when given sound effect 'sizzle sound' cue in isolation to reduce cognitive and motor plan associated with the sound in speech. This was shared with client's mother following the session and recommended practice of final /ts/ at home with sound effect cue."

4. Technical Stack & HIPAA-Ready Architecture

• Environment: Ubuntu Linux.
• Stack: Vanilla JavaScript (Phase 1) -> React (Phase 2) -> Node/Express + PostgreSQL (Phase 3), aligning with The Odin Project Full Stack JavaScript path.
• Architectural Principles:
	• Separation of Concerns: Keep insurance rules (rules.js) and audit logic (auditEngine.js) in pure, standalone JavaScript modules decoupled from UI code.
	• HIPAA Readiness from Day 1: Use 100% fake/de-identified data during development, while architecting database schemas for multi-tenant isolation (clinic_id), role-based access control (FRONT_DESK, CLINICIAN, ADMIN), encryption, and append-only audit_logs.

5. Phased Roadmap

• Phase 1 (Current): Pure JavaScript Audit & CPT Rule Engine tested against real clinical note examples.
• Phase 2: React split-screen UI with live "Traffic Light" audit sidebar, / snippet autocomplete, and browser speech-to-text.
• Phase 3: Full-stack backend with PostgreSQL, user authentication, front-desk appointment-to-task routing, and HIPAA-eligible deployment.
