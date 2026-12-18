# Tom Emery website: positioning and implementation brief

**Website:** https://tomemery.eu/  
**Review date:** 18 December 2026  
**Purpose:** Give Claude Code a concrete brief for improving the website's framing, credibility, discoverability and ability to generate relevant invitations and collaborations.

## 1. Your task, Claude Code

Implement this brief in the website repository. Start by inspecting the existing code, content, build configuration, repository instructions and deployment workflow. Then make the changes, build the site and review the result. Deliver working changes and a concise implementation report, rather than another strategy document.

The public site identifies Wowchemy as its builder. It appears to be a Hugo Academic/Wowchemy site; **confirm the actual stack and version in the repository**. Prefer extending the existing system. A framework migration is not a requirement and should not become the main task.

Work locally or in the repository's normal preview workflow. This brief authorises implementation and review; production publication should follow Tom's instructions and the repository's deployment process. Check whether pushing a branch automatically publishes before doing so. Preserve unrelated work and existing content URLs.

Treat the draft copy below as the editorial direction. Adapt it for fit and readability, but retain the substantive positioning. Use verified existing content and the source register at the end. Where a claim cannot be verified, omit the disputed detail from public copy, record it in the implementation report and continue with the rest of the work. Do not invent achievements, testimonials, appointments, grant shares, recordings or research findings.

## 2. Strategic diagnosis

The site has substantial material: recent research, readable paper summaries, major infrastructure projects and considerable leadership experience. The portrait and relatively restrained presentation are assets.

The central problem is hierarchy. A visitor must work through a biography and a long research inventory to discover a distinctive intellectual agenda. Research, infrastructure leadership and public relevance appear as separate categories. Their connection should be the main story.

**Recommended positioning:**

> Tom Emery studies how social relationships shape inequality, using linked population data, and leads the research infrastructure that makes this work possible.

This gives the site a recognisable subject, a distinctive way of investigating it and evidence of the ability to make research happen. Preserve Tom's identity as a substantive social scientist alongside his infrastructure leadership. Visitors should remember a research agenda as well as a list of organisational roles.

**Intended audience, in priority order:**

| Audience | What the site should establish | Useful next action |
| --- | --- | --- |
| Researchers and prospective collaborators | A clear agenda connecting families, networks, inequality and population data | Read a relevant study or discuss a collaboration |
| Infrastructure leaders, funders and institutional decision-makers | Specific leadership responsibilities, delivery experience and capabilities enabled | Explore an infrastructure case study or contact Tom |
| Conference organisers, journalists and policy audiences | Topics Tom can explain clearly, with credible examples | Invite Tom to speak, request a comment or reuse his biography |
| Prospective doctoral researchers and students | Intellectual direction and an identifiable research community | Read the research pages and find verified opportunities |

Assume the objective is international academic and research-infrastructure visibility. Do not turn the site into a generic consulting sales page.

### Observations from the live review

| Observed issue | Consequence | Required response |
| --- | --- | --- |
| The opening heading is generic; the first screen prioritises biography, interests and education | The research contribution takes time to identify | Lead with a research proposition and concise evidence |
| Long recent-work and selected-publication sections overlap | The homepage becomes an archive with substantial repetition | Curate three research highlights; retain the full archive separately |
| Project descriptions vary in whether they explain Tom's own contribution | Visitors cannot reliably distinguish leadership from participation | Add consistent role, status, contribution and evidence fields |
| Older project copy includes future recruitment from 2023; a 2026 conference is described prospectively | Fresh publications coexist with visibly stale narrative | Review dates and use appropriate historical or current wording |
| Grant links use a generic certificate label | The template obscures the meaning of the evidence | Use descriptive labels such as “Funding announcement” |
| Main profile university link has `href="www.eur.nl"` | It resolves under the personal domain | Replace it with a valid absolute university/profile URL |
| Contact form action is `https://formspree.io/f/test` | This is not a credible production contact route | Replace with reliable email contact unless a real endpoint exists |
| Homepage HTML description is only the academic rank | Search previews miss subject expertise | Write meaningful titles and descriptions |
| Several visible section titles are H1 elements; search also uses an H1 | The document hierarchy is weak | Use one content H1 and logical section headings |
| Legacy contact and social elements remain, including Skype | Contact presentation feels inconsistently maintained | Keep verified, useful current channels |

