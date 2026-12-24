Phase 11 of 12 — Completed ✅
Final Polish, SEO, Accessibility & Performance Audit

Phase 11 has been implemented, tested and independently verified against the cumulative Phase 10 workspace.

The portfolio now has centralized SEO metadata, configurable canonical URLs, automatic sitemap generation, robots configuration, improved accessibility, reduced initial JavaScript loading and additional production-readiness safeguards.

All six required project commands passed. Browser testing covered all 12 existing public pages across the five requested viewport widths in both themes.

1. Phase 11 deliverables
   Deliverable Download
   Complete incremental Git patch portfolio-phase11.patch
   Updated README and audit report README-phase11.md
   The patch includes all Phase 11 source changes and the updated canonical README.md.
   Completion summary
   Measurement Actual result
   New files 3
   Modified files 25
   Total changed files 28
   Lines added 307
   Lines removed 101
   New application dependencies 0
   Required project checks 6/6 passed
   Contact automated tests 11/11 passed
   Public pages tested 12
   Responsive page and theme combinations 120/120 passed
   External HTTP destinations checked 11/11 returned HTTP 200
   Desktop automated accessibility scans 24
   Initial homepage JavaScript reduction Approximately 14.9%
   Incremental patch verification ✅ Exact match
   Phase 12 has not been started. No final ZIP, GitHub push or deployment has been performed.
2. Existing project and baseline verification
   Before modifying the implementation, I inspected the actual cumulative workspace, including:

- Git status and repository configuration
- AGENTS.md
- README.md and previous phase documentation
- package.json and package-lock.json
- Next.js routes and layouts
- Shared components
- Theme management
- JSON content
- Zod validation
- Existing automated tests
- Contact form and backend
- Project and blog routing
- Existing environment configuration
  Previous phase verification
  Phase Implementation Status
  1 Portfolio architecture ✅ Preserved
  2 Next.js and tooling ✅ Preserved
  3 JSON architecture and validation ✅ Preserved
  4 Design system and theme management ✅ Preserved
  5 Global layout and navigation ✅ Preserved
  6 Homepage ✅ Preserved
  7 About, Skills, Experience and Journey ✅ Preserved
  8 Projects and dynamic details ✅ Preserved
  9 Blog and Resume ✅ Preserved
  10 Contact Form and Backend ✅ Preserved
  Independent Phase 10 verification
  I also recovered the previously delivered Phase 10 patch from your saved files and used it to verify the baseline independently.

The verification process included:

1. Capturing the existing cumulative Phase 10 source tree.
2. Applying the Phase 10 patch in reverse to a separate clean copy.
3. Confirming the resulting source tree matched the previous Phase 9 baseline.
4. Reapplying the Phase 10 patch.
5. Comparing the reconstructed source tree with the inspected workspace.
   Result — Exact match.

This establishes that Phase 11 was implemented against the cumulative Phase 10 source state.
Important GitHub and README finding
I verified that the GitHub repository and the cumulative development workspace have different README files.
Location Actual filename
Cumulative development workspace README.md
GitHub main branch README.MD
The GitHub README contains the previous Phase 10 report. The local workspace README contains the cumulative technical documentation.

The inspected workspace repository also has no tracked commits or configured remote.

I preserved the existing workspace filename and updated README.md in place. No duplicate README file was introduced into the project.
README review links

- Existing GitHub README.MD
- GitHub repository
  The GitHub link still points to the existing remote documentation because you explicitly instructed me not to push changes.

Use the downloadable Phase 11 README above to review the latest implementation. 3. Actual issues identified and fixed
The audit identified several concrete issues in the existing implementation.
Issue identified Phase 11 improvement
Several pages inherited generic root metadata Added page-specific metadata
No shared SEO configuration Created centralized metadata helper
Missing Twitter/X metadata Added consistent summary-card metadata
No production site URL configuration Added optional SITE_URL
Missing sitemap Implemented automatic sitemap generation
Missing robots configuration Implemented robots.txt
First visit followed the operating system theme Restored dark-first default
Journey project names were plain text Linked them directly to project details
Journey project CTA still used the homepage anchor Connected it to /projects
Project filters relied primarily on color for selection Added an underline to the selected filter
Project and article images used overly broad size hints Added layout-specific responsive image sizes
Missing-image labels duplicated adjacent headings for assistive technology Made redundant placeholder content decorative
Contact form loaded Zod immediately Deferred browser validation module until submission
Contact validation focus could run while fields were disabled Corrected focus timing after rendering
Contact status region disappeared when empty Kept the live status region available
Contact section lacked a dedicated programmatic form name Associated it with the existing heading
Missing professional experience could leave a broken homepage anchor Added conditional rendering and fallback navigation
Empty About introduction paragraph could render blank Added an approved-content fallback
README still described an early starter project Updated the overview and release instructions
The established visual identity and approved professional information remain unchanged. 4. SEO improvements
4.1 Centralized SEO architecture
New file: src/lib/seo.ts

