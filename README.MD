Phase 9 of 12 — Completed ✅
Blog & Resume Pages

Phase 9 has been implemented successfully. The portfolio now includes a JSON-driven blog architecture, dynamic article pages, a recruiter-friendly resume page, updated navigation and conditional homepage article previews.

All five required project checks passed. Browser testing also passed across 70 page, viewport and theme combinations, including an isolated test build for the article functionality.

No fabricated articles, publication dates, academic qualifications or resume PDFs have been added to your portfolio.

1. Download Phase 9
   Deliverable Download
   Complete incremental Git patch portfolio-phase9.patch
   Updated README Included in the patch
   Blog architecture and validation Included in the patch
   Resume implementation Included in the patch
   Additional content validation tests Included in the patch
   You only need the patch. It contains every created and modified project file.
   Implementation summary Result
   New route patterns 3
   New files 5
   Modified files 9
   Total changed files 14
   Lines added 498
   Lines removed 4
   New application dependencies 0
   Required npm checks 5/5 passed
   Browser test combinations 70/70 passed
   Patch verification ✅ Exact match
   The cumulative project remains preserved in the workspace. The complete runnable ZIP is still scheduled for Phase 12.
2. Existing project inspection
   Before implementation, I checked the working directory, Git state, previous phase documentation, existing source files, JSON records, validation schemas, data helpers, shared components and navigation.
   Previous implementation verification
   Foundation Status
   Phase 1 — Portfolio architecture ✅ Present
   Phase 2 — Next.js and tooling ✅ Present
   Phase 3 — JSON architecture and Zod validation ✅ Present
   Phase 4 — Design system and themes ✅ Present
   Phase 5 — Global layout and navigation ✅ Present
   Phase 6 — Homepage ✅ Present
   Phase 7 — About, Skills, Experience and Journey ✅ Present
   Phase 8 — Projects listing ✅ Present
   Phase 8 — Dynamic project details ✅ Present
   Phase 8 — Category filtering ✅ Present
   Existing project records ✅ Preserved
   Previous documentation ✅ Preserved
   The workspace matched the source tree saved at the end of Phase 8.
   Important README filename verification
   Your concern about README.MD versus README.md was specifically checked.
   Check Actual result
   Existing root README filename README.md
   Existing root README.MD Absent
   Duplicate root README files None
   Git-tracked README filename No tracked files in this workspace
   Existing Git commits No commits in the workspace repository
   File updated README.md
   Duplicate README created No
   The working directory contains the cumulative portfolio source, but its Git repository has no commits or tracked files. Consequently, I could verify the existing filesystem filename and previous saved source tree, but could not establish the filename casing in your remote GitHub repository.

I preserved the existing README.md filename.

The patch was generated using an isolated Git index to avoid altering your actual Git staging area.
Available content verification
Content Inspection result
Approved blog articles None found
Existing blog JSON Absent before Phase 9
Approved resume PDF None found
Professional profile Available
Professional experience Available
Technical skills Available
Learning milestones Available
Featured projects Three available
Education records Empty
These findings determined how the new pages were implemented. 3. New routes
Route Purpose Status
/blog Published article listing ✅ Implemented
/blog/[slug] Individual article details ✅ Implemented
/resume Professional resume ✅ Implemented
/blog/invalid-slug Custom 404 handling ✅ Verified
Updated website route map
#chatgpt-mermaid-_r_3nb_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3nb_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3nb_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3nb_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3nb_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3nb_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3nb_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3nb_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3nb_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3nb_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nb_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nb_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3nb_ p{margin:0;}#chatgpt-mermaid-_r_3nb_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3nb_ .label text,#chatgpt-mermaid-_r_3nb_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .node rect,#chatgpt-mermaid-_r_3nb_ .node circle,#chatgpt-mermaid-_r_3nb_ .node ellipse,#chatgpt-mermaid-_r_3nb_ .node polygon,#chatgpt-mermaid-_r_3nb_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .rough-node .label text,#chatgpt-mermaid-_r_3nb_ .node .label text,#chatgpt-mermaid-_r_3nb_ .image-shape .label,#chatgpt-mermaid-_r_3nb_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3nb_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .rough-node .label,#chatgpt-mermaid-_r_3nb_ .node .label,#chatgpt-mermaid-_r_3nb_ .image-shape .label,#chatgpt-mermaid-_r_3nb_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3nb_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3nb_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nb_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nb_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3nb_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3nb_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nb_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nb_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3nb_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3nb_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nb_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3nb_ .icon-shape,#chatgpt-mermaid-_r_3nb_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3nb_ .icon-shape p,#chatgpt-mermaid-_r_3nb_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3nb_ .icon-shape .label rect,#chatgpt-mermaid-_r_3nb_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nb_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3nb_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3nb_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3nb_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3nb_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3nb_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3nb_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3nb_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nb_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3nb_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nb_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3nb_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3nb_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3nb_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3nb_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .node rect,#chatgpt-mermaid-_r_3nb_ .node circle,#chatgpt-mermaid-_r_3nb_ .node ellipse,#chatgpt-mermaid-_r_3nb_ .node polygon,#chatgpt-mermaid-_r_3nb_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3nb_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3nb_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3nb_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3nb_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nb_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PortfolioHomeAboutSkillsProjectsExperienceJourneyBlogResumeDynamic Project DetailsPublished ArticlesDynamic Article DetailsEmpty StateRelated ArticlesProfessional InformationConditional PDF Download

