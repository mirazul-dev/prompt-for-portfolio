Phase 5 — Global Layout & Navigation
Status: ✅ Successfully completed
Project: Mirazul Islam — Personal Portfolio
Current phase: Phase 5 of 12
Next phase: Awaiting your approval

The portfolio now has a shared header, responsive navigation, accessible mobile menu, global theme control, semantic main content area and reusable footer.

All five required project checks passed. Browser testing also passed at all five requested viewport widths in both dark and light themes.

The homepage remains a minimal placeholder. Phase 6 has not been started.

1. Download Phase 5 Project Update
   This incremental Git patch upgrades the existing Phase 4 project to Phase 5.
   Property Details
   Files created or modified 9
   New React components 3
   New JSON configuration files 1
   New application dependencies 0
   Existing portfolio content files modified 0
   Package lockfile modified No
   Responsive widths tested 5
   Theme and viewport combinations tested 10
   Patch verification ✅ Passed
   Final ZIP Deferred to Phase 12
   I applied the patch to a clean copy of the Phase 4 baseline and verified that the resulting Git file tree matched the completed Phase 5 implementation exactly.

Repository access limitation: The previous temporary workspace had been cleared by automated maintenance. I successfully recovered the saved Phase 2, Phase 3 and Phase 4 patches and reconstructed the project. GitHub certificate verification failed when accessing your remote repository, so I could not compare against any additional changes you may have made there.

No GitHub push or deployment has been performed.

Windows installation instructions are provided in Section 11. 2. Initial Project Inspection
Before writing the implementation, I restored and inspected the previous project files.
File or directory Inspection result
README.md Phase 2–4 documentation and roadmap reviewed
AGENTS.md Existing framework instructions reviewed
package.json Dependencies and scripts verified
src/app/layout.tsx Local fonts and ThemeProvider confirmed
src/app/page.tsx Existing minimal homepage confirmed
src/app/globals.css Semantic tokens and responsive utilities reviewed
src/app/not-found.tsx Existing custom 404 confirmed
theme-provider.tsx Existing next-themes configuration confirmed
theme-toggle.tsx Existing functional theme control reviewed
container.tsx Responsive container configuration confirmed
button.tsx Existing button variants and focus behavior reviewed
profile.json Authoritative professional details confirmed
social-links.json GitHub, LinkedIn and Upwork URLs confirmed
src/types/index.ts Existing inferred TypeScript types confirmed
src/lib/data/index.ts Existing validated content helpers confirmed
2.1 Verified technology versions
The original lockfile was used to restore dependencies.
Technology Installed version
Next.js 16.5.3
React 19.3.1
TypeScript 6.0.3
Tailwind CSS 4.3.5
next-themes 0.4.6
Lucide React 1.95.0
Motion 15.0.3
Zod 4.6.7
ESLint 10.17.0
Prettier 3.10.3
No application dependency versions were changed. 3. Summary of Completed Work
Task Status
Recover and verify Phase 4 baseline ✅ Completed
Inspect existing files and dependencies ✅ Completed
Preserve existing architecture ✅ Completed
Implement shared global layout ✅ Completed
Implement reusable header ✅ Completed
Implement desktop navigation ✅ Completed
Implement mobile navigation ✅ Completed
Centralize navigation configuration ✅ Completed
Implement current-page indication ✅ Completed
Integrate theme toggle into header ✅ Completed
Implement reusable footer ✅ Completed
Connect footer to JSON data helpers ✅ Completed
Add skip-to-content link ✅ Completed
Implement keyboard menu controls ✅ Completed
Preserve existing homepage content ✅ Completed
Preserve custom 404 functionality ✅ Completed
Verify dark and light themes ✅ Passed
Verify responsive behavior ✅ Passed
Verify JSON content architecture ✅ Passed
Update README ✅ Completed
Update development roadmap ✅ Completed
Verify production build ✅ Passed
Verify incremental patch ✅ Passed 4. Global Layout Architecture
The global layout now lives in the existing Next.js root layout.
#chatgpt-mermaid-_r_299_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_299_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_299_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_299_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_299_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_299_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_299_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_299_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_299_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_299_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_299_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_299_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_299_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_299_ p{margin:0;}#chatgpt-mermaid-_r_299_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_299_ .label text,#chatgpt-mermaid-_r_299_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .node rect,#chatgpt-mermaid-_r_299_ .node circle,#chatgpt-mermaid-_r_299_ .node ellipse,#chatgpt-mermaid-_r_299_ .node polygon,#chatgpt-mermaid-_r_299_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_299_ .rough-node .label text,#chatgpt-mermaid-_r_299_ .node .label text,#chatgpt-mermaid-_r_299_ .image-shape .label,#chatgpt-mermaid-_r_299_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_299_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_299_ .rough-node .label,#chatgpt-mermaid-_r_299_ .node .label,#chatgpt-mermaid-_r_299_ .image-shape .label,#chatgpt-mermaid-_r_299_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_299_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_299_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_299_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_299_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_299_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_299_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_299_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_299_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_299_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_299_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_299_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_299_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_299_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_299_ .icon-shape,#chatgpt-mermaid-_r_299_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_299_ .icon-shape p,#chatgpt-mermaid-_r_299_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_299_ .icon-shape .label rect,#chatgpt-mermaid-_r_299_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_299_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_299_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_299_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_299_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_299_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_299_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_299_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_299_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_299_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_299_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_299_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_299_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_299_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_299_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_299_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_299_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_299_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_299_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_299_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_299_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_299_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_299_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_299_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_299_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_299_ .node rect,#chatgpt-mermaid-_r_299_ .node circle,#chatgpt-mermaid-_r_299_ .node ellipse,#chatgpt-mermaid-_r_299_ .node polygon,#chatgpt-mermaid-_r_299_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_299_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_299_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_299_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_299_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_299_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Root LayoutLocal FontsThemeProviderSkip to ContentHeaderMain ContentFooterBrandResponsive NavigationTheme ToggleContainerCurrent PageProfile and Social Links