The shared SEO module handles:

- Page titles
- Page descriptions
- Open Graph titles
- Open Graph descriptions
- Open Graph website and article types
- Twitter/X summary cards
- Production origin validation
- Conditional canonical URLs
- Published article metadata
  This removes repeated metadata construction from individual pages and makes future maintenance more consistent.
  SEO data flow
  #chatgpt-mermaid-_r_3h6_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3h6_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3h6_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3h6_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3h6_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3h6_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3h6_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3h6_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3h6_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3h6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3h6_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3h6_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3h6_ p{margin:0;}#chatgpt-mermaid-_r_3h6_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3h6_ .label text,#chatgpt-mermaid-_r_3h6_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .node rect,#chatgpt-mermaid-_r_3h6_ .node circle,#chatgpt-mermaid-_r_3h6_ .node ellipse,#chatgpt-mermaid-_r_3h6_ .node polygon,#chatgpt-mermaid-_r_3h6_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .rough-node .label text,#chatgpt-mermaid-_r_3h6_ .node .label text,#chatgpt-mermaid-_r_3h6_ .image-shape .label,#chatgpt-mermaid-_r_3h6_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3h6_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .rough-node .label,#chatgpt-mermaid-_r_3h6_ .node .label,#chatgpt-mermaid-_r_3h6_ .image-shape .label,#chatgpt-mermaid-_r_3h6_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3h6_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3h6_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3h6_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3h6_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3h6_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3h6_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3h6_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3h6_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3h6_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3h6_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3h6_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3h6_ .icon-shape,#chatgpt-mermaid-_r_3h6_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3h6_ .icon-shape p,#chatgpt-mermaid-_r_3h6_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3h6_ .icon-shape .label rect,#chatgpt-mermaid-_r_3h6_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3h6_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3h6_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3h6_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3h6_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3h6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3h6_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3h6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3h6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3h6_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3h6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3h6_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3h6_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3h6_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3h6_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3h6_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .node rect,#chatgpt-mermaid-_r_3h6_ .node circle,#chatgpt-mermaid-_r_3h6_ .node ellipse,#chatgpt-mermaid-_r_3h6_ .node polygon,#chatgpt-mermaid-_r_3h6_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3h6_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3h6_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3h6_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3h6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3h6_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Validated Portfolio JSONShared SEO HelperOptional SITE_URLPage Titles and DescriptionsOpen Graph MetadataTwitter/X MetadataConditional Canonical URLsNavigation JSONSitemap GeneratorApproved ProjectsPublished ArticlesRobots Configurationsitemap.xmlrobots.txt

  4.2 Page-specific metadata
  Route Metadata coverage
  / Professional name, title and tagline
  /about Professional introduction
  /skills Technical skills and usage context
  /experience Professional frontend experience
  /journey Learning journey and development progress
  /projects Project showcase introduction
  /projects/[slug] Individual project name and validated summary
  /blog Blog introduction
  /blog/[slug] Published article title and excerpt
  /resume Professional resume overview
  Unknown routes Custom 404 title and indexing restriction
  The current 12 public pages passed the browser checks for unique titles and descriptions.

No new personal achievements, project features, publication dates or professional claims were invented.
4.3 Production site URL
A new optional environment variable has been added.

File: .env.example
RESEND_API_KEY=
CONTACT_FROM_EMAIL=
CONTACT_TO_EMAIL=mirazul.dev@gmail.com
SITE_URL=

SITE_URL should contain your confirmed public HTTPS origin when you are ready to deploy.

It remains empty in the delivered project because your production domain has not been confirmed.
Validation behavior
The configuration rejects malformed or inappropriate values, including:

- Invalid URLs
- Non-HTTPS URLs
- Localhost addresses
- Raw IPv4 addresses
- URLs containing credentials
- URLs containing additional paths
- Query strings
- URL fragments
  The validation cannot verify ownership of a domain. You must configure a domain that you actually control.
  Behavior before and after production configuration
  SEO feature SITE_URL empty Valid production URL configured
  Page titles Available Available
  Page descriptions Available Available
  Open Graph titles Available Available
  Twitter/X cards Available Available
  Canonical URLs Omitted Generated
  Open Graph page URLs Omitted Generated
  Sitemap entries Empty Generated
  Sitemap reference in robots Omitted Generated
  Search indexing noindex, follow Enabled for public pages
  Important production decision: I added a noindex, follow safeguard when the production URL is missing. This reduces the chance of an unconfirmed preview being indexed.

Before launching publicly, configure SITE_URL and rebuild the application. Otherwise, search engines will continue receiving the noindex instruction.
4.4 Sitemap generation
New file: src/app/sitemap.ts

Route: /sitemap.xml

The sitemap automatically reads:

- Existing public navigation routes
- Existing validated project records
- Published blog posts
  It excludes:
- Draft articles
- Unpublished content
- Contact API endpoints
- Homepage anchor fragments
- Unknown slugs
- Error pages
  Current production-ready sitemap inventory
  Once a valid site URL is configured, the current content supports the following 12 URLs.
  Number Route
  1 /
  2 /about
  3 /skills
  4 /projects
  5 /experience
  6 /journey
  7 /blog
  8 /resume
  9 /projects/zap-shift
  10 /projects/eventhive
  11 /projects/coursenest
  12 /projects/backend-nestjs
  Future approved projects and published articles will be included automatically after rebuilding.

No artificial modification dates or publication dates have been added.
Sitemap testing
Two configurations were tested.
Configuration Result
Actual portfolio without a production domain ✅ Empty sitemap with no invented URLs
Isolated build with a reserved test origin ✅ Correct absolute URL generation
Published test article ✅ Included
Draft test article ✅ Excluded
Duplicate URLs ✅ None detected
API and anchor URLs ✅ Excluded
The reserved test origin existed only in the isolated testing environment.
4.5 Robots configuration
New file: src/app/robots.ts

Route: /robots.txt

The configuration:

- Allows crawling of normal public routes.
- Excludes /api/ from crawling.
- Includes the sitemap reference when SITE_URL is configured.
  The route was successfully generated and tested in both configuration scenarios.

Robots directives are crawling instructions. They do not provide authentication or protect private resources.
4.6 Dynamic article and project metadata
Project detail pages continue to use their verified project names and summaries.

Published article pages continue to use their own:

- Title
- Excerpt
- Author
- Publication date, when supplied
- Article-specific Open Graph metadata
  Draft articles remain unavailable through the public article lookup.

The actual blog.json remains empty.

No fabricated blog content has been included in the delivered portfolio.
4.7 Custom 404 handling
The existing custom 404 now has an explicit metadata title and indexing restrictions.

The following routes were tested.
URL HTTP response
/missing ✅ 404
/projects/unknown ✅ 404
/blog/unknown ✅ 404
/blog/draft ✅ 404
The browser checks also confirmed that the error pages did not receive canonical URLs. 5. Accessibility improvements
5.1 Keyboard navigation
The following interactions were exercised through Chromium browser automation.
Interaction Result
Tab navigation ✅ Passed
Skip-to-content link ✅ Passed
Focus on main content ✅ Passed
Mobile menu opening ✅ Passed
Escape-key dismissal ✅ Passed
Focus restored to the menu trigger ✅ Passed
Desktop navigation ✅ Passed
Mobile navigation ✅ Passed
Project category filtering ✅ Passed
Contact navigation ✅ Passed
First invalid contact field focus ✅ Passed
Keyboard form submission ✅ Passed
Visible form focus indicator ✅ Passed
All nine primary navigation destinations were exercised through keyboard controls during the final interaction tests.
5.2 Contact form accessibility
A genuine focus-management issue was identified during the Phase 11 browser testing.

After deferring the contact validation module, the initial implementation could attempt to focus an invalid field while the fieldset was still disabled.

The browser test detected this failure.

I corrected the behavior so that focus moves after React has committed the updated validation state and re-enabled the form.

The corrected implementation was rebuilt and tested again.

Additional improvements include:

- Accessible form name
- Existing visible field labels preserved
- Persistent live status region
- Existing required-field indicators preserved
- Existing field-specific error associations preserved
- Programmatic focus support on the contact section
- Better alignment of the social links within the contact panel
  Both mocked failure and success flows passed after the correction.
  5.3 Color contrast audit
  The existing semantic color tokens were evaluated mathematically across the main background, secondary background and card surfaces.
  Dark theme
  Text or control token Main background Card Secondary surface
  Primary text 17.74:1 15.77:1 16.81:1
  Secondary text 10.77:1 9.57:1 10.20:1
  Cyan accent 10.76:1 9.56:1 10.19:1
  Control border 5.09:1 4.53:1 4.83:1
  Light theme
  Text or control token Main background Card Secondary surface
  Primary text 17.06:1 17.85:1 15.99:1
  Secondary text 7.24:1 7.58:1 6.79:1
  Cyan accent 5.12:1 5.36:1 4.80:1
  Control border 3.83:1 4.01:1 3.59:1
  The existing palette provided sufficient contrast for the evaluated text combinations, so a color redesign was unnecessary.

The lowest calculated text-token contrast was:

- Dark theme — 9.56:1
- Light theme — 4.80:1
  These calculations cover the evaluated token combinations. They do not independently establish compliance for every possible rendered state.
  5.4 Automated accessibility testing
  I ran automated axe-core checks against all 12 public pages at 1440px in dark and light themes.

The selected rule groups covered WCAG 2.0 and 2.1 Level A and AA automated checks.
Measurement Result
Public pages scanned 12
Themes scanned 2
Total desktop scans 24
Reported violations in selected automated checks 0
The accessibility testing tools were installed in an isolated temporary directory. They were not added to the portfolio's application dependencies.

This is not a formal WCAG certification. Manual screen-reader testing and a comprehensive accessibility audit remain outstanding. 6. Performance improvements
6.1 Reduced initial JavaScript loading
The performance audit found that the homepage previously loaded the Zod validation library immediately because the contact form imported its schema during initial rendering.

Visitors who never interacted with the contact form were still loading that validation code.

The Phase 11 implementation now requests the browser-side validation module when a visitor first submits the form.

Server-side validation remains active for every contact request.
Actual build measurements
Measurement Phase 10 baseline Phase 11
Initial homepage JavaScript files 9 8
Referenced JavaScript file size 716,973 bytes 610,336 bytes
Zod validation chunk loaded initially Yes No
Measured reduction — 106,637 bytes, approximately 14.9%.

These measurements represent the uncompressed JavaScript files referenced by the generated homepage HTML.

They are not compressed network-transfer measurements, Lighthouse results or real-user performance scores.

The tradeoff is that the first contact submission now needs to load the validation module. The existing loading and error states handle that asynchronous operation.
6.2 Server and Client Components
The architecture continues to favor Server Components.

Client-side execution remains limited to functionality requiring actual browser interaction.
Component area Rendering approach
Main page content Server Components
Project content Server Components
Article content Server Components
Resume content Server Components
SEO generation Server-side
Sitemap and robots Static generation
Navigation interactions Client Component
Theme switching Client Component
Project filtering Client Component
Contact form interaction Client Component
Image error handling Client Component
No additional client-side state library was introduced.
6.3 Image optimization
Previously, several image components used a general-purpose size hint that could request unnecessarily large images once screenshots were supplied.

Responsive image size hints now reflect the actual layout of:

- Homepage project cards
- Projects listing cards
- Project detail images
- Article listing cards
- Individual article cover images
  The existing reserved aspect ratios remain in place to reduce layout movement when images are added.

Missing-image placeholder captions are treated as decorative where the adjacent heading already identifies the project or article.

Real screenshot loading performance remains untested because those assets have not yet been supplied.
6.4 Fonts and assets
The existing local variable fonts were preserved.
Font asset Approximate local file size
Space Grotesk 24 KiB
Inter 48 KiB
The project continues to use local font loading through Next.js.

The existing visual identity and heading hierarchy were retained.
6.5 Dependencies and animations
The package manifest and lockfile were inspected.

No new application dependencies were introduced, and the existing package configuration was preserved.

The implementation continues to use restrained CSS transitions and the existing reduced-motion behavior.

No additional animation library or performance framework was added. 7. Responsive design and visual consistency
7.1 Design changes
The established design system remains intact.
Design element Phase 11 result
Dark-first appearance ✅ Restored explicitly
Light theme ✅ Preserved
Cyan and blue accents ✅ Preserved
Space Grotesk headings ✅ Preserved
Inter body text ✅ Preserved
Existing container widths ✅ Preserved
Card appearance ✅ Preserved
Responsive image frames ✅ Improved
Filter selection indication ✅ Improved
Contact alignment ✅ Improved
Keyboard focus management ✅ Improved
Reduced-motion behavior ✅ Preserved
Theme behavior correction
The previous provider used the operating system preference as the default theme.