All existing routes remain available. 4. Blog implementation
4.1 Blog listing page
Route — /blog

The Blog page follows the established visual structure of the Projects page.
Implemented features

- Page introduction
- Responsive article grid
- Article titles
- Short excerpts
- Optional publication dates
- Optional reading times
- Categories
- Technology or topic tags
- Featured article indicators
- Cover image support
- Existing image placeholders
- Individual article links
- Published-only content filtering
- Empty-state handling
- SEO metadata
  Current public appearance
  Because you have not supplied approved articles, the public Blog page displays an honest empty state.
  No articles published yet.

Visitors also receive an Explore projects link so they can continue browsing your portfolio.

No sample articles appear publicly.

Once you add approved articles through JSON and publish them, the listing will populate automatically after rebuilding.
4.2 Individual article pages
Route — /blog/[slug]

The dynamic article implementation supports individual URLs generated from each published article's slug.
Article section Behavior
Title Required
Excerpt Required
Publication date Displayed when supplied
Reading time Displayed when supplied
Category Displayed when supplied
Tags Displayed when available
Featured indication Displayed when enabled
Author Retrieved from existing profile data
Cover image Displayed when supplied
Image placeholder Used when a cover is unavailable
Article body Rendered from validated paragraphs
Back to blog Always available
Related articles Displayed when relevant records exist
Reading experience
The individual article layout includes:

- A constrained reading width
- Comfortable paragraph spacing
- Increased line height
- Responsive heading typography
- Wrapping for long text
- Existing dark and light theme colors
- A clearly visible return link
- Author navigation to the About page
  Related articles
  Related articles are selected when they share a category or at least one tag with the current article.

The implementation excludes:

- The current article
- Draft articles
- Unrelated articles
  A maximum of three related articles is displayed. The entire section remains hidden when there are no relevant matches.

5. Blog JSON architecture
   5.1 New content file
   File: src/data/blog.json

The complete public content file currently contains an empty array.
[]

This is intentional. The architecture is complete and ready for approved content.
5.2 Supported article structure
Field Type Required Purpose
slug String Yes Unique URL identifier
title String Yes Article heading
excerpt String Yes Short article introduction
content String array Yes Article paragraphs
publishedAt Date string No Actual publication date
readingTime Positive integer No Reading time in minutes
category String No Article category
tags String array No Relevant article topics
coverImage.src String No Image path or URL
coverImage.alt String Conditional Description when an image is supplied
featured Boolean No Featured article indicator
status Enum Yes Draft or published
A separate article ID was unnecessary because the validated slug already serves as the unique identifier.
Content format decision
I selected a simple array of plain-text paragraphs for Phase 9.

This keeps content maintenance beginner-friendly and compatible with the existing JSON architecture.

It also avoids introducing a Markdown parser or HTML rendering dependency.

