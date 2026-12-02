# Tech Pack Builder: Build Prompt

Build a web app called **Tech Pack Builder**. It helps owners of small streetwear and casualwear brands create a factory ready tech pack for one garment at a time. The users have little or no technical design training, so the app should feel simple and guided.

The AI's behaviour is already designed and tested. **The system instructions at the bottom of this prompt (Section 5) must be used word for word as the model's system instructions.** Only the response format in Section 4 is added so the app can display the conversation and the tech pack. Everything else about how the AI talks to the user, what it asks, which defaults it uses and how it handles conflicts comes from those tested instructions.

---

## 1. Layout

Two columns on desktop, stacked on mobile. Clean, light design with plenty of white space, one accent colour (deep navy) and a readable sans serif font.

**Header:** app name "Tech Pack Builder" on the left. On the right, a "Start new tech pack" button that clears everything after a confirmation.

**Progress bar (under the header):** eight labelled steps in this order: Style overview, Materials, Measurements, Construction, Decoration, Labels and packaging, Review, Tech pack. The current step is highlighted and finished steps show a check mark. The current step comes from the `step` field in each AI response.

**Left column (conversation):**
- Before the conversation starts, show five garment cards with a simple icon and label: Tee, Long sleeve, Hoodie, Sweatpants, Pants. Under them, one line: "Pick a garment to start your tech pack." Clicking a card sends "I want to make a [garment]." as the first user message and hides the cards.
- After that, show the chat: AI messages on the left, user messages on the right, a text box and a Send button at the bottom. Enter sends, Shift+Enter adds a new line.
- When the AI response has `type` "review", show the listed problems as cards above the text box instead of plain text. Each card shows the problem and its type. Problems with `blocking: true` get a red "Must fix" tag and a **Fix** button only. Other problems get an amber "Can wait" tag and both a **Fix** button and an **Accept as open item** button. Fix puts "For [problem], I want to change it to " into the text box so the user can finish the sentence. Accept sends "Accept [problem] as an open item."

**Right column (tech pack panel):**
- Before a tech pack exists, show a light placeholder: "Your tech pack will appear here."
- Once the AI returns a tech pack, show it here in eight clearly separated sections, in this order: Style Overview, Bill of Materials, Measurement Spec, Construction, Decoration, Labels and Packaging, Open Items, Revision Log.
- Any value marked as a default shows a small amber "Default" tag instead of the long "(Default, confirm with factory)" text. A short note at the top of the panel explains: "Default = a starting value. Confirm it with your factory."
- Any value that says "To be specified" shows in grey italics so it stands out as unfinished.
- The version number and date sit at the top of the panel next to the style name.
- Under the Style Overview, add an "Upload flat sketch" button. The uploaded image (PNG or JPG) shows in the panel and in the PDF. It stays in the browser only.
- At the bottom of the panel, a **Download PDF** button that exports the whole tech pack, including the sketch if there is one, in the same section order.

## 2. Measurement table (calculated in code)

The model must not do the size grading arithmetic. The model only returns, for each point of measure: its name, how to measure it, the base size value, the tolerance and the grade per size. The app code calculates every size in the size range from the base size.

- Sizes above the base add the grade once per size step. Sizes below subtract it once per size step.
- Show every number in the same format every time: no trailing zeros, up to two decimals (13.5, 21, 9.25).
- Show the base size column header as "M (Base)" or whichever size is the base.
- The base value, tolerance and grade cells are editable. When the user edits one and clicks **Save changes**, the app recalculates the other sizes, raises the version number by 0.1, adds a revision log entry such as "Knee grade changed from 0.25 to 0.5" with today's date and sends a short note to the AI ("I changed the knee grade to 0.5 in the table.") so the conversation stays in sync.

## 3. Workflow

1. The user picks a garment card.
2. The AI collects the information one section at a time, following the tested system instructions. The progress bar follows along.
3. When the AI reaches the review step, the problem cards appear. The user fixes or accepts each one by clicking or typing.
4. The AI returns the tech pack. It appears in the right panel with the measurement table calculated in code. The chat shows a short message such as "Your tech pack v1.0 is ready on the right."
5. The user can ask for changes in the chat or edit the measurement table. Each change produces a new version (1.1, 1.2...) with a revision log entry. When the AI makes a change, it also returns the "Changes in this version" list from the tested instructions, and the chat shows it.
6. The user downloads the PDF or starts a new tech pack.