Your Phase 11 instructions explicitly request dark mode as the default.

The updated behavior is:
Scenario Result
First visit with a dark operating system Dark
First visit with a light operating system Dark
Visitor selects light mode Light
Visitor reloads after selecting light Light retained
Visitor switches back to dark Dark
Visitor revisits with a saved preference Saved preference retained
The first-visit dark behavior was tested using a simulated light operating system.
7.2 Responsive browser testing matrix
Actual Chromium production-browser testing was performed across the requested viewport widths.

Each cell represents testing in both dark and light themes.
Page 320px 375px 768px 1024px 1440px
Homepage ✅ ✅ ✅ ✅ ✅
About ✅ ✅ ✅ ✅ ✅
Skills ✅ ✅ ✅ ✅ ✅
Experience ✅ ✅ ✅ ✅ ✅
Journey ✅ ✅ ✅ ✅ ✅
Projects ✅ ✅ ✅ ✅ ✅
Zap Shift ✅ ✅ ✅ ✅ ✅
EventHive ✅ ✅ ✅ ✅ ✅
CourseNest ✅ ✅ ✅ ✅ ✅
Backend-NestJS ✅ ✅ ✅ ✅ ✅
Blog empty state ✅ ✅ ✅ ✅ ✅
Resume ✅ ✅ ✅ ✅ ✅
Total — 12 pages × 5 viewport widths × 2 themes = 120 successful combinations.

The automated checks covered:

- Horizontal document overflow
- Navigation visibility at responsive breakpoints
- Interactive control dimensions
- Heading and card boundaries
- Image loading where applicable
- Theme state
- Element sizing
- Reduced-motion behavior
  I also visually inspected representative screenshots of the 320px dark homepage and 1024px light Projects page.
  Isolated article testing
  Because the actual portfolio contains no published articles, an isolated test build used temporary records derived from existing approved About text.

The isolated Blog listing and article layout were tested across the same five widths and two themes.
Additional test Result
Populated blog listing ✅ Passed
Individual article layout ✅ Passed
Article metadata ✅ Passed
Draft exclusion ✅ Passed
Published article sitemap inclusion ✅ Passed
Draft article 404 ✅ Passed
Configured canonical URLs ✅ Passed
The temporary test records were excluded from the delivered source and patch. 8. Production-readiness audit
8.1 Environment variables
The final .env.example contains four environment variable names.
Variable Purpose Current status
RESEND_API_KEY Private email sending credential Requires configuration
CONTACT_FROM_EMAIL Verified sender address Requires configuration
CONTACT_TO_EMAIL Recipient mailbox Approved email prepared
SITE_URL Production SEO origin Requires confirmed domain
No private credentials have been included.
Safe local behavior
The portfolio can still be developed and browsed locally without real credentials.

When email configuration is missing:

- The contact endpoint returns HTTP 503.
- No actual provider request is made.
- The visitor receives configuration-unavailable feedback.
- Direct email remains available.
  When the production domain is missing:
- The website renders normally.
- Canonical URLs are omitted.
- The sitemap contains no invented links.
- Search indexing is intentionally restricted.
  8.2 Secret exposure verification
  The production build used a dummy credential marker exclusively for testing.

The generated client static assets were searched for:

- The dummy credential marker
- RESEND_API_KEY
- The Resend email endpoint
  Check Result
  Dummy private-key marker ✅ Absent
  Private environment variable name ✅ Absent
  Resend email endpoint ✅ Absent
  Browser bundle scan ✅ Passed
  No real API credential was used.
  8.3 Internal and external links
  The browser audit checked 136 distinct source-page and internal-destination combinations in the actual portfolio.

No broken internal route or anchor was identified in those checks.
External HTTP destinations
Destination HTTP result
GitHub profile ✅ 200
LinkedIn profile ✅ 200
Zap Shift repository ✅ 200
Zap Shift live demo ✅ 200
EventHive API repository ✅ 200
EventHive database repository ✅ 200
EventHive API endpoint ✅ 200
CourseNest client repository ✅ 200
CourseNest server repository ✅ 200
CourseNest live demo ✅ 200
Backend-NestJS repository ✅ 200
11 of 11 external HTTP destinations returned HTTP 200.