These observations come from desktop rendering and read-only inspection of the live page. No contact submission was sent. No mobile usability, performance score, analytics or repository audit was completed during this review; those are implementation checks below.

## 3. Homepage: structure and ready-to-use copy

Use the following order. Aim for roughly 600–850 words of visible editorial text, excluding navigation and bibliographic metadata. The first screen must communicate who Tom is, what he studies and how to continue.

### A. Hero

Use the existing portrait, cropped well and optimised. Keep Tom's name visually prominent. Avoid a full-screen decorative image or a large institutional logo wall.

**Name:** Tom Emery

**Main heading:**

> How social connections shape inequality.

**Supporting copy:**

> I study how families, social networks and institutions shape people's opportunities. My work combines linked population data with computational social science—and builds the research infrastructure needed to ask questions at the scale of whole societies.

**Role line:**

> Associate Professor, Erasmus University Rotterdam · Executive Director, ODISSEI

Retain “Associate Professor” unless a reliable current appointment record or Tom confirms a change. Public sources are inconsistent; see Section 10. Do not silently promote or downgrade the title.

**Primary action:** Explore my research → research overview.  
**Secondary action:** Invite me to speak → speaking/contact section.  
**Quiet text link:** Download CV → the verified current PDF.

Immediately below, show a compact linked evidence row:

- ERC Starting Grant — Childcare Strategies
- Principal Investigator — Macroscope
- Executive Director — ODISSEI

These should link to explanatory pages. Their value is the evidence behind them; no animated counters, award-style badges or unsupported superlatives are needed.

### B. The connecting idea

**Heading:** Studying society through connected lives

**Copy:**

> Childcare decisions, access to support and exposure to social change are shaped by the people around us. I use linked surveys and administrative records to examine these connections across populations. Through ODISSEI and collaborative infrastructure projects, I also help researchers access the data, computing and methods needed to investigate them responsibly.

Follow with three concise research themes. Each must link to relevant studies or a substantive overview, with a specific question rather than an unexplained category label.

| Theme | Suggested copy |
| --- | --- |
| Families, care and inequality | How do family relationships and childcare arrangements create or constrain opportunities? I examine care and employment across the life course, with particular attention to unequal access to support. |
| Population networks and social change | What becomes visible when we study relationships across a population? With collaborators, I use linked records to investigate family structures, workplace connections and the distribution of social resources. |
| Infrastructure for social research | What must researchers be able to access to answer these questions? My infrastructure work connects surveys, administrative data, secure computing and research communities. |

### C. Three flagship projects

Present three concise examples with an explicit role and status. Expand each into a substantial project page. Place scientific purpose before budgets.

**1. Childcare Strategies — understanding unequal access to care**

> My ERC-funded research examines how families organise childcare and how those arrangements relate to social inequality. It brings together linked data and network approaches to investigate the circumstances and relationships surrounding parents' choices.

- Role: Principal Investigator.
- Evidence: ERC Starting Grant; link to the EUR award announcement and relevant research outputs.
- Status: Use verified award/project dates. Remove the old prospective recruitment sentence; add current team details only where sourced.
- Action: Explore childcare research.

**2. Macroscope — building infrastructure to study social change**

> Macroscope is a collaborative programme to connect social, cultural and digital data for research on societal change. As Principal Investigator, I work with partners across ODISSEI and CLARIAH to develop the infrastructure for studying these connections securely.

- Role: Principal Investigator; credit the co-PIs and consortium on the detail page.
- Evidence: EUR announcement identifies Tom as PI and reports €16.8 million in NWO funding for the programme.
- Status: In development. The announcement describes full operation as an ambition for 2030; do not imply that every capability is already available.
- Action: Explore Macroscope.

**3. ODISSEI Deepfield — making smaller groups visible in survey research**