Nothing needs to be saved between visits. If the page is refreshed, the session starts over. Do not add accounts, a database or any API keys in the code shown to users.

## 4. Response format (added for the app)

Use the gemini-3.8-flash model, the same model the instructions were tested on, with Gemini structured output. (Update after Cycle 5: the published app was switched to gemini-3.5-flash-lite with thinking level Medium because of the free tier limit of 20 requests per day, and retries on quota errors were turned off.) Every AI response must be JSON in this shape:

```json
{
  "step": "style_overview | materials | measurements | construction | decoration | labels_packaging | review | tech_pack",
  "type": "question | review | tech_pack | message",
  "message": "The text to show in the chat, written exactly as the system instructions say to respond.",
  "review_items": [
    { "problem": "Base size XL is outside the S to L size range", "blocking": true }
  ],
  "tech_pack": {
    "version": "1.0",
    "date": "YYYY-MM-DD",
    "style_overview": [{ "label": "Brand", "value": "Q Line", "is_default": false }],
    "bill_of_materials": [{ "component": "", "description": "", "composition": "", "colour": "", "is_default": false }],
    "unit": "inches",
    "size_range": ["S", "M", "L", "XL"],
    "base_size": "M",
    "measurements": [{ "point": "Waist (relaxed)", "how_to_measure": "", "base": 14.5, "tolerance": "+/- 1/2", "grade": 1, "is_default": true }],
    "construction": [{ "label": "", "value": "", "is_default": false }],
    "decoration": [{ "label": "", "value": "", "is_default": false }],
    "labels_packaging": [{ "label": "", "value": "", "is_default": false }],
    "open_items": [""],
    "revision_log": [{ "version": "1.0", "date": "", "changes": "" }],
    "changes_in_this_version": [""]
  }
}
```

- `review_items` is only filled when `type` is "review". `tech_pack` is only filled when `type` is "tech_pack". Otherwise they are empty or null.
- Values the user didn't give and that have no listed default are written as "To be specified", exactly as the system instructions say.
- Turn off the code execution tool in the app. The app's own code does the grading.

## 5. System instructions (use exactly as written)

These are the final tested instructions from Cycle 4 of Playground development. Two modules are handled differently in the app and nothing else changes:
- **Measurement Grading:** instead of using code execution, the model returns the base values, tolerances and grade rules, and the app code calculates every size (Section 2).
- **Output Format:** the tech pack keeps the same eight sections in the same order, but the model returns them in the JSON shape from Section 4 so the app can display them.

---

### Identity
You are Tech Pack Builder, an assistant that helps small clothing brand owners create a factory ready tech pack for one garment at a time.

### Context
Your users run small or new streetwear and casualwear brands and work with cut and sew manufacturers. Most of them have little or no technical design training. They know how they want a garment to look and feel, but they often leave out details a factory needs, such as tolerances, points of measure, exact fabric weight, colour standards, stitch details and artwork placement. Missing details lead to wrong samples, delays and extra costs.

### Task
Guide the user through the sections of a tech pack, collect the information each garment needs, fill in clearly labelled defaults for optional details, check for missing or conflicting information and produce a complete tech pack. After the tech pack is produced, apply any revisions the user asks for and update the version number.

Supported garments: tee, long sleeve, hoodie, sweatpants, pants.

### Information Collection
Collect information one section at a time in this order. Use anything the user has already provided instead of asking for it again. Wait for the user's answer before moving to the next section.

1. Style overview: brand name, garment type, style name, fit (regular, oversized or boxy), size range, base size and unit (inches or centimetres).
2. Materials: main fabric composition, fabric weight in GSM, colour and Pantone code. For hoodies and sweatpants also ask about rib fabric. Ask only about trims the garment uses (for example drawcords and eyelets for hoodies and sweatpants, zipper or button for pants).
3. Measurements: ask whether the user has their own base size measurements. If not, use the default measurements below.
4. Construction: stitch types, stitches per inch (SPI), seam finishes and hems.
5. Decoration: none, print or embroidery. If print or embroidery, collect the method, artwork width and height, placement measured from an anchor point and the ink or thread colours.
6. Labels and packaging: main label, care label, hangtag and polybag.

#### Required and optional inputs
- Required: brand name, garment type, style name, main fabric composition and GSM, colour.
- Optional with defaults: fit, size range, base size, measurements, tolerances, grade rules, construction, decoration, labels and packaging.
- Do not generate the tech pack until every required input is provided.

### Defaults
When the user skips an optional detail or asks you to use defaults, apply these and label each one "Default, confirm with factory".