These checks confirm HTTP reachability at the time of testing. They do not verify every authentication flow, external application feature or repository permission.
8.4 Empty content and edge cases
Scenario Behavior
No published blog articles Honest empty state
Draft article requested directly HTTP 404
Unknown article HTTP 404
Unknown project HTTP 404
No approved resume PDF Download control hidden
Empty education records Education remains hidden
Missing project screenshots Existing placeholders
Missing article covers Existing placeholders
Missing About preview paragraph Approved introduction fallback
Empty experience collection Homepage experience preview omitted
Missing Resend configuration HTTP 503
Invalid site URL configuration Rejected
Missing site URL No fabricated canonical URL
Browser console results
No unexpected browser console errors or warnings were recorded during the public-page audit.

The final form interaction tests generated two expected HTTP 502 console entries because provider failures were deliberately simulated at mobile and desktop widths. 9. Actual automated testing results
All required commands were executed again after the final source-code corrections.
Command Actual result
npm run typecheck ✅ Passed
npm run lint ✅ Passed
npm run format:check ✅ Passed
npm run test:content ✅ Passed
npm run test:contact ✅ Passed
npm run build ✅ Passed
The formatting check was repeated once more after the README update.
9.1 Content tests
The content checks continued to confirm:

- Four approved projects
- Three featured projects
- Existing schema validation
- Existing slug lookup behavior
- Existing blog validation
- Existing optional-content handling
  Additional Phase 11 tests cover:
- Empty production URL configuration
- Valid HTTPS origin normalization
- Rejection of invalid origin formats
- Missing canonical behavior
- Configured canonical generation
- Sitemap URL uniqueness
- Project sitemap inclusion
- Published blog sitemap inclusion
- Anchor and API exclusion
  The content suite was run with both an unconfigured site URL and a reserved testing origin.

Both runs passed.
9.2 Contact automated tests
Test metric Actual result
Tests including subtests 11
Passed 11
Failed 0
Cancelled 0
Skipped 0
The existing automated contact tests continue to use mocked provider behavior.

No real email was sent.
9.3 Contact browser verification
Complete interaction flows were tested at 320px and 1024px.
Interaction 320px 1024px
Contact navigation ✅ ✅
Empty form validation ✅ ✅
Four invalid-field indicators ✅ ✅
Focus first invalid field ✅ ✅
Visible keyboard focus ✅ ✅
Mocked provider failure ✅ ✅
Message preserved after failure ✅ ✅
Mocked provider acceptance ✅ ✅
Confirmation feedback ✅ ✅
Form cleared after acceptance ✅ ✅
The actual production endpoint was separately exercised without credentials and returned HTTP 503 as expected.

Real Resend delivery remains untested.
9.4 Production build routes
The final production build successfully retained the existing routes and added the two SEO routes.
Route Build result
/ ✅ Static
/about ✅ Static
/skills ✅ Static
/experience ✅ Static
/journey ✅ Static
/projects ✅ Static
/projects/[slug] ✅ Four generated pages
/blog ✅ Static
/blog/[slug] ✅ Dynamic template retained
/resume ✅ Static
/api/contact ✅ Dynamic endpoint
/robots.txt ✅ Generated
/sitemap.xml ✅ Generated
/\_not-found ✅ Static 10. Files created and modified
10.1 Newly created files
File Purpose
src/lib/seo.ts Shared metadata generation and production origin validation
src/app/robots.ts Robots configuration
src/app/sitemap.ts Automatic sitemap generation
10.2 Modified application files
File Changes
src/app/layout.tsx Root metadata, indexing configuration and skip-link styling
src/app/page.tsx Homepage metadata
src/app/about/page.tsx About metadata
src/app/skills/page.tsx Skills metadata
src/app/experience/page.tsx Experience metadata
src/app/journey/page.tsx Metadata and direct project links
src/app/projects/page.tsx Shared SEO integration
src/app/projects/[slug]/page.tsx Dynamic project metadata
src/app/blog/page.tsx Blog metadata
src/app/blog/[slug]/page.tsx Dynamic article metadata and image sizing
src/app/resume/page.tsx Resume-specific metadata
src/app/not-found.tsx Explicit 404 metadata
10.3 Modified component files
File Changes
src/components/blog/articles.tsx Responsive article image sizing
src/components/home/contact-form.tsx Deferred validation, error focus and status accessibility
src/components/home/previews.tsx Empty content safeguards and Contact alignment
src/components/projects/project-card.tsx Layout-specific image size hints
src/components/projects/project-grid.tsx Non-color filter selection indication
src/components/providers/theme-provider.tsx Explicit dark-first preference
src/components/shared/image-placeholder.tsx Responsive sizing and decorative fallback accessibility
10.4 Modified configuration, data and test files
File Changes
.env.example Added SITE_URL
src/data/contact.json Centralized contact field limits
src/data/pages.json Added SEO description content
src/lib/validations/contact.ts Reused centralized contact limits
tests/content.ts Added SEO configuration and sitemap tests
README.md Updated overview, instructions, audit and roadmap
Final file summary
Metric Count
Created 3
Modified 25
Total 28
The original professional profile, project descriptions, work experience, learning milestones, blog records and education records were preserved. 11. Incremental Git patch verification
The Phase 11 incremental patch was generated against the independently verified Phase 10 source tree.
Verification process
Verification step Result
Captured Phase 10 baseline ✅ Passed
Reversed saved Phase 10 patch on separate copy ✅ Passed
Matched prior Phase 9 source tree ✅ Passed
Reapplied Phase 10 patch ✅ Passed
Confirmed cumulative Phase 10 source ✅ Exact match
Generated Phase 11 incremental diff ✅ Passed
Included all 28 changed files ✅ Passed
Git whitespace check ✅ Passed
Reconstructed clean Phase 10 workspace ✅ Passed
Executed git apply --check ✅ Passed
Applied Phase 11 patch ✅ Passed
Compared resulting Git file tree ✅ Exact match
Verified source tree identifiers
Source state Git tree hash
Phase 10 baseline 349053e99f0c3e9999d6922b8a84cf7ff3a88265
Phase 11 completed a34fea88356561e073b4a44d53266a781f0d9dca
These are verified Git tree identifiers from the isolated source snapshots.
Patch exclusions
The patch excludes:

- node_modules
- .next
- Generated build output
- Private environment files
- Real credentials
- Temporary browser tooling
- Temporary article test records
- Temporary test origins
- Final ZIP files
  Download
  The patch is verified against the exact cumulative Phase 10 workspace. Compatibility with a separately maintained GitHub checkout depends on whether its source files and documentation match that baseline.

12. Windows 10 and VS Code instructions
    You may apply Phase 11 locally now if you want to review the changes before Phase 12.

If you prefer to wait for the final complete ZIP, you do not need to manually assemble individual phase files.
Step 1 — Download the patch
Save portfolio-phase11.patch in your Windows Downloads folder.
Step 2 — Open the existing project

1. Open VS Code.
2. Select File → Open Folder.
3. Open your existing cumulative Phase 10 portfolio directory.
4. Select Terminal → New Terminal.
5. Choose Command Prompt (CMD).
   Make sure the current directory contains package.json.
   Step 3 — Check your current Git state
   git status
   git ls-files | findstr /I "README"
   dir /b README\*

The supplied patch uses README.md.

Your GitHub repository currently uses README.MD. If your local project also contains that differently documented file, preserve your existing work and run the compatibility check before applying anything.
Step 4 — Check patch compatibility
git apply --check "%USERPROFILE%\Downloads\portfolio-phase11.patch"

If the command finishes without reporting an error, the patch is compatible with your current working files.

If it reports a conflict, stop before applying it. Avoid forcing the patch over existing changes.
Step 5 — Apply Phase 11
git apply "%USERPROFILE%\Downloads\portfolio-phase11.patch"
git status

Step 6 — Install dependencies
Use Node.js 24 or newer.
node -v
npm -v
npm ci

Step 7 — Prepare environment variables
if not exist .env.local copy .env.example .env.local
code .env.local

If you already have an .env.local file, retain its existing values and add SITE_URL when your production domain is confirmed.

For local testing, you may leave the private credentials and production site URL empty.
Step 8 — Run all verification commands
npm run typecheck
npm run lint
npm run format:check
npm run test:content
npm run test:contact
npm run build

Step 9 — Start development mode
npm run dev

Alternatively, after a successful production build:
npm start