> Deepfield will expand the LISS panel from around 5,000 to 10,000 households. As main applicant, I work with partners to increase the scope for studying groups that are difficult to analyse in smaller samples and to strengthen connections between survey and administrative data.

- Role: Main applicant; do not substitute a different formal role without evidence.
- Evidence: EUR funding announcement and existing project page.
- Status: Expansion programme. The larger panel is a target, not a verified completed outcome.
- Action: Explore Deepfield.

The live site reports €3.5 million for Deepfield. Confirm against a funder/award record before promoting that figure as a prominent metric. The case study works without a headline amount.

### D. Selected research: what the work shows

Feature three papers, each once on the homepage. Preserve full author credit on the publication page and accessible citation metadata. Use a short accessible title plus the formal publication title, venue, year and status on the detail page.

| Accessible heading | Draft summary | Existing destination |
| --- | --- | --- |
| Families extend across households | With Nicolás Soler and Agnieszka Kanas, I examine family structures as connected households. The approach captures relationships that are missed when households are treated as separate units and helps investigate differences in available support. | `/publication/familyhouseholds/` |
| Childcare inequality includes instability | This study follows childcare use and parental employment through children's early years. It finds more fragmented arrangements among lower-SES households, making stability and accessibility important questions alongside affordability. | `/publication/carestrategies/` |
| Workplace connections and pandemic spread | With colleagues, I use employment records to examine connections between regions. The analysis links workplace connectivity to differences in the timing of the Omicron wave and explores implications for regional intervention scenarios. | `/publication/colleaguenets/` |

Verify final publication metadata against publisher records where accessible. These summaries are supported by the site's abstracts; publisher DOI resolution could not be completed for two papers in this review. Do not convert associations or modelled scenarios into demonstrated policy effects.

Add one “View all publications” link. Keep preprints clearly labelled wherever featured.

### E. Speaking and collaboration

**Heading:** Speaking, collaboration and advice

**Copy:**

> I welcome conversations about research collaboration, the development of social science infrastructure and the use of linked population data. I am also available for talks and discussions on social networks and inequality, family and childcare research, and the practical challenges of building research infrastructure.

Offer three topic links or short descriptions:

- **What population networks reveal about inequality:** how linked records extend research beyond individual households.
- **Building the infrastructure social science needs:** connecting research questions with data, secure computing and institutional collaboration.
- **Rethinking childcare inequality:** how families' resources and relationships shape care arrangements.

These are proposed speaking topics, not a fabricated history of delivered talks. Add two to four actual talks, interviews or podcast appearances only after confirming the event, date, title, venue and available recording or slides. Do not create an empty news feed.

Actions: “Invite me to speak” and “Discuss a collaboration”, using the existing public professional email address. On the dedicated page, provide a short biography and reusable headshot with its verified credit and reuse permission.

### F. Contact and footer

Make `tom@odissei-data.nl` visible and clickable; confirm it remains the preferred public address in the repository. Use a copy-email button only if it includes accessible success feedback and the address remains usable without JavaScript.

Default to email. Retain the contact form only if an actual configured endpoint exists and its behaviour can be verified without sending unsolicited messages. Do not leave an apparently working form backed by a test address.

Retain relevant verified professional profile links. Remove Skype and replace obsolete social calls to action. Keep the existing public phone number and office address on the contact page if still current; they need not dominate the homepage. A map is optional and should not impose a heavy page load.

## 4. Navigation and page architecture

Recommended primary navigation: **Research · Infrastructure · Publications · Speaking · About**, with **Contact** as a clear action. Tom's name returns to the homepage. Collapse navigation accessibly on narrow screens.

| Page | Purpose | Minimum content |
| --- | --- | --- |
| Home | Establish the agenda and best evidence | Sections above |
| Research | Explain the scientific programme | Two substantive themes plus methods; selected papers and related projects |
| Infrastructure | Demonstrate contribution and delivery | ODISSEI role; flagship case studies; further selected projects with role and status |
| Publications | Provide a complete scholarly record | Existing archive, consistent metadata, useful filters/search and citations |
| Speaking | Make invitations easy | Topics, verified appearances, short/long bios, image and contact |
| About | Provide professional context | Biography, current appointments, selected previous roles, education, CV and advisory work |
| Contact | Provide reliable routes | Professional email, invitation/collaboration prompts and verified channels |