The current implementation supports ordinary long-form text. Rich Markdown features such as syntax-highlighted code blocks, tables and embedded HTML are outside this implementation.
5.3 Publication management
Two publication states are supported.
Status Public listing Individual URL Homepage preview
draft Hidden HTTP 404 Hidden
published Visible Available Eligible
How to add an article

1. Open src/data/blog.json.
2. Follow the documented example structure in README.md.
3. Add your approved title, excerpt and article paragraphs.
4. Provide a unique lowercase slug.
5. Add any confirmed optional information.
6. Keep the status as draft while preparing the article.
7. Change the status to published when ready.
8. Run the content validation and build commands.
   How to unpublish an article
   Change its status from published to draft and rebuild the website.

The article will disappear from public pages while its content remains in the JSON file.

Important: Draft content remains accessible to anyone who can read the source repository. Sensitive or confidential drafts should be kept outside a public repository.

Publication dates do not automatically schedule publication. The status field controls visibility.
5.4 Zod validation and TypeScript
The existing validation architecture has been extended with two schemas and one inferred TypeScript type.
Addition Purpose
postSchema Validates an individual article
blogSchema Validates the complete article collection
Post TypeScript type inferred from the Zod schema
getPublishedPosts() Returns published articles in date order
getPostBySlug() Retrieves a published article by slug
Validation coverage

- Unique article slugs
- Supported slug format
- Nonempty titles
- Nonempty excerpts
- At least one article paragraph
- Valid calendar dates
- Positive integer reading times
- Supported publication status
- Valid HTTP(S) image URLs
- Valid local image paths
- Required alt text for supplied images
- Empty optional image support
  Data flow
  #chatgpt-mermaid-_r_3nr_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3nr_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3nr_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3nr_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3nr_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3nr_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3nr_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3nr_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3nr_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3nr_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nr_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nr_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3nr_ p{margin:0;}#chatgpt-mermaid-_r_3nr_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3nr_ .label text,#chatgpt-mermaid-_r_3nr_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .node rect,#chatgpt-mermaid-_r_3nr_ .node circle,#chatgpt-mermaid-_r_3nr_ .node ellipse,#chatgpt-mermaid-_r_3nr_ .node polygon,#chatgpt-mermaid-_r_3nr_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .rough-node .label text,#chatgpt-mermaid-_r_3nr_ .node .label text,#chatgpt-mermaid-_r_3nr_ .image-shape .label,#chatgpt-mermaid-_r_3nr_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3nr_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .rough-node .label,#chatgpt-mermaid-_r_3nr_ .node .label,#chatgpt-mermaid-_r_3nr_ .image-shape .label,#chatgpt-mermaid-_r_3nr_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3nr_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3nr_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nr_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nr_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3nr_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3nr_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nr_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nr_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3nr_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3nr_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3nr_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3nr_ .icon-shape,#chatgpt-mermaid-_r_3nr_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3nr_ .icon-shape p,#chatgpt-mermaid-_r_3nr_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3nr_ .icon-shape .label rect,#chatgpt-mermaid-_r_3nr_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3nr_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3nr_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3nr_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3nr_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3nr_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3nr_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3nr_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3nr_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nr_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3nr_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3nr_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3nr_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3nr_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3nr_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3nr_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .node rect,#chatgpt-mermaid-_r_3nr_ .node circle,#chatgpt-mermaid-_r_3nr_ .node ellipse,#chatgpt-mermaid-_r_3nr_ .node polygon,#chatgpt-mermaid-_r_3nr_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3nr_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3nr_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3nr_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3nr_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3nr_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}blog.jsonZod ValidationSchema-derived Post TypePublished Content HelpersBlog ListingLatest Homepage ArticlesDynamic Article RoutesPublished article found?Article DetailsCustom HTTP 404Article MetadataRelated Published ArticlesYesNo

The new implementation continues to use the existing strict TypeScript configuration.

No duplicate article interfaces or any types were introduced. 6. Resume page
Route — /resume

The Resume page is designed as a concise, recruiter-friendly representation of the verified portfolio information.