4.1 Shared layout responsibilities
Element Responsibility
Root layout Website-wide structure
ThemeProvider Existing theme management
Header Professional branding and navigation
Main Current page content
Container Consistent responsive width
Footer Professional identity and contact links
This architecture means future pages automatically receive the header, navigation, theme control and footer.

For example, when we eventually implement the Projects page, it will only need to provide its own page content.
4.2 Semantic HTML
Each page is now contained within a consistent semantic structure.
<ThemeProvider>
<a href="#main">Skip to content</a>

  <Header />

  <main id="main" tabIndex={-1}>
    <Container>{children}</Container>
  </main>

  <Footer />
</ThemeProvider>

This is a simplified representation of the implemented layout.

The root layout contains the shared <main> element. The homepage and 404 page have been adjusted to avoid nested or duplicate main landmarks.
4.3 Footer positioning
The layout uses a vertical flex structure with a minimum dynamic viewport height.

This allows:

- The footer to remain near the bottom on short pages.
- Longer future pages to grow naturally.
- Content to determine the document height.
- Mobile browser viewport changes to be accommodated.
  The footer does not cover page content.

5. Final Folder Structure
   The following is the resulting Phase 5 structure. Generated files and empty-directory markers are omitted.
   portfolio/
   │
   ├── public/
   │ ├── images/
   │ ├── icons/
   │ └── files/
   │
   ├── src/
   │ ├── app/
   │ │ ├── fonts/
   │ │ │ ├── inter.woff2
   │ │ │ ├── inter-LICENSE.txt
   │ │ │ ├── space-grotesk.woff2
   │ │ │ └── space-grotesk-LICENSE.txt
   │ │ ├── layout.tsx
   │ │ ├── page.tsx
   │ │ ├── globals.css
   │ │ └── not-found.tsx
   │ │
   │ ├── components/
   │ │ ├── layout/
   │ │ │ ├── header.tsx
   │ │ │ ├── navigation.tsx
   │ │ │ └── footer.tsx
   │ │ │
   │ │ ├── providers/
   │ │ │ └── theme-provider.tsx
   │ │ │
   │ │ ├── shared/
   │ │ │ ├── container.tsx
   │ │ │ ├── section-heading.tsx
   │ │ │ └── image-placeholder.tsx
   │ │ │
   │ │ └── ui/
   │ │ ├── button.tsx
   │ │ └── theme-toggle.tsx
   │ │
   │ ├── data/
   │ │ ├── profile.json
   │ │ ├── about.json
   │ │ ├── skills.json
   │ │ ├── experience.json
   │ │ ├── education.json
   │ │ ├── projects.json
   │ │ ├── journey.json
   │ │ ├── social-links.json
   │ │ └── navigation.json
   │ │
   │ ├── lib/
   │ │ ├── data/
   │ │ │ └── index.ts
   │ │ └── validations/
   │ │ └── index.ts
   │ │
   │ ├── types/
   │ │ └── index.ts
   │ │
   │ └── config/
   │
   ├── tests/
   │ ├── content.ts
   │ └── tsconfig.json
   │
   ├── .gitattributes
   ├── .gitignore
   ├── .prettierignore
   ├── .prettierrc
   ├── AGENTS.md
   ├── eslint.config.mjs
   ├── next.config.ts
   ├── package.json
   ├── package-lock.json
   ├── postcss.config.mjs
   ├── tsconfig.json
   └── README.md