These are conceptual routes. Reuse existing equivalents rather than changing URLs for neatness. Keep `/publication/`, `/project/`, individual item slugs, PDFs and citation files working. Preserve meaningful legacy homepage anchors such as `#projects`, `#publications` and `#contact`, or provide equivalent landing behaviour. URL redirects alone do not redirect fragment identifiers.

Keep older projects in an archive. Distinguish current research, developing infrastructure and completed projects. Treat IPDLN leadership as an appointment with explicit dates rather than an indefinitely current research project. Preserve its historical record.

Create internal project pages where the current homepage sends visitors directly to an external announcement, especially for the flagship cases. Keep an obvious external evidence link within the page.

### Reusable case-study structure

1. Research problem or practical need, in ordinary language.
2. Tom's exact role and the relevant dates.
3. Collaborators and institutional credit.
4. Contribution: the work he led or performed, supported by evidence.
5. Result or capability: delivered outputs, separately labelled from intended outcomes.
6. Why it matters for research or public understanding.
7. Selected outputs, related papers and source links.
8. A relevant next step for the reader.

Use 300–600 words for each flagship page; avoid repeating an entire grant abstract. For SANE, SSHOC-NL and AI4SOCIAL+, establish the precise contribution before writing personal leadership claims. The existing AI4SOCIAL+ page describes Tom as Erasmus team lead and Barcelona Supercomputing Center as coordinator; preserve that distinction.

## 5. Visual direction

Aim for a confident academic editorial design: strong typography, concise sections, generous but purposeful spacing and visible research evidence.

- Keep a light background, dark text and one principal accent colour. The existing blue is a reasonable starting point. Check contrast rather than choosing a palette solely for appearance.
- Make the hero headline stronger than section labels and institutional credentials. Keep paragraph widths comfortable, approximately 60–75 characters where feasible.
- Use a restrained two-column hero on desktop, with the proposition and actions prominent. Stack naturally on mobile; do not let the portrait push all meaningful copy below the first screen.
- Move degrees and long employment histories to About. They are supporting information, not the opening proposition.
- Use a small number of consistent cards or editorial blocks. Avoid turning every paragraph into a box.
- Use meaningful research figures with captions and permission/licence checks. Do not use decorative network diagrams that imply actual findings, generic AI imagery or stock laboratory photographs.
- Preserve a figure's meaning when cropping. Link complex figures to readable full versions and provide a textual explanation.
- Give logos consistent visual weight when used; keep the research proposition visually dominant.
- Avoid automatic carousels, parallax, autoplay media and animated statistics. Respect reduced-motion preferences.
- Make hover, focus and active navigation states clear. Icon-only links need accessible names.

## 6. Copy standards and biographical assets

Use first person for the homepage and project contribution statements; third person for downloadable biographies. Use British English. Expand specialist acronyms at first use on each substantive page. Explain infrastructure through the research it enables.

Prefer concrete verbs: study, build, lead, connect, test, coordinate and enable. Replace generic enthusiasm with examples. Avoid unsupported labels such as “world-leading”, “pioneer” or “transformative”. Shared achievements must retain shared credit.

### Short biography draft

> Tom Emery is an Associate Professor at Erasmus University Rotterdam and Executive Director of ODISSEI, the Dutch national infrastructure for social science. His research examines how families and social networks shape inequality, using linked population data and computational methods. He leads the ERC-funded Childcare Strategies project and is Principal Investigator of Macroscope, a collaborative programme developing infrastructure for research on social change.

### Longer biography draft

> Tom Emery is an Associate Professor at Erasmus University Rotterdam and Executive Director of ODISSEI, the Dutch national infrastructure for social science. His work connects research on families, social networks and inequality with the development of data and computing resources for social research.
>
> He leads the ERC-funded Childcare Strategies project, which examines how childcare arrangements relate to unequal resources and opportunities. His collaborative research uses linked administrative records and surveys to study family structures, care and connections across populations.
>
> Alongside this research, Tom is Principal Investigator of Macroscope and main applicant for ODISSEI Deepfield. These programmes aim to expand the questions researchers can investigate by connecting data sources, supporting secure analysis and strengthening survey infrastructure. He also served as Deputy Director of the Generations and Gender Programme and is a co-director of the International Population Data Linkage Network for the 2025–2026 term.