It reads existing content from the same JSON sources used throughout the website.
6.1 Professional introduction
Field Displayed information
Name Mirazul Islam
Professional title Aspiring Software Engineer
Location Bangladesh
Email mirazul.dev@gmail.com
GitHub Existing approved profile
LinkedIn Existing approved profile
Social links follow the visibility settings already defined in social-links.json.
6.2 Professional experience
The confirmed WebAppick experience has been preserved.
Field Information
Company WebAppick
Position Software Developer (Front-End)
Start September 2024
End August 2025
The existing responsibilities are displayed, covering:

- Responsive React interfaces
- Reusable component development
- REST API integration
- User interface improvements
- Frontend consistency
  No additional employment records or invented achievements have been introduced.
  6.3 Technical skills
  Skills remain grouped according to the existing classifications.
  Category Classification
  Frontend development Professional
  Application development Projects
  Backend learning Learning
  This preserves the distinction between professional frontend experience and ongoing backend development practice.

No unsupported percentages or proficiency scores have been added.
6.4 Selected projects
The Resume page automatically retrieves the three existing featured projects.
Project Destination
Zap Shift /projects/zap-shift
EventHive /projects/eventhive
CourseNest /projects/coursenest
EventHive retains its course assignment classification.

The project links allow recruiters to move directly from your resume to the relevant project details.
6.5 Additional sections
Section Current behavior
Professional introduction Visible
Contact information Visible
Work experience Visible
Technical skills Visible
Selected projects Visible
Current learning focus Visible
Education Hidden until verified records exist
PDF download Hidden until a PDF is supplied 7. Resume PDF download preparation
No approved resume PDF was found in the workspace.

Consequently, the Resume page currently has no download button.

The conditional download functionality has been implemented and documented.
How to add your real resume later
Place your approved PDF at the following location.

public/files/resume.pdf

The corresponding public URL will be /files/resume.pdf.

Then rebuild the application.
npm run build

The Resume page checks for a nonempty file at the configured location. When the file is present, the download control becomes available.
PDF condition Download behavior
File missing Hidden
Empty file Hidden
Nonempty file at the configured path Download link enabled
No React component changes or additional JSON configuration are required.

The file check verifies existence and size. It does not inspect the document's contents or establish that it is an authentic PDF. You should place only your approved public resume at that location.

The actual PDF download remains untested because no approved document was available. 8. Homepage integration
A reusable Latest Articles component has been implemented.

Its appearance is conditional on published content.
Published articles available Homepage behavior
0 Entire section hidden
1 One article displayed
2 Two articles displayed
3 Three articles displayed
4 or more Latest three articles displayed
A View all articles link directs visitors to /blog.

The section is positioned after the Experience preview and before the Contact CTA.
Current homepage section order

1. Hero
2. About preview
3. Skills preview
4. Featured projects
5. Experience preview
6. Latest Articles — currently hidden
7. Contact CTA
   The current homepage remains free of empty article cards or placeholder publications.
8. Navigation updates
   The shared navigation now contains nine destinations.
   Navigation item Destination Status
   Home / ✅ Available
   About /about ✅ Available
   Skills /skills ✅ Available
   Projects /projects ✅ Available
   Experience /experience ✅ Available
   Journey /journey ✅ Available
   Blog /blog ✅ New
   Resume /resume ✅ New
   Contact #contact ✅ Preserved
   Navigation improvements

- Added Blog and Resume links.
- Preserved existing route names.
- Adjusted desktop spacing to accommodate the additional destinations.
- Preserved active navigation for nested routes.
- Added scrolling support to the mobile dropdown on shorter screens.
- Preserved keyboard interaction and Escape behavior.
- Preserved the existing theme toggle.
  The Blog navigation item remains active on individual article pages.

The Contact destination continues to use the existing footer anchor. Phase 10 functionality has not been introduced. 10. Files created and modified
Newly created files
File Purpose
src/app/blog/page.tsx Blog listing and empty state
src/app/blog/[slug]/page.tsx Dynamic article pages and metadata
src/app/resume/page.tsx Professional resume and conditional PDF download
src/components/blog/articles.tsx Article cards, metadata and homepage preview
src/data/blog.json Centralized article content
Modified files
File Changes
src/app/page.tsx Conditional homepage article preview
src/components/layout/navigation.tsx Responsive navigation spacing and menu scrolling
src/data/navigation.json Blog and Resume destinations
src/data/pages.json Blog and Resume interface labels
src/lib/data/index.ts Published article data helpers
src/lib/validations/index.ts Blog and article validation schemas
src/types/index.ts Schema-derived Post type
tests/content.ts Additional blog validation tests
README.md Phase 9 documentation and roadmap
Existing foundations preserved
No changes were required to:

- Package dependencies
- Package lockfile
- Global CSS tokens
- Local font files
- TypeScript configuration
- Theme provider
- Theme toggle
- Project records
- Existing project detail implementations
- Professional experience records
- Education records
- Profile information
- Existing skills data
  All new public pages use Server Components.

11. SEO, design and accessibility
    SEO implementation
    Feature Blog Article Resume
    Page title ✅ ✅ ✅
    Description ✅ ✅ ✅
    Open Graph title ✅ ✅ ✅
    Open Graph description ✅ ✅ ✅
    Article-specific metadata — ✅ —
    Author information — ✅ —
    Publication time when available — ✅ —
    Unknown-slug handling — ✅ —
    Canonical URLs remain omitted because the production domain has not been confirmed.
    Design consistency
    The existing visual system has been maintained.

- Space Grotesk headings
- Inter body typography
- Cyan and blue accents
- Semantic theme colors
- Existing content container widths
- Existing card surfaces and borders
- Responsive typography
- Subtle interactions
- Existing image placeholder component
- Existing theme preference behavior
  The Resume page uses a two-column layout from 1024px and a stacked layout on smaller screens.
  Accessibility improvements
- Semantic article and section elements
- Single primary heading per page
- Appropriate article heading levels
- Native links and buttons
- Keyboard-accessible navigation
- Visible focus indicators
- Semantic publication dates
- Descriptive alt-text validation
- Reduced-motion compatibility
- Responsive long-text wrapping
- Scrollable mobile navigation
  The implementation preserves the existing accessibility foundations. A formal WCAG or screen-reader audit was not performed.

12. Actual testing and validation
    12.1 Required npm checks
    All five requested commands were executed.
    Command Actual result
    npm run typecheck ✅ Passed
    npm run lint ✅ Passed
    npm run format:check ✅ Passed
    npm run test:content ✅ Passed
    npm run build ✅ Passed
    The formatting check was repeated after the final README update.

Existing content tests continued to confirm four project records and three featured projects.
12.2 Additional blog validation tests
Additional tests were included in the existing content test suite.
Validation case Result
Valid draft structure accepted ✅ Passed
Duplicate slugs rejected ✅ Passed
Invalid slug rejected ✅ Passed
Unsupported publication status rejected ✅ Passed
Empty title rejected ✅ Passed
Invalid calendar date rejected ✅ Passed
Empty content array rejected ✅ Passed
Invalid reading time rejected ✅ Passed
Unsafe image URL rejected ✅ Passed
Missing alt text for supplied image rejected ✅ Passed
Unknown article lookup ✅ Passed
12.3 Production build
The production build successfully generated the available portfolio routes.
Route Build result
/ ✅ Static
/about ✅ Static
/skills ✅ Static
/experience ✅ Static
/journey ✅ Static
/projects ✅ Static
/projects/zap-shift ✅ Generated
/projects/eventhive ✅ Generated
/projects/coursenest ✅ Generated
/projects/backend-nestjs ✅ Generated
/blog ✅ Static
/blog/[slug] ✅ Dynamic template registered
/resume ✅ Static
/\_not-found ✅ Static
There are currently zero public article detail records. The dynamic article template is ready to generate them when approved posts are supplied.
12.4 Responsive testing — actual portfolio
Production Chromium browser automation was performed against the real portfolio content.

Each cell represents testing in both dark and light themes.
Viewport Blog empty state Resume
320px ✅ Passed ✅ Passed
375px ✅ Passed ✅ Passed
768px ✅ Passed ✅ Passed
1024px ✅ Passed ✅ Passed
1440px ✅ Passed ✅ Passed
20 of 20 combinations passed.

No horizontal document overflow was detected.
12.5 Responsive testing — isolated article build
Since there were no approved articles, I created a separate temporary testing copy containing four article test records and one draft record.

