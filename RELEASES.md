# Releases

## 1.0.0

- Sim Hours run: `01a27e11-59dd-776b-85fc-b2e449077c15`, order `check-order-1` (new_product)
- Built by: vdh-stage-loop (builder gemini:gemini-3.5-flash-lite, examiner groq:openai/gpt-oss-120b)
- Stages passed the gate: calculate_refund_amount
- Left out by the gate (the app uses the model for these): none
- Built at: 2026-12-16T09:35:18Z

## 1.1.0

- Sim Hours run: `01a27e11-59dd-776b-85fc-b2e449077c15`, order `check-change-1` (change)
- Built by: vdh-stage-loop (builder gemini:gemini-3.5-flash-lite, examiner groq:openai/gpt-oss-120b)
- Built at: 2026-12-16T09:35:46Z
- Note: Change order applied to the mold only; the tested helpers in app/rules.py are unchanged. model edits: R2