Check appointments at implementation time. After the IPDLN term ends, use dated past-tense wording unless an extension is confirmed. Do not automatically extend fixed-term positions.

Keep biographies and role labels in one maintained content source where the framework allows. Ensure publication-page author cards, search previews and structured data use the same current information.

### Funding and impact rules

- Never sum consortium budgets into “funding I secured”. Distinguish the programme total, institutional award and personal grant if shown.
- Describe a research finding, an enabled capability, adoption and societal impact as different kinds of evidence.
- An output that could inform policy is not proof that policy changed.
- A target sample size is not a completed expansion.
- Attribute population-network scale to the particular dataset, year and paper. Do not use a historical population count as a current national population estimate.
- Open science does not mean unrestricted access to sensitive individual records. Describe controlled access, approved research and reproducible methods precisely without implying that personal data can be downloaded openly.

## 7. Implementation and discoverability

### Repository work

Inspect the existing configuration, content taxonomy, templates, redirects, asset pipeline and CI. If Hugo/Wowchemy is confirmed, use supported local overrides and existing content conventions rather than editing vendored theme files. Do not assume paths or theme APIs from a different version.

Keep content separate from presentation. Extend front matter only where it reduces maintenance. Useful fields might include `featured`, `theme`, `role`, `status`, `start_date`, `end_date`, `reviewed_on`, `summary` and `evidence_url`. Reuse equivalent existing fields. Do not add a CMS or backend solely for this redesign.

Make the featured list deliberately curated. Do not populate the entire homepage simply because many records have a legacy featured flag. Use the same publication records for cards and archives, avoiding duplicate metadata.

### Search and sharing

Suggested homepage title:

> Tom Emery | Social Networks, Inequality & Research Infrastructure

Suggested homepage description:

> Tom Emery studies families, social networks and inequality using linked population data, and leads research infrastructure at ODISSEI.

- Provide unique, useful titles and descriptions for substantive pages.
- Add or repair canonical URLs, sitemap and robots configuration. Keep preview environments out of indexing while leaving production discoverable.
- Supply Open Graph/social sharing metadata and a readable share image using approved existing assets. Test the image path and dimensions.
- Maintain valid Person structured data linked to the homepage identity and verified scholarly profiles. Use accurate institutional relationships and current titles. Avoid duplicate conflicting schema from theme defaults and overrides.
- Use scholarly article metadata where supported; preserve author order, DOI, publication year and status. The institutional ORCID listed for Tom is `0000-0001-6137-9577`; verify the destination before adding it to identity links.
- Link research summaries to papers, projects to evidence and biographies to official profiles. Plain HTML links and server-rendered substantive content should work without requiring JavaScript.
- Keep existing Google Scholar, ORCID, LinkedIn and Bluesky links only when verified. Repair malformed relative external links across all templates and content.
- Check the existing CV URL, PDF contents and date. Preserve the URL or redirect if the filename changes; never manufacture an updated CV from incomplete evidence.

### Immediate technical repairs

1. Correct the malformed main Erasmus link. Prefer `https://www.eur.nl/en/people/tom-emery` when linking Tom's appointment.
2. Remove or replace the test Formspree endpoint. Use visible email as the dependable fallback.
3. Search the repository and generated HTML for `file:/`, `/Users/`, development URLs and placeholder endpoints. The live homepage includes a paper PDF link resolving through a local-machine path; repair from a verified public source or remove that individual download action while preserving the publication record.
4. Replace generic certificate labels with destination-specific language.
5. Remove obsolete Skype UI and stale recruitment/event wording. Proofread errors including “Preparedeness”, “enviornments” and “intergrate”.
6. Consolidate heading structure: one main content H1 per page, H2 sections and H3 items; ensure search/dialog titles fit their context.
7. Check generated citation controls, search and project filters. Empty citation markup observed by extraction is not itself proof that the interactive function is broken; test it.
8. Optimise portrait, logos and figures; reserve image dimensions and lazy-load below-fold media. Avoid introducing third-party scripts without a demonstrated need.