5.1 New files
File Responsibility
src/components/layout/header.tsx Shared branding and header structure
src/components/layout/navigation.tsx Desktop and mobile navigation behavior
src/components/layout/footer.tsx Shared profile, contact and social information
src/data/navigation.json Centralized available navigation destinations
5.2 Modified files
File Changes
src/app/layout.tsx Shared header, main, footer and skip link
src/app/page.tsx Removed duplicate theme control and page-level main
src/app/not-found.tsx Integrated existing 404 into the global layout
src/components/ui/theme-toggle.tsx Compact icon-based theme control
README.md Phase 5 documentation, instructions and roadmap
5.3 Architecture decision
I used one responsive navigation.tsx component for desktop and mobile.

Both layouts currently share the same navigation destinations. A single implementation avoids duplicated links and active-page logic.

I also retained src/app/layout.tsx as the global layout instead of creating an additional site-layout.tsx wrapper.

These decisions keep the project easier to understand and maintain. 6. Header and Navigation Implementation
6.1 Header design
The header contains:

- A minimal Lucide code icon.
- Mirazul Islam branding.
- An accessible homepage link.
- Compact theme control.
- Responsive navigation.
- Subtle theme-aware bottom border.
  The header uses the existing Space Grotesk typography, Container component and semantic CSS tokens.

There are no unnecessary gradients, decorative backgrounds, shadows or complex animations.
6.2 Current desktop navigation
Element Behavior
Brand Opens the homepage
Theme toggle Switches between dark and light
Home Opens /
Contact Moves to the footer contact information
The desktop navigation becomes visible from the Tailwind md breakpoint, which is 768px under the current configuration.
6.3 Current-page indication
The navigation uses Next.js usePathname() to determine the current route.

An active page receives:

- Accent text color.
- An underline.
- aria-current="page".
  This provides both visual and assistive-technology feedback.

The underline also helps ensure that the current-page indication does not depend exclusively on color.

The Home link correctly loses its active-page indication on the custom 404 route.
6.4 Centralized navigation configuration
A new file has been added:

src/data/navigation.json

Its current content is:
[
{
"label": "Home",
"href": "/"
},
{
"label": "Contact",
"href": "#contact"
}
]

Both desktop and mobile navigation read this configuration.

The navigation file is a small static configuration imported directly by the navigation component. It is separate from the eight existing Zod-validated portfolio content documents.

The existing content validation architecture has not been rewritten.
6.5 Handling future navigation routes
Your approved portfolio roadmap contains nine primary destinations. Only the homepage currently exists as a portfolio page.

I have intentionally kept unavailable destinations hidden.
Navigation item Current behavior Future implementation
Home ✅ / Phase 6 homepage
About Hidden Phase 7
Skills Hidden Phase 7
Projects Hidden Phase 8
Experience Hidden Phase 7
Journey Hidden Phase 7
Blog Hidden Phase 9
Resume Hidden Phase 9
Contact ✅ #contact Dedicated page in Phase 10
Why Contact is available now
The existing professional email and social profiles already provide useful ways to contact you.

The Contact navigation item takes visitors directly to the footer containing those details.

When the dedicated Contact page exists, its configuration can be updated to:
{
"label": "Contact",
"href": "/contact"
}

No temporary portfolio pages, unavailable buttons or broken internal routes have been introduced. 7. Mobile Navigation
7.1 Mobile header
Below 768px, the header displays:

- Compact professional branding.
- Theme toggle.
- Hamburger menu button.
  The navigation links remain collapsed until the menu is opened.
  7.2 Menu behavior
  #chatgpt-mermaid-_r_28f_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_28f_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_28f_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_28f_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_28f_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_28f_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_28f_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_28f_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_28f_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_28f_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_28f_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_28f_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_28f_ p{margin:0;}#chatgpt-mermaid-_r_28f_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_28f_ .label text,#chatgpt-mermaid-_r_28f_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .node rect,#chatgpt-mermaid-_r_28f_ .node circle,#chatgpt-mermaid-_r_28f_ .node ellipse,#chatgpt-mermaid-_r_28f_ .node polygon,#chatgpt-mermaid-_r_28f_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .rough-node .label text,#chatgpt-mermaid-_r_28f_ .node .label text,#chatgpt-mermaid-_r_28f_ .image-shape .label,#chatgpt-mermaid-_r_28f_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_28f_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .rough-node .label,#chatgpt-mermaid-_r_28f_ .node .label,#chatgpt-mermaid-_r_28f_ .image-shape .label,#chatgpt-mermaid-_r_28f_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_28f_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_28f_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_28f_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_28f_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_28f_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_28f_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_28f_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_28f_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_28f_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_28f_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_28f_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_28f_ .icon-shape,#chatgpt-mermaid-_r_28f_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_28f_ .icon-shape p,#chatgpt-mermaid-_r_28f_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_28f_ .icon-shape .label rect,#chatgpt-mermaid-_r_28f_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_28f_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_28f_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_28f_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_28f_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_28f_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_28f_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_28f_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_28f_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_28f_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_28f_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_28f_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_28f_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_28f_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_28f_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_28f_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_28f_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_28f_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_28f_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_28f_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .node rect,#chatgpt-mermaid-_r_28f_ .node circle,#chatgpt-mermaid-_r_28f_ .node ellipse,#chatgpt-mermaid-_r_28f_ .node polygon,#chatgpt-mermaid-_r_28f_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_28f_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_28f_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_28f_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_28f_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_28f_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Closed MenuNavigation VisibleOpen HomepageMove to FooterRestore Button FocusOpen buttonSelect HomeSelect ContactEscapeOutside InteractionDesktop Breakpoint

The implementation supports the following interactions.
Interaction Implemented behavior
Select hamburger button Open menu
Select close button Close menu
Select navigation link Close menu and navigate
Press Escape Close menu and restore button focus
Move focus outside navigation Close menu
Select outside navigation Close menu
Cross desktop breakpoint Reset mobile menu
Press Enter Activate focused control
Press Space Activate focused button
7.3 Accessibility attributes
The menu button uses a native HTML button with:
aria-expanded={open}
aria-controls="primary"
aria-label={open ? "Close menu" : "Open menu"}

This allows assistive technology to determine:

- What the button does.
- Whether navigation is expanded.
- Which navigation element the button controls.
  The menu uses a standard disclosure pattern, keeping normal keyboard navigation available.

8. Footer Implementation
   The reusable footer uses the existing validated portfolio data.
   8.1 Footer content
   Mirazul Islam
   Building modern web applications and growing as a software engineer.

Email: mirazul.dev@gmail.com

Professional profiles

- GitHub
- LinkedIn
- Upwork
  © 2026 Mirazul Islam
  8.2 Content sources
  Footer content Source
  Professional name profile.json
  Professional description profile.json
  Email profile.json
  GitHub social-links.json
  LinkedIn social-links.json
  Upwork social-links.json
  Copyright year JavaScript date
  The footer retrieves information through the existing Phase 3 helpers.
  import {
  getProfile,
  getSocialLinks,
  } from "@/lib/data";

const { name, tagline, email } = getProfile();

The social links are generated dynamically.
getSocialLinks().map(({ url, label }) => (
// Render the corresponding link
));

This means adding or updating a professional profile in the existing JSON file automatically updates the footer.
8.3 Copyright behavior
The copyright year uses:
new Date().getFullYear()

Because the current application generates static pages, the displayed year reflects the production build date.

A new production build after the year changes will refresh that value.
8.4 Responsive footer behavior
Device Layout
Small mobile Stacked content
Standard mobile Stacked content with wrapping social links
Tablet Two-column layout
Laptop Two-column layout
Desktop Two-column layout within the shared container
The footer uses the secondary background token, muted body text, primary text, accent email link and subtle border.