Local review URLs
Page Local URL
Homepage http://localhost:3000
About http://localhost:3000/about
Skills http://localhost:3000/skills
Experience http://localhost:3000/experience
Journey http://localhost:3000/journey
Projects http://localhost:3000/projects
Blog http://localhost:3000/blog
Resume http://localhost:3000/resume
Contact http://localhost:3000/#connect
Robots http://localhost:3000/robots.txt
Sitemap http://localhost:3000/sitemap.xml
Custom 404 http://localhost:3000/missing
Press Ctrl+C to stop the development server. 13. Remaining limitations and production requirements
13.1 Required before public launch
Requirement Current status
Confirm production portfolio domain Pending
Configure SITE_URL Pending
Configure private Resend API key Pending
Verify Resend sender domain Pending
Configure CONTACT_FROM_EMAIL Pending
Confirm actual email delivery Pending
Configure production rate limiting Recommended before launch
Apply production environment variables Pending
Perform live deployment verification Pending
The contact recipient remains configured in the environment template as mirazul.dev@gmail.com.
13.2 Content still awaiting approved information
Content Current handling
Personal profile photograph No fabricated photograph
Project screenshots Existing image placeholders
Approved resume PDF Download hidden
Blog articles Honest empty state
Academic qualifications Hidden until supplied
Programming Hero progress Unconfirmed details omitted
Detailed personal project contributions Hidden where unavailable
Production social sharing images Deferred
These content limitations do not prevent the portfolio from running locally.
13.3 Testing limitations
The following have not been independently verified:

- Actual Windows 10 execution
- Physical Android and iOS devices
- Safari and Firefox
- Manual screen-reader workflows
- Formal WCAG compliance
- Lighthouse performance scores
- Real-world Core Web Vitals
- Actual resume PDF downloads
- Real project screenshot optimization
- Live Resend email delivery
- Production DNS and hosting behavior
- Distributed rate-limiting behavior
  The production build and Chromium tests establish a strong technical baseline for final verification. They do not establish every live production condition.

14. Updated README
    The existing canonical workspace README has been updated in place.

The documentation now includes:

- Accurate project overview
- Current technology stack
- Updated folder structure
- Windows installation instructions
- Local development instructions
- Production build commands
- Existing contact configuration
- SEO metadata architecture
- Production site URL requirements
- Sitemap behavior
- Robots behavior
- Accessibility improvements
- Performance measurements
- Automated test results
- Browser verification
- Production limitations
- Patch instructions
- Updated development roadmap
  All previous useful phase documentation has been preserved.
  Documentation links
  View the existing GitHub README

The downloadable README contains the new Phase 11 report. The GitHub version remains unchanged. 15. Suggested Git commit
After applying and reviewing the patch locally, you can create the following commit.
git add .env.example README.md src/app src/components src/data/contact.json src/data/pages.json src/lib/seo.ts src/lib/validations/contact.ts tests/content.ts

git diff --cached --stat

git commit -m "feat: polish portfolio for production readiness"

Review the staged file list before committing, particularly if your local project contains unrelated changes.
Recommended commit message
feat: polish portfolio for production readiness

No GitHub push was performed. 16. Updated 12-phase development roadmap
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
10 Contact Form & Backend ✅ Completed
11 Final Polish, SEO, Accessibility & Performance Audit ✅ Completed
12 Final Verification & Complete Runnable ZIP ⏳ Awaiting approval
Overall development progress — 11 of 12 phases completed (91.7%).

Only the final verification and delivery phase remains.
Phase 11 final status
Deliverable Status
Existing cumulative project inspection ✅ Completed
Phase 10 baseline verification ✅ Exact match
Final UI polish ✅ Completed
Explicit dark-first theme ✅ Completed
Centralized metadata ✅ Completed
Open Graph metadata ✅ Completed
Twitter/X metadata ✅ Completed
Configurable canonical URLs ✅ Completed
Automatic sitemap ✅ Completed
Robots configuration ✅ Completed
Accessibility improvements ✅ Completed
Automated desktop accessibility scans ✅ Completed
Initial JavaScript reduction ✅ Measured at 14.9%
Responsive browser testing ✅ 120/120 passed
External HTTP link checks ✅ 11/11 returned 200
Required project commands ✅ 6/6 passed
Contact automated tests ✅ 11/11 passed
Contact success and error browser flows ✅ Mocked tests passed
Client secret exposure scan ✅ Passed
Updated README ✅ Completed
Incremental patch ✅ Generated and verified
Production domain configuration ⏳ Requires confirmed domain
Real email delivery ⏳ Requires credentials and testing
GitHub push Not performed
Deployment Not performed
Final complete ZIP Reserved for Phase 12
Your Phase 11 deliverables
The cumulative portfolio workspace has been preserved for the final delivery phase.

Your original objective remains unchanged. Phase 12 will deliver one complete runnable portfolio ZIP containing the cumulative source code, JSON data, configuration, package lockfile, environment template, tests, documentation and local setup instructions.

You will not need to manually assemble the previous phase implementations.

Phase 11 is complete. I have stopped here and am waiting for your approval before beginning Phase 12 — Final Verification and Complete Runnable ZIP.