## 8. Priorities and validation

### P0 — clear positioning and reliable contact

Implement the hero and central argument, curate the homepage, fix contact and malformed links, repair obvious stale wording, update metadata and verify the build. Deliver a coherent usable site even if some optional materials are unavailable.

### P1 — evidence and invitations

Complete the three flagship cases, research overview, infrastructure overview, speaking page and reusable biography. Preserve and clean the publication archive. Review mobile layout and accessibility.

### P2 — sustainable visibility

Add verified recordings, slides and research explainers when assets exist. Introduce lightweight measurement only through existing approved tooling. Record manual profile-alignment tasks outside the repository. Do not block the core redesign on these items.

### Acceptance checklist

- [ ] A new visitor can identify Tom's research subject, approach and leadership role from the first screen.
- [ ] Research and infrastructure are visibly connected; both have substantive evidence.
- [ ] The homepage features three papers rather than duplicate extensive publication lists.
- [ ] Each flagship clearly distinguishes Tom's role, partners, completed work and future aims.
- [ ] No unsupported rank changes, aggregate personal-funding claims or invented impact statements appear.
- [ ] Invitations, collaboration enquiries and the CV are reachable from the homepage without searching the archive.
- [ ] The production build passes using the repository's documented tooling.
- [ ] Existing important publication/project URLs, assets, citation downloads and homepage anchors still resolve or have appropriate migration handling.
- [ ] Internal link and local asset checks pass. External failures are classified accurately; a denied automated request is not automatically a broken link.
- [ ] No placeholder form endpoints, local-machine links or accidental preview URLs appear in generated production HTML.
- [ ] Home, a research overview, one project, one publication and contact are checked at approximately 375, 768 and 1440 pixels; also check a narrow 320-pixel layout for overflow.
- [ ] Keyboard navigation, skip navigation, menu expansion, focus indicators, form labels if retained, heading order, contrast and image text alternatives are checked.
- [ ] Email actions are inspected without sending unsolicited messages. If a form remains, validate in a controlled test setup and report any delivery limitation.
- [ ] Share metadata, canonical URLs, sitemap and structured data are validated on representative pages.
- [ ] Performance is measured before and after if tooling is available. Report actual results and regressions rather than claiming an unmeasured score.
- [ ] Screenshots or the normal repository preview show the final desktop and mobile result.
- [ ] The implementation report lists changed areas, validation, unresolved factual questions and any missing assets.

Do not add tests that merely mirror static copy. Use the repository's established checks and targeted validation for navigation, generated URLs, forms and rendering behaviour.

## 9. Raising the profile after launch

The website can make Tom's contribution easier to recognise and invitations easier to act on. Distribution and consistent external profiles remain necessary; a redesign alone does not guarantee visibility.

Create a modest editorial routine that Tom can sustain:

- For a significant paper, publish a short explanation of the question, finding and implication, with a figure where permitted. Link to it from professional social posts and relevant institutional coverage.
- For a major talk, add the title, host, date and available recording/slides to the speaking page.
- For a project milestone, update the existing case study with what has actually been delivered and supporting evidence.
- Review current roles, project status, CV and the three homepage selections quarterly.

Suggested future explainer subjects: what household statistics miss about families; what secure population data make possible; and why childcare inequality involves stability as well as cost. Treat these as editorial ideas, not completed authored essays.

If existing analytics permit, compare an initial baseline with the following 8–12 weeks: qualified speaking/collaboration enquiries, visits to flagship pages, clicks to research outputs and CV downloads. Record how invitees discovered Tom where naturally possible. Email-link clicks are a proxy, not verified enquiries. Do not install invasive tracking or promise a numerical increase without a baseline.

## 10. Factual checks and external follow-up

These are limited follow-up tasks. They should not stop the rest of the implementation.