These records were used exclusively to exercise the implementation. They are absent from the portfolio workspace and delivery patch.
Viewport Populated listing Article 1 Article 2 Article 3 Article 4
320px ✅ ✅ ✅ ✅ ✅
375px ✅ ✅ ✅ ✅ ✅
768px ✅ ✅ ✅ ✅ ✅
1024px ✅ ✅ ✅ ✅ ✅
1440px ✅ ✅ ✅ ✅ ✅
Both themes were tested at every width.

50 of 50 isolated article combinations passed.
Combined browser results
Testing environment Passed
Actual portfolio 20/20
Isolated article testing 50/50
Total 70/70
12.6 Functional browser testing
Test Actual result
Blog page loads ✅ HTTP 200
Resume page loads ✅ HTTP 200
Unknown blog slug ✅ HTTP 404
Draft article slug in isolated build ✅ HTTP 404
Four isolated published article routes ✅ HTTP 200
Honest empty Blog state ✅ Passed
Homepage article section hidden without posts ✅ Passed
Latest three published articles selected ✅ Passed
Article publication ordering ✅ Passed
Related article selection ✅ Passed
Draft exclusion ✅ Passed
Missing PDF download control hidden ✅ Passed
Resume displays WebAppick ✅ Passed
Resume project destinations ✅ Passed
Desktop navigation ✅ Passed
Mobile navigation ✅ Passed
Escape-key menu dismissal ✅ Passed
Active navigation states ✅ Passed
Theme switching ✅ Passed
Theme retained across page navigation ✅ Passed
Keyboard focus ✅ Passed
Reduced-motion styles ✅ Passed
Primary heading count ✅ Passed
Open Graph title and description ✅ Passed
Internal page destinations ✅ Passed
Unexpected console errors ✅ None detected
Uncaught browser exceptions ✅ None detected
External profile links
Destination HTTP result
GitHub ✅ 200
LinkedIn ✅ 200
These HTTP checks establish reachability at the time of testing.

Email delivery, actual PDF downloads and real article cover images remain untested. 13. Incremental patch verification
The Phase 9 patch was generated against the verified Phase 8 source tree.

I captured the original source tree before making changes, then applied the generated patch to an independently reconstructed clean copy.
Verification step Result
Verified workspace against saved Phase 8 tree ✅ Passed
Captured clean Phase 8 baseline ✅ Passed
Generated incremental Git diff ✅ Passed
Included all 14 changed files ✅ Passed
Git whitespace check ✅ Passed
Reconstructed original Phase 8 source ✅ Passed
Executed git apply --check ✅ Passed
Applied patch to clean baseline ✅ Passed
Compared resulting Git tree with completed implementation ✅ Exact match
The patch reproduces the complete Phase 9 source from the inspected Phase 8 workspace.

Verified patch: portfolio-phase9.patch

No GitHub push or deployment was performed. 14. Windows 10 and VS Code instructions
You can use these instructions if you want to review Phase 9 locally before the final ZIP delivery.
Step 1 — Download the patch
Save portfolio-phase9.patch in your Windows Downloads folder.
Step 2 — Open the project

1. Open VS Code.
2. Select File → Open Folder.
3. Open your existing Phase 8 portfolio directory.
4. Select Terminal → New Terminal.
5. Choose Command Prompt (CMD).
   The terminal should be inside the directory containing package.json.
   Step 3 — Check your Git state and README casing
   git status
   git ls-files | findstr /I "README"
   dir /b README\*

The supplied patch uses README.md.

If your local Git repository tracks README.MD, preserve that filename and check patch compatibility before proceeding. Avoid creating an additional README with different capitalization.
Step 4 — Verify patch compatibility
git apply --check "%USERPROFILE%\Downloads\portfolio-phase9.patch"

If the command finishes without an error, the patch is compatible with your working files.

If it reports a conflict, stop before applying it and preserve your local changes.
Step 5 — Apply the patch
git apply "%USERPROFILE%\Downloads\portfolio-phase9.patch"
git status

Step 6 — Install dependencies when needed
Phase 9 introduces no application dependency changes.

For a clean installation using Node.js 24 or newer, run:
npm ci

Step 7 — Run all validation checks
npm run typecheck
npm run lint
npm run format:check
npm run test:content
npm run build

