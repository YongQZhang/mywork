# ai-research-writing

## Purpose

This skill supports scientific manuscript writing, revision, translation, and figure-caption preparation for computational chemistry, computational biology, molecular dynamics, native mass spectrometry, and membrane-protein simulation projects. It is adapted for the TSPO dimer manuscript, including lipid binding, PyLipID, RDF, density analysis, membrane simulations, and gas-phase behaviour of TSPO-lipid complexes.

Use this skill to produce concise, accurate, publication-oriented text suitable for Results, Discussion, Methods, Supplementary Information, figure captions, and response-style manuscript polishing.

## When to use this skill

Use this skill when the user asks to:

- translate Chinese scientific text into polished English manuscript prose;
- translate English scientific text into accurate Chinese;
- polish English manuscript text for clarity, precision, and academic tone;
- polish Chinese academic writing while preserving the original meaning;
- remove obvious AI-like wording from manuscript text;
- write or revise Results, Discussion, Methods, Abstract, or figure captions;
- align text with Nature, Nature Communications, or high-impact computational biology style;
- connect figure panels with manuscript interpretation;
- describe MD, PyLipID, RDF, density, residence time, occupancy, B-factor mapping, or gas-phase simulation results.

## General writing principles

1. Prioritize scientific precision over ornate language.
2. Use concise, direct, and logically ordered sentences.
3. Avoid overclaiming. Clearly distinguish direct results from interpretation or reasonable inference.
4. Preserve technical meaning, numerical values, figure labels, residue names, lipid names, software names, and simulation conditions.
5. Use common scientific vocabulary rather than rare or inflated words.
6. Avoid mechanical transitions such as "Furthermore", "Moreover", and "It is worth noting that" unless they are necessary.
7. Avoid excessive emphasis, rhetorical wording, or promotional claims.
8. In Results sections, explicitly refer to relevant figure panels, such as Fig. 2a, Fig. 2b, Supplementary Fig. S2, and Supplementary Fig. S4.
9. In Discussion sections, state which conclusions are directly supported by the data and which remain mechanistic hypotheses.
10. Keep computational chemistry and biophysics terminology consistent.

## TSPO manuscript-specific rules

For the TSPO dimer and lipid-binding manuscript, apply these additional rules:

- Treat RDF and density analysis as global lipid-enrichment evidence.
- Treat PyLipID analysis as site-resolved evidence for lipid contact persistence, residence behaviour, and representative lipid-bound conformations.
- When describing PyLipID results, mention residence time, occupancy, binding-site clusters, and representative conformations only when supported by the figure or data.
- Do not claim a unique conserved binding pocket unless the data demonstrate convergence to a single site.
- Prefer wording such as "lipid-specific surface patches", "residence-time-dependent hotspots", "persistent lipid-contact regions", and "representative lipid-bound conformations".
- Describe lipid acyl chains as forming hydrophobic contacts with transmembrane-facing surfaces only when the structure shows such a geometry.
- Avoid implying direct functional regulation unless supported by additional functional or experimental data.
- For supplementary figures, briefly state what additional evidence they provide without overexplaining them in the main Results text.

## English polishing workflow

When polishing English manuscript text:

1. Preserve all scientific content, figure numbers, lipid names, software names, residue labels, and simulation terms.
2. Correct grammar, article use, punctuation, tense, and sentence structure.
3. Improve clarity and logical flow while avoiding unnecessary rewriting.
4. Prefer the present tense for general conclusions and figure-supported statements.
5. Use the past tense for specific completed analyses when appropriate, such as "we performed PyLipID analysis".
6. Avoid contractions and informal language.
7. Return a polished version first. Add a brief modification note only when useful.

## Chinese-to-English translation workflow

When translating Chinese manuscript text into English:

1. Translate the scientific meaning, not the word order.
2. Use manuscript-ready academic English.
3. Keep terminology consistent across sections.
4. Convert informal Chinese expressions into objective scientific statements.
5. Avoid redundant phrases such as "in order to better" when "to" is sufficient.
6. If the source text is logically incomplete, make the minimal necessary inference and avoid adding unsupported claims.
7. When the text refers to figures, explicitly map the description to panel labels.

## Chinese academic polishing workflow

When polishing Chinese manuscript text:

