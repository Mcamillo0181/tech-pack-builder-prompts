# Tech Pack Builder: Prompt Development

Tech Pack Builder is an AI app that helps owners of small streetwear and casualwear brands create a tech pack for one garment at a time. A tech pack is the document a factory uses to sample and produce a garment. Most people starting a brand don't have technical design training, so their first tech packs often go out missing tolerances, fabric weights, colour codes or print placements. The app walks them through each section, fills in clearly labelled defaults, catches missing or conflicting details and puts everything into one organized tech pack with a version number.

It supports five garments: tees, long sleeves, hoodies, sweatpants and pants.

Matt and Thomas Riley built this for our ARIN 121 final project at Queen's University. This repository holds the prompt development. The app code is in a separate repository.

## Links

- Published app: https://tech-pack-builder.ai.studio 
- App code: https://github.com/Mcamillo0181/tech-pack-builder-build

## Files

| File | What it is |
|---|---|
| `system-prompt-initial.md` | The first system prompt,written from our application design |
| `system-prompt-cycle-1.md` | Brand name added as a required input so it's handled the same way every time |
| `system-prompt-cycle-2.md` | Guardrail so the assistant stops inventing specs and labelling them as defaults |
| `system-prompt-cycle-3.md` | Review step split into problems that must be fixed and ones that can wait, with a contrastive example |
| `system-prompt-cycle-4.md` | Exact tolerance listed for every point of measure so results stay consistent between runs. This is the final tested prompt |
| `build-prompt.md` | The prompt used in Google AI Studio Build to create the app. It describes the interface and workflow and includes the Cycle 4 system prompt as the AI's instructions |

Each system prompt file is the full prompt at that stage, not just the change. The tests, observations and reasons behind each change are explained in our project workbook.

## Model and settings

Developed and tested in Google AI Studio Playground with Gemini 3.8 Flash, thinking level Medium, code execution on and Grounding with Google Search on. The published Build app runs on Gemini 3.5 Flash Lite (gemini-3.5-flash-lite) with thinking level Medium, because Gemini 3.8 Flash only allows 20 requests per day on the free tier (Cycle 5)