All social and email links retain visible keyboard focus indicators. 9. Theme Integration and Accessibility
9.1 Phase 4 theme architecture preserved
The existing theme system remains in place.
Feature Status
Existing ThemeProvider Preserved
Existing next-themes dependency Preserved
Existing theme storage key Preserved
Dark theme palette Preserved
Light theme palette Preserved
Saved preference behavior Preserved
System preference fallback Preserved
Reduced-motion behavior Preserved
Space Grotesk Preserved
Inter Preserved
The theme toggle was moved from the placeholder homepage into the shared header.

There is now one global theme control available throughout the application.
9.2 Compact theme toggle
The Phase 4 visible text button was adapted into a compact icon-based control.
Active theme Visible icon Accessible name
Dark Sun Switch to light mode
Light Moon Switch to dark mode
The descriptive labels remain available to screen readers.

The implementation continues to use the existing reusable Button component.

No duplicate theme state was introduced.
9.3 Accessibility improvements
Requirement Implementation
Semantic header <header>
Semantic navigation <nav>
Semantic main landmark <main>
Semantic footer <footer>
Skip navigation Keyboard-accessible skip link
Current-page indication "aria-current=""page"""
Menu state aria-expanded
Menu association aria-controls
Keyboard interaction Native buttons and links
Visible focus Existing 3px focus outline
Focus restoration Escape returns focus to the menu button
Touch targets Minimum 44px control height
Reduced motion Existing Phase 4 CSS behavior
Decorative icons Hidden from assistive technology
Skip-to-content functionality
Keyboard users can press Tab at the beginning of the document to access:

Skip to content

Activating the link moves focus directly to the shared main content area.

This behavior was verified in browser testing.
9.4 Server and Client Component separation
Component Rendering approach
Root layout Server Component
Header Server Component
Navigation Client Component
Footer Server Component
ThemeProvider Existing Client Component
ThemeToggle Existing Client Component
Container Server-compatible
Homepage Server Component
Custom 404 Server Component
Only navigation interactions and existing theme functionality require client-side state. 10. Actual Testing and Validation Results
10.1 Required project checks
All requested checks were executed.
Command Actual result Status
npm run typecheck Strict TypeScript and route type generation completed ✅ Passed
npm run lint No reported lint errors ✅ Passed
npm run format:check All matched files correctly formatted ✅ Passed
npm run test:content Four projects and three featured records verified ✅ Passed
npm run build Production build and static route generation completed ✅ Passed
Content test output
Content checks passed 4 projects, 3 featured

Formatting output
Checking formatting...
All matched files use Prettier code style!

Production route output
Generating static pages using 4 workers (3/3)

Route (app)
┌ ○ /
└ ○ /\_not-found

○ (Static) prerendered as static content

The production build confirms that no additional portfolio pages were created in this phase.
10.2 Responsive browser testing
I used headless Chromium and Playwright against the production application.

All five required viewport widths were tested in both themes.
Viewport Navigation mode Dark theme Light theme Horizontal overflow
320px Mobile ✅ Passed ✅ Passed None detected
375px Mobile ✅ Passed ✅ Passed None detected
768px Desktop ✅ Passed ✅ Passed None detected
1024px Desktop ✅ Passed ✅ Passed None detected
1440px Desktop ✅ Passed ✅ Passed None detected
Responsive test result
10 out of 10 viewport and theme combinations passed.

The automated checks verified that:

- The header rendered.
- The footer rendered.
- The correct navigation mode was available.
- Visible header and footer controls remained within viewport boundaries.
- Visible links and buttons maintained a minimum height of 44px.
- The document did not develop horizontal overflow.
  10.3 Navigation testing
  Browser test Result
  Homepage returns HTTP 200 ✅ Passed
  Professional name renders ✅ Passed
  Shared header renders ✅ Passed
  Shared footer renders ✅ Passed
  Exactly one main landmark exists ✅ Passed
  Desktop Home link works ✅ Passed
  Desktop Contact link reaches footer ✅ Passed
  Mobile menu initially collapsed ✅ Passed
  Mobile menu opens using Enter ✅ Passed
  Mobile menu opens using activation ✅ Passed
  Mobile menu closes using Escape ✅ Passed
  Mobile menu closes after link selection ✅ Passed
  Contact destination updates to #contact ✅ Passed
  Home returns to / ✅ Passed
  Active Home link is identified ✅ Passed
  Custom 404 returns HTTP 404 ✅ Passed
  Home link is not active on the 404 route ✅ Passed
  Header Home link returns from 404 ✅ Passed
  Outside-click dismissal, focus-leave dismissal and breakpoint reset are implemented in the component. Those three individual branches were not separately exercised by the final automated browser script.
  10.4 Accessibility testing
  Test Result
  Skip link moves focus to main ✅ Passed
  Mobile menu keyboard activation ✅ Passed
  Tab moves focus to navigation links ✅ Passed
  Visible 3px focus outline ✅ Passed
  Escape closes the menu ✅ Passed
  Escape restores trigger focus ✅ Passed
  Accessible theme button names ✅ Passed
  Space activates the theme toggle ✅ Passed
  Minimum control height ✅ Passed
  Reduced-motion transition duration ✅ Passed
  Uncaught browser page errors None detected
  10.5 Theme testing
  Test Result
  Dark theme renders ✅ Passed
  Light theme renders ✅ Passed
  Dark-to-light switching ✅ Passed
  Light-to-dark switching ✅ Passed
  Saved light preference survives reload ✅ Passed
  Saved dark preference survives reload ✅ Passed
  Header follows active theme ✅ Passed
  Footer follows active theme ✅ Passed
  Navigation works in both themes ✅ Passed
  Reduced-motion preference respected ✅ Passed
  Measured color contrast
  I measured the configured foreground, muted and accent text colors against the background, secondary and card surfaces in Chromium.
  Measurement Dark theme Light theme
  Minimum tested text contrast 9.56:1 4.80:1
  Required normal-text target 4.5:1 4.5:1
  Result ✅ Passed ✅ Passed
  These results cover the tested token combinations. They do not constitute a complete accessibility certification.
  10.6 Footer content verification
  The browser test compared the rendered social destinations directly against social-links.json.
  Data check Result
  GitHub destination matches JSON ✅ Passed
  LinkedIn destination matches JSON ✅ Passed
  Upwork destination matches JSON ✅ Passed
  Footer email matches profile JSON ✅ Passed
  Email uses mailto: ✅ Passed
  Existing validated content helpers ✅ Passed
  External profile availability was not independently tested in this phase.
  10.7 Patch verification
  The following verification process was completed:

1. Restored the original Phase 4 project from the saved patches.
2. Recorded the Phase 4 baseline.
3. Implemented Phase 5.
4. Generated the incremental Git patch.
5. Created a separate clean copy of Phase 4.
6. Ran git apply --check.
7. Applied the Phase 5 patch.
8. Compared the reconstructed Git file tree against the completed project.
   Verification Result
   Phase 4 baseline recovered ✅ Passed
   Patch compatibility check ✅ Passed
   Patch application ✅ Passed
   Final file-tree comparison ✅ Exact match
9. How to Apply Phase 5 on Windows and VS Code
   Step 1 — Download the update
   Download the file linked at the beginning of this report.

Save it in your Windows Downloads directory.
Step 2 — Open the existing Phase 4 project
Open your portfolio project in VS Code.

