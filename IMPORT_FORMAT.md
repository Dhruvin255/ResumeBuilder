# ResumeForge v33 import format

`resumeforge_data.json` is the full built-in data (your R1 to R4) in this format. The easiest workflow is to edit a copy of it, or a small file with only the parts you're adding. Then load it with **Import data** in the sidebar.

## Rules

- `format` must be exactly `"resumeforge-import/1"`.
- **Bases** (`R1` to `R4`) replace the base with the same ID. `R0` is ignored.
- `alternatives`, `evidence` and `unverified` are **appended** to what's already there.
- `roles`, `projects` and `education` are merged by key.
- Text is used **verbatim**. Write exactly what you want on the page. Keep the en-dash in date ranges (`May – Aug 2025`).
- Only `"status": "APPROVED"` bases can be used without a confirmation prompt. Use `"DRAFT"` for anything you haven't signed off.
- The old top-level `unverified` list is still read, but put new held claims in `evidence` so they keep an `entry` and `id`.
- Any change to the data changes the evidence version, so old cached results stop matching automatically.
- Imports are kept in browser storage. **Export data** downloads the current set. **Reset** returns to the built-in R1 to R4.

## Shape

```json
{
  "format": "resumeforge-import/1",
  "content_version": "2026-12-09.1",

  "roles": {
    "aws": { "company": "Amazon Web Services", "title": "SDE Intern, Redshift Serverless", "dates": "May – Aug 2025" }
  },
  "projects": {
    "layercodec": { "name": "Layer Codec" }
  },
  "education": {
    "usc": { "school": "University of Southern California", "degree": "M.S. Computer Science", "date": "Dec 2026" }
  },

  "bases": {
    "R3": {
      "label": "Multimedia and Algorithms",
      "status": "APPROVED",
      "source": "Dhruvin_Jhaveri_R3_Multimedia.docx",
      "sections": [
        { "type": "experience", "heading": "EXPERIENCE",
          "entries": [ { "key": "aws", "bullets": ["Extended the C++ autoscaling engine to ..."] } ] },
        { "type": "projects", "heading": "ENGINEERING PROJECTS",
          "entries": [ { "key": "layercodec", "header": "Layer Codec | Motion-Adaptive Video Compression", "date": "2026",
                         "bullets": ["Designed a Java 21 codec with ..."] } ] },
        { "type": "education", "heading": "EDUCATION",
          "entries": [ { "key": "usc", "coursework": ["Multimedia Systems Design", "Analysis of Algorithms"] }, { "key": "nmims" } ] },
        { "type": "lines", "heading": "RESEARCH & LEADERSHIP",
          "lines": ["IEEE ICISAA 2024: Co-authored research ..."] },
        { "type": "skills", "heading": "TECHNICAL SKILLS",
          "line": "Java, C++, Python, SQL | FFmpeg, Gradle, JUnit, Linux, Git, OpenCV" }
      ]
    }
  },

  "alternatives": [
    { "entry": "layercodec", "text": "An approved alternative bullet, worded exactly as it should appear." }
  ],

  "evidence": [
    { "id": "E-LCD-X1", "entry": "layercodec", "status": "VERIFIED",
      "text": "A plain factual statement the model may cite when rewording, e.g. what you built, how, and any measured result." }
  ],

  "evidence_held_example": "held claims are ordinary evidence entries with status UNVERIFIED or CONFLICT, e.g.",
  "evidence_more": [
    { "id": "E-PAY-H1", "entry": "paypoint", "status": "UNVERIFIED", "text": "XGBoost credit-risk model at 94% validation accuracy.", "note": "Blocked pending confirmation." }
  ]
}
```

## Field notes

- **Section `type`:** `experience`, `projects`, `education`, `lines` (free lines such as Research & Leadership) or `skills`. Sections render in the order listed. Headings are printed as written.
- **Experience `key`:** must match a key in `roles`. Titles, employers and dates come only from `roles`, never from bullets.
- **Project entries:** carry their own `header` and `date`, so the same project can have a different subtitle in each base. Every project entry also becomes a selectable project variant (`P-LCD-R3` and so on).
- **`alternatives`:** become approved bullets. The tool can use them word for word (EXACT, preselected).
- **`evidence`:** is never printed. It only lets the model propose new wording (REWRITE), which always needs your tick and is checked against the cited evidence's numbers, technologies, scope, ownership and outcomes.
- **Two separate attributes:** `status` is the fact check (`VERIFIED` can be cited; `UNVERIFIED` and `CONFLICT` cannot, and their numbers are blocked from export). `bases` is editorial inclusion: which base resumes already print it. Leaving something out of a base never marks it false, and verified items with `"bases": []` can still be used when a JD makes them relevant.
- **Restoring a held claim:** import an entry with the **same `id`** and `"status": "VERIFIED"`. Evidence merges by `id`, so this replaces the held version.
- **Held claims in the built-in data:** E-AWS-H1 (35%, CONFLICT), E-IMA-H1 (92%, 5,000+), E-PAY-H1 (94%), E-PAY-H2 (deployed, 1,000+ daily), E-BWT-H1 (9µs vs 37µs), E-BWT-H2 (8 CAS points), E-TOX-H1 (F1 0.91), E-LDR-H1 (AUD 4,000), E-LDR-H2 (200+ members), plus older unconfirmed claims.
- **Verified metrics usable outside their base:** E-IMA-V1 (about 90%), E-LCD-V1 (234 JUnit tests), E-LCD-V2 (36–51% smaller files, four clips), E-LCD-V3 (within 0.3 dB PSNR), E-BWT-V1 (14/14 correctness tests).
- **Layer Codec evidence:** the only Layer Codec material in the data right now is the approved bullets in R1 to R4. Add anything further as `evidence` entries with `"entry": "layercodec"`.