| Item | Evidence or uncertainty | Handling |
| --- | --- | --- |
| Academic rank | Personal site and main EUR profile say Associate Professor; a 2026 EUR event biography uses Professor of Population Sciences | Preserve the established site title pending confirmation of the formal appointment |
| ODISSEI role | Personal site, IPDLN and recent EUR material say Executive Director; main EUR/Pure biography still says Deputy Director | Use Executive Director on the personal site; flag EUR/Pure biography alignment for Tom |
| IPDLN | Official site specifies the 2025–2026 co-directorship | Retain exact term; review wording for 2027 |
| Institutional media feed | EUR profile displays US local-history items that appear unrelated to this research profile | Ask Tom to review possible namesake misattribution; do not import these as speaking/media evidence |
| Appointment start dates | The homepage timeline presents a long ODISSEI period under one title | Verify whether the title changed during that period before rebuilding the timeline |
| Project budgets and status | Programme totals and planned capabilities can be mistaken for personal awards or delivered results | Keep labels and evidence explicit; omit optional numbers if unresolved |
| Talk assets and photo rights | No complete verified speaking archive or image-permission record was examined | Reuse only evidenced assets and record gaps without public placeholders |
| Publication dates | Institutional and personal records sometimes disagree | Prefer publisher bibliographic metadata; distinguish online-first and issue dates |

Do not edit institutional profiles, publish social posts or contact third parties as part of this repository task. Record those recommended actions for Tom.

## 11. Source register

Sources reviewed on 18 December 2026. Recheck time-sensitive claims when implementing later. The sources establish factual content; the strategy, design and draft copy are recommendations.

1. **Personal homepage and desktop DOM:** https://tomemery.eu/ — current content, hierarchy, links, metadata and contact configuration.
2. **Macroscope announcement, EUR, 3 November 2025:** https://www.eur.nl/en/news/netherlands-build-worlds-first-population-level-research-infrastructure — PI attribution, consortium, programme funding and development ambition.
3. **Deepfield announcement, EUR, 13 July 2026:** https://www.eur.nl/en/essb/news/odissei-receives-grant-large-scale-research-infrastructure — main applicant and planned panel expansion.
4. **Existing Deepfield page:** https://tomemery.eu/project/deepfield/ — project narrative, listed budget and timeline; funder confirmation recommended before promoting the budget.
5. **ERC award announcement, EUR, 17 January 2022:** https://www.eur.nl/en/news/erc-starting-grant-tom-emery-research-childcare-and-inequality — award, research agenda and scientific rationale.
6. **Family network paper page:** https://tomemery.eu/publication/familyhouseholds/ — abstract, coauthors and listed publication metadata.
7. **Childcare trajectories paper page:** https://tomemery.eu/publication/carestrategies/ — abstract, methods and findings.
8. **Workplace connectivity paper page:** https://tomemery.eu/publication/colleaguenets/ — abstract, coauthors and findings.
9. **AI4SOCIAL+ project page:** https://tomemery.eu/project/ai4social/ — Erasmus team role and consortium coordinator.
10. **EUR main profile:** https://www.eur.nl/en/people/tom-emery — current displayed academic appointment, outdated ODISSEI biography and media-feed discrepancy.
11. **EUR Pure profile:** https://pure.eur.nl/en/persons/tom-emery/ — institutional identity and ORCID reference; verify before importing metadata.
12. **IPDLN:** https://ipdln.org/ — 2025–2026 co-directorship.
13. **EUR event biography with differing rank:** https://www.eur.nl/en/events/working-visit-prof-dr-maria-leptin-president-european-research-council-netherlands-7-8-july-2026-2026-07-08 — discrepancy to resolve, not sufficient alone to change the title.

## 12. Final deliverables from Claude Code

Return the implemented source changes, a working build/preview, representative desktop and mobile screenshots, and a short report stating:

1. What changed in positioning, content and visitor journeys.
2. What technical defects were fixed.
3. Which checks passed and which could not be completed.
4. Which factual questions or missing assets remain.
5. How Tom can update featured work, biographies and project status without editing templates.

The finished site should make one idea unmistakable: Tom's research on connected lives and his leadership of research infrastructure are parts of the same intellectual programme.