Use Ctrl + ` to open the integrated terminal.

Select Command Prompt as the terminal profile.
Step 3 — Inspect your current Git status
git status

Review and preserve any additional local modifications before applying the update.
Step 4 — Check patch compatibility
git apply --check "%USERPROFILE%\Downloads\portfolio-phase5.patch"

If the command finishes without displaying an error, Git has found no patch application conflicts.

If your repository contains changes beyond the original Phase 4 baseline, this check will help identify differences before modifying your files.
Step 5 — Apply Phase 5
git apply "%USERPROFILE%\Downloads\portfolio-phase5.patch"

Step 6 — Verify the changed files
git status

You should see the new layout components, navigation JSON and modified application files.
Step 7 — Install dependencies only if necessary
Phase 5 has no additional application dependencies.

If your existing Phase 4 dependencies are already installed, skip this step.

Otherwise, run:
npm ci

Step 8 — Run the validation commands
Execute these commands individually.
npm run typecheck

npm run lint

npm run format:check

npm run test:content

npm run build

Step 9 — Start the local development server
npm run dev

Open:

http://localhost:3000

You should now see:

- A shared header with Mirazul Islam branding.
- Home and Contact navigation.
- A functional theme toggle.
- Your existing minimal homepage content.
- A shared footer with your professional description, email and social links.
  Step 10 — Test the custom 404 page
  Open:

http://localhost:3000/missing

Confirm that:

- The custom 404 message appears.
- The global header remains available.
- The shared footer remains available.
- Clicking Home returns to the homepage.
  Step 11 — Test mobile navigation
  In Chrome:

1. Press F12.
2. Press Ctrl + Shift + M.
3. Select a mobile viewport.
4. Set the width to 320px or 375px.
5. Open the hamburger menu.
6. Select Contact.
7. Confirm that the menu closes.
8. Reopen the menu.
9. Press Escape.
10. Switch themes and reload.
    This will allow you to inspect the same functionality locally.
11. README Documentation
    The existing README has been updated with a new section titled:
    Phase 5 — Global Layout & Navigation
    It documents:

- Shared layout architecture.
- New and modified files.
- Header responsibilities.
- Centralized navigation configuration.
- Mobile menu interaction.
- Future route visibility.
- Footer content sources.
- Accessibility decisions.
- Theme integration.
- Windows Command Prompt installation.
- Validation commands.
- Actual verification results.
- Known limitations.
- Suggested Git commit.
- Updated development roadmap.
  Earlier phase documentation has been retained.

13. Remaining Limitations
    Item Current position
    GitHub synchronization Remote certificate verification failed
    Additional remote changes Could not independently compare
    Windows execution Instructions prepared, direct Windows testing pending
    Browser testing Chromium verified
    Safari and Firefox Not tested
    Physical mobile devices Not tested
    External social profile availability Not tested during this phase
    Navigation JSON validation Separate static configuration outside the existing Zod content modules
    Copyright year Updates during production builds
    Future portfolio routes Hidden until implemented
    Dedicated Contact page Footer destination used temporarily
    Resume download Deferred
    Production deployment Deferred
    The browser automation used for this phase was temporary and is not included as a permanent test suite in the delivered patch.

There are no unresolved TypeScript, ESLint, Prettier, JSON content test or production build failures. 14. Scope Compliance
Feature Phase 5 status
Global layout ✅ Implemented
Shared header ✅ Implemented
Desktop navigation ✅ Implemented
Mobile navigation ✅ Implemented
Centralized navigation configuration ✅ Implemented
Shared footer ✅ Implemented
Theme integration ✅ Implemented
Keyboard interaction ✅ Implemented
Skip-to-content link ✅ Implemented
Responsive foundations ✅ Implemented
Existing homepage Preserved
Existing custom 404 Preserved
Existing JSON content architecture Preserved
Phase 4 design system Preserved
Complete homepage Deferred
Hero section Deferred
About and Skills sections Deferred
Project cards and detail pages Deferred
Blog and Resume pages Deferred
Contact form Deferred
Email backend Deferred
Additional SEO implementation Deferred
Deployment Deferred
Final ZIP Deferred 15. Recommended Git Commit
After successfully applying and verifying the patch locally, review the changes:
git status

Stage them:
git add .

Create the Phase 5 commit:
git commit -m "feat: implement global portfolio layout and navigation"

Suggested commit message
feat: implement global portfolio layout and navigation

No commit or remote push has been performed on your behalf. 16. Updated Development Roadmap
Phase Description Status
01 Portfolio analysis and architecture ✅ Completed
02 Project initialization and tooling ✅ Completed
03 JSON architecture, TypeScript types and Zod validation ✅ Completed
04 Design system and theme management ✅ Completed
05 Global layout and navigation ✅ Completed
06 Homepage implementation ⏳ Awaiting approval
07 About, Skills, Experience and Journey Pending
08 Projects and dynamic detail pages Pending
09 Blog and Resume Pending
10 Contact form and backend Pending
11 SEO, accessibility and optimization Pending
12 Final validation, preview, documentation and ZIP Pending
Phase 5 — Final Verdict
Evaluation Result
Existing project recovered ✅
Global layout architecture ✅
Reusable header and footer ✅
Responsive navigation ✅
Accessible mobile menu ✅
Centralized navigation configuration ✅
Existing professional information preserved ✅
Theme persistence ✅
Keyboard interaction ✅
Five responsive widths ✅
Ten theme and viewport combinations ✅
Existing JSON validation ✅
Production build ✅
README documentation ✅
Incremental patch verification ✅
Additional application dependencies None
Phase 5 is complete.

The project now has the shared application structure necessary for implementing the actual portfolio homepage. Future pages can reuse the established header, navigation, footer, responsive container and theme system.

Phase 6 will be the first phase dedicated to building the complete homepage experience.

I will stop here and wait for your approval before starting Phase 6.