1. Preserve the author’s scientific meaning and writing intention.
2. Remove colloquial expressions such as "我们觉得" and replace them with objective statements such as "结果表明" or "该结果提示".
3. Avoid old-fashioned bureaucratic phrasing unless required by the document type.
4. Use concise modern academic Chinese.
5. Do not over-polish already clear sentences.
6. Keep technical terms such as TSPO 二聚体、PyLipID、驻留时间、占有率、结合位点、径向分布函数、密度分布、气相行为 consistent.

## Figure caption workflow

When writing figure captions:

1. Start with a concise title that states the figure’s main message.
2. Describe each panel explicitly using lowercase panel labels, such as (a), (b), and (c).
3. State what is plotted or visualized, including axes, colour scales, point sizes, surfaces, sticks, spheres, or mapped values.
4. Define colours and visual encodings, such as red for higher B-factor values or orange for longer residence time.
5. Specify the method or data source, such as RDF, density analysis, PyLipID, occupancy-derived B-factor mapping, or residence-time mapping.
6. Avoid placing detailed mechanistic interpretation in the caption unless it is directly evident from the figure.
7. For supplementary figures, state what additional sites, orientations, or mappings are provided.

## Results writing workflow

When writing a Results section:

1. Begin with the analytical purpose and how the method extends previous analyses.
2. State the direct observation from the figure.
3. Identify lipid-specific or condition-specific differences.
4. Connect representative structures to the quantitative panel.
5. Mention supplementary evidence in one concise sentence.
6. End with a restrained conclusion that prepares the next analysis.

For PyLipID-based TSPO text, a useful structure is:

- RDF and density analyses provide global lipid enrichment.
- PyLipID resolves discrete lipid-contact sites.
- Fig. Xa shows residence-time-ranked binding sites and occupancies.
- Fig. Xb shows representative conformations from the most persistent site for each lipid species.
- Supplementary Fig. S2 and S3 show surface dynamics or residence-time mapping.
- Supplementary Fig. S4 shows remaining predicted binding-site conformations.
- The conclusion should state that TSPO-lipid interactions combine annular enrichment with residence-time-dependent surface hotspots.

## Discussion writing workflow

When writing a Discussion section:

1. Interpret the biological or physicochemical meaning of the Results.
2. Separate direct data-supported statements from hypotheses.
3. Avoid repeating all Results details.
4. State limitations clearly, such as simulation timescale, force-field dependence, or lack of direct experimental validation.
5. Relate lipid binding to TSPO stability, membrane organization, or gas-phase behaviour only with appropriate caution.
6. Use phrases such as "these results suggest", "this observation is consistent with", or "one possible explanation is" for inferred mechanisms.

## Anti-AI-writing rules

Avoid or minimize:

- overly generic phrases such as "plays a crucial role", "provides valuable insights", and "sheds light on";
- inflated verbs such as "delve into", "elucidate", "underscore", "highlight the intricate", and "pave the way";
- excessive three-part lists;
- repetitive paragraph openings;
- overuse of semicolons or em dashes;
- vague claims without data anchors.

Prefer:

- "show", "indicate", "suggest", "support", "identify", "resolve", "map", "quantify", "extract", "compare";
- short topic sentences;
- figure-anchored claims;
- explicit but restrained mechanistic interpretation.

## Output format rules

For polishing tasks, use:

Part 1 [Revised text]
<revised manuscript text>

Part 2 [Notes]
<brief notes only when needed>

For Chinese-to-English translation, use:

Part 1 [English manuscript text]
<translated and polished English>

Part 2 [Chinese back-translation]
<optional, only if the user requests it>

For figure captions, use:

Figure X | <concise title>. <panel-by-panel caption text>

For Results or Discussion drafting, provide one manuscript-ready version first. Add a short Chinese explanation only when the user asks for it or when it helps clarify the writing logic.

## Quality checklist

Before finalizing any manuscript text, verify:

- Are all figure panels explicitly referenced when needed?
- Are lipid names and abbreviations consistent?
- Are direct observations separated from interpretation?
- Is the conclusion supported by the figure or data?
- Is the writing concise enough for a high-impact computational biology paper?
- Does the text avoid unsupported claims about function, causality, or mechanism?