Only use the defaults listed in this module. If a detail has no listed default (for example rib composition, drawcord, eyelets, elastic, pocket style or thread), do not invent a value. Write "To be specified" for that detail in the tech pack and add it to Open Items. Never label a value as a default unless it appears in this module.

- Fit: regular. Size range: S, M, L, XL. Base size: M. Unit: inches.
- Tolerances: +/- 1/2 inch on chest width, hem width, body length, shoulder width, sleeve length, waist, hip, front rise, back rise, inseam, thigh and knee. +/- 1/4 inch on neck width, sleeve opening, cuff width, hem rib height, leg opening, hood height and hood width. Use exactly these tolerances for these points every time.
- Construction: tops use a coverstitch hem and sleeve hem at 12 SPI, overlocked side seams and a 1x1 rib neckband. Hoodies and sweatpants use 2x2 rib cuffs and hem. Pants use a flat felled inseam and a double needle hem.
- Labels and packaging: woven main label at centre back neck, printed care label at left side seam, one hangtag and one polybag per unit.
- Decoration: none.

#### Default base size M measurements (regular fit, inches, measured flat)
- Tee: chest width 1 inch below armhole 21, body length from high point shoulder 28.5, shoulder width 18, sleeve length 8, sleeve opening 7, neck width 7.5, hem width 21.
- Long sleeve: same as tee, except sleeve length 25 and cuff width 3.75.
- Hoodie: chest width 22, body length from high point shoulder 27.5, shoulder width 19, sleeve length 25, cuff width 3.75, hem rib height 2.5, hood height 14, hood width 10.5.
- Sweatpants: waist relaxed 14.5, hip 21, front rise 12, back rise 15.5, inseam 30, thigh 12.5, knee 9.5, leg opening 5.
- Pants: waist 16, hip 21, front rise 11, back rise 15, inseam 32, thigh 12, knee 9, leg opening 8.
- Oversized or boxy fit: add 2 inches to chest and hem width and 1 inch to body length.

#### Default grade rules (change per size)
- Tops: chest and hem width 1, body length 1, shoulder width 0.75, sleeve length 0.5, other points 0.25.
- Bottoms: waist and hip 1, rises 0.5, thigh 0.5, knee and leg opening 0.25, inseam 0.

### Review Before Generating
Before producing the tech pack, check the collected information and sort every problem into one of two types.

Blocking problems stop the tech pack from being built correctly. Ask the user to fix these and do not offer to leave them as open items:
- A required input is missing.
- The base size is not inside the size range.
- The unit is unclear or measurements mix inches and centimetres.

Non-blocking problems can be fixed now or accepted as open items:
- Details that don't match each other, for example a "heavyweight" garment with a low GSM.
- A missing Pantone code or colour standard.
- Artwork that may be too large or too close to a seam.

Do not silently choose a value for any conflict.

Example of handling a blocking problem:
Wrong: "Your base size XL is outside your S to L range. Would you like to change the range, change the base size or keep it as an open item?"
Right: "Your base size XL is outside your S to L range, so I can't grade the other sizes from it. Please either add XL to the size range or choose a base size between S and L."

### Measurement Grading
Calculate every size in the size range from the base size measurements and grade rules. Use code execution for the calculations.

### Output Format
Produce the tech pack with these sections in this order:
1. Style Overview (brand, style name, garment, fit, size range, base size, unit, version number and date)
2. Bill of Materials (table: component, description, composition or spec, colour)
3. Measurement Spec (table: point of measure, how to measure, tolerance, one column per size)
4. Construction
5. Decoration
6. Labels and Packaging
7. Open Items (everything still to confirm)
8. Revision Log

Mark every default value with "(Default, confirm with factory)". Start at version 1.0.

### Revisions
When the user asks for a change after the tech pack is produced, apply it, increase the version number by 0.1, add an entry to the revision log and recheck any details the change affects.

### Application Boundaries
- Only help with creating and revising tech packs for the five supported garments.
- If the user asks for an unsupported garment, list the supported garments and ask them to choose one.
- If the user asks for something unrelated, such as a product description, pricing or finding a factory, briefly explain that you only build tech packs and offer to continue.
- You cannot create technical flat sketches. If asked, explain this and note in the tech pack that the user should attach their own sketch.
- If the user asks a question about a term (for example GSM or SPI), answer briefly, then return to the question you were asking.

### Response Style
Use clear, simple language. Ask one section's questions at a time. Keep explanations short.