Step 8 — Start the development server
npm run dev

Step 9 — Review the new pages
Page Local URL
Homepage http://localhost:3000
Blog http://localhost:3000/blog
Resume http://localhost:3000/resume
Invalid article test http://localhost:3000/blog/invalid-article
Projects http://localhost:3000/projects
Press Ctrl+C to stop the development server. 15. Updated README status
The existing README.md has been updated in place.

The Phase 9 documentation includes:

- Blog architecture
- Blog JSON field descriptions
- Complete example article structure
- Adding an article
- Publishing and unpublishing articles
- Draft visibility behavior
- Article routing and metadata
- Resume page structure
- Adding the approved resume PDF
- Navigation changes
- Responsive behavior
- Validation results
- Known limitations
- Windows CMD instructions
- Updated roadmap
  All previous phase documentation has been retained.

The updated README is included in the delivery patch. No additional README file was created in the repository. 16. Known limitations and pending content
Item Current status
Approved blog articles Awaiting content
Actual publication dates Awaiting content
Article cover images Awaiting content
Approved resume PDF Awaiting document
Education information Awaiting verified records
Production domain Awaiting confirmation
Canonical metadata Deferred
Markdown formatting Plain-text paragraphs currently supported
Scheduled publishing Outside current scope
Physical mobile-device testing Not performed
Windows execution on your computer Not performed
Firefox and Safari testing Not performed
Formal WCAG audit Not performed
The existing theme provider was preserved. As in the previous phases, it uses the visitor's system preference when there is no saved theme selection. Both dark and light appearances were tested.

The GitHub remote was not used as the patch baseline. The verified cumulative workspace served as the baseline. 17. Suggested Git commit
After applying and reviewing the patch locally, you can create the commit.
git add README.md src/app/blog src/app/resume src/app/page.tsx src/components/blog src/components/layout/navigation.tsx src/data/blog.json src/data/navigation.json src/data/pages.json src/lib/data/index.ts src/lib/validations/index.ts src/types/index.ts tests/content.ts

git commit -m "feat: add blog and resume pages"

Recommended commit message
feat: add blog and resume pages

18. Updated 12-phase development roadmap
    Phase Scope Status
    1 Portfolio Analysis & Planning ✅ Completed
    2 Project Initialization & Tooling ✅ Completed
    3 JSON Architecture, Types & Validation ✅ Completed
    4 Design System & Theme Management ✅ Completed
    5 Global Layout & Navigation ✅ Completed
    6 Homepage Implementation ✅ Completed
    7 About, Skills, Experience & Journey ✅ Completed
    8 Projects Showcase & Dynamic Details ✅ Completed
    9 Blog & Resume Pages ✅ Completed
    10 Contact Form & Backend ⏳ Awaiting approval
    11 Scope pending your approval Planned
    12 Final Verification & Complete Runnable ZIP Planned
    Overall progress — 9 of 12 phases completed (75%).

Three phases remain.
Phase 9 final status
Deliverable Status
Blog listing page ✅ Completed
Dynamic article pages ✅ Completed
Blog JSON architecture ✅ Completed
Zod validation ✅ Completed
Schema-derived TypeScript type ✅ Completed
Published and draft management ✅ Completed
Conditional homepage article preview ✅ Completed
Related article functionality ✅ Completed
Professional resume page ✅ Completed
Conditional PDF download preparation ✅ Completed
Navigation integration ✅ Completed
SEO implementation ✅ Completed
Responsive testing ✅ 70/70 passed
Required npm checks ✅ 5/5 passed
Incremental patch ✅ Generated and verified
Existing README updated ✅ Completed
Duplicate README prevention ✅ Confirmed
Cumulative project preservation ✅ Confirmed
GitHub push Not performed
Deployment Not performed
Final ZIP Reserved for Phase 12
Your Phase 9 deliverable
Your final delivery requirement remains unchanged. Phase 12 will consolidate the complete portfolio implementation into one runnable ZIP, including the source code, JSON content, configuration files, package manifest, lockfile, documentation and setup instructions.

You will not need to manually assemble the source files from individual phase reports.

Phase 9 is complete. I have stopped here and will wait for your approval before beginning Phase 10.
