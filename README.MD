Phase 8 of 12 — Completed ✅
Projects Showcase & Dynamic Project Details

Phase 8 has been successfully implemented, tested and packaged as an incremental Git patch. The portfolio now has a dedicated Projects page, category filtering, individual project detail pages, reusable project cards and project-specific SEO metadata.

All four existing project records have been preserved.
Phase 8 summary Result
Approved projects displayed 4
Featured projects 3
Dynamic project detail pages 4
Project categories currently available 2
External project URLs checked 9
Required npm checks 5/5 passed
Responsive browser combinations 50/50 passed
Files changed 11
New application dependencies 0
Incremental patch verification ✅ Passed

1. Download Phase 8
   Deliverable Download
   Complete Phase 8 incremental Git patch portfolio-phase8.patch
   Updated README documentation README-phase8.md
   You only need to apply the patch. It includes all newly created files, modified components, project data updates, validation changes and the updated README.md.

You do not need to manually collect or copy individual source files from this response.

The complete cumulative project state has been preserved in the workspace for future phases. The final runnable ZIP remains scheduled for Phase 12. 2. Existing project inspection
Before implementing Phase 8, I inspected the existing portfolio directory, previous documentation, source files, dependencies, project records and validation architecture.
Previous phase verification
Foundation Status
Phase 1 — Approved content architecture ✅ Present
Phase 2 — Next.js and development tooling ✅ Present
Phase 3 — JSON, TypeScript and Zod validation ✅ Present
Phase 4 — Design system and theme management ✅ Present
Phase 5 — Global layout and navigation ✅ Present
Phase 6 — Homepage implementation ✅ Present
Phase 7 — About page ✅ Present
Phase 7 — Skills page ✅ Present
Phase 7 — Experience page ✅ Present
Phase 7 — Learning Journey page ✅ Present
Existing project cards ✅ Present
Existing project data helpers ✅ Present
Previous README documentation ✅ Preserved
All required Phase 7 foundations were available in the workspace. No previous phase reconstruction was necessary.

I also inspected the installed Next.js documentation for dynamic routing, static parameter generation and metadata generation, following the repository's AGENTS.md instructions.
Existing technology stack preserved
Technology Existing version
Next.js 16.5.3
React 19.3.1
TypeScript 6.0.3
Tailwind CSS 4.3.5
Zod 4.6.7
Lucide React 1.95.0
next-themes 0.4.6
Motion 15.0.3
No application packages were added or upgraded. 3. New routes implemented
Phase 8 introduces one listing route and one dynamic route pattern that currently generates four individual project pages.
Route Page Status
/projects Projects showcase ✅ Implemented
/projects/zap-shift Zap Shift details ✅ Implemented
/projects/eventhive EventHive details ✅ Implemented
/projects/coursenest CourseNest details ✅ Implemented
/projects/backend-nestjs Backend-NestJS details ✅ Implemented
/projects/invalid-slug Custom 404 handling ✅ Verified
All available project detail pages were generated successfully during the production build.
Updated website route map
#chatgpt-mermaid-_r_3c0_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3c0_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3c0_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3c0_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3c0_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3c0_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3c0_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3c0_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3c0_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3c0_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3c0_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3c0_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3c0_ p{margin:0;}#chatgpt-mermaid-_r_3c0_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3c0_ .label text,#chatgpt-mermaid-_r_3c0_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .node rect,#chatgpt-mermaid-_r_3c0_ .node circle,#chatgpt-mermaid-_r_3c0_ .node ellipse,#chatgpt-mermaid-_r_3c0_ .node polygon,#chatgpt-mermaid-_r_3c0_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .rough-node .label text,#chatgpt-mermaid-_r_3c0_ .node .label text,#chatgpt-mermaid-_r_3c0_ .image-shape .label,#chatgpt-mermaid-_r_3c0_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3c0_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .rough-node .label,#chatgpt-mermaid-_r_3c0_ .node .label,#chatgpt-mermaid-_r_3c0_ .image-shape .label,#chatgpt-mermaid-_r_3c0_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3c0_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3c0_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3c0_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3c0_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3c0_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3c0_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3c0_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3c0_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3c0_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3c0_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3c0_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3c0_ .icon-shape,#chatgpt-mermaid-_r_3c0_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3c0_ .icon-shape p,#chatgpt-mermaid-_r_3c0_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3c0_ .icon-shape .label rect,#chatgpt-mermaid-_r_3c0_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3c0_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3c0_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3c0_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3c0_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3c0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3c0_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3c0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3c0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3c0_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3c0_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3c0_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3c0_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3c0_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3c0_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3c0_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .node rect,#chatgpt-mermaid-_r_3c0_ .node circle,#chatgpt-mermaid-_r_3c0_ .node ellipse,#chatgpt-mermaid-_r_3c0_ .node polygon,#chatgpt-mermaid-_r_3c0_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3c0_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3c0_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3c0_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3c0_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3c0_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}PortfolioHomeAboutSkillsProjectsExperienceLearning JourneyZap ShiftEventHiveCourseNestBackend-NestJSFeatured ProjectsUnknown slugCustom 404

4. Projects listing page
   Route — /projects

The dedicated Projects page provides a central location for recruiters, clients and developers to explore the available portfolio projects.
Implemented features

- Professional page introduction
- Responsive project card grid
- Category filtering
- Featured project indicators
- Project names
- Short project descriptions
- Technology badges
- Academic assignment identification
- Project image placeholders
- View details links
- Available GitHub repository links
- Available live demo links
- Separate server repository links
- Separate database repository links
- API endpoint links
- Empty-state handling
  The page reuses the existing global layout, typography, theme tokens, container widths and shared components.
  Category filtering
  The existing project records support two populated categories, so a simple category filter has been implemented.
  Filter Projects displayed
  All projects 4
  Full-stack & backend 3
  Learning & practice 1
  The filtering behavior is generated from the actual project categories.

Empty categories are hidden. For example, a Frontend filter will become available when a project belonging to that category is added to the JSON data.

The filtering implementation also includes:

- Keyboard-accessible buttons
- Visible selected state
- aria-pressed state
- Screen-reader result count
- Responsive wrapping
- No additional filtering dependency
  Only the filtering component requires client-side interaction. Project cards continue to be rendered on the server.

5. Project information audit
   All four records from the existing projects.json have been retained.
   5.1 Zap Shift
   Route: /projects/zap-shift
   Field Information
   Project type Parcel delivery management application
   Category Full-stack & backend
   Featured Yes
   Technologies React, Node.js, Express.js, MongoDB
   Confirmed features Parcel booking, role-based dashboards
   Project origin Unconfirmed
   Personal contributions Awaiting verified information
   Available links:

- GitHub repository
- Live demo
  The existing description concerning separate dashboards for users, riders and administrators has been preserved.
  5.2 EventHive
  Route: /projects/eventhive
  Field Information
  Project type Event management and ticket booking API
  Category Full-stack & backend
  Origin Academic assignment
  Featured Yes
  Technologies Node.js, Express.js, TypeScript, PostgreSQL
  Personal contributions Awaiting verified information
  Confirmed features:
- Event management
- Ticket booking
- Authentication
- Role-based access control
  Available links:
- API repository
- Database repository
- API endpoint
  The database repository supplied in your Phase 8 instructions has been added to the project record.

The API endpoint is displayed separately from a frontend live demo. EventHive remains clearly identified as a course assignment.
5.3 CourseNest
Route: /projects/coursenest
Field Information
Project type Course management application
Category Full-stack & backend
Featured Yes
Technologies React, JavaScript, Firebase Authentication, JWT
Project origin Unconfirmed
Personal contributions Awaiting verified information
Confirmed features:

- Course management
- Course enrollment
- Google sign-in
  Available links:
- Client repository
- Server repository
- Live demo
  All existing CourseNest URLs were preserved.
  5.4 Backend-NestJS
  Route: /projects/backend-nestjs
  Field Information
  Project type NestJS learning project
  Category Learning & practice
  Origin Practice
  Featured No
  Technologies NestJS, TypeScript
  Live demo Unavailable
  Available link:
- GitHub repository
  The record retains its learning-focused description covering NestJS project structure, modules, controllers and services.

It remains separate from professional employment and completed commercial work. 6. Dynamic project detail pages
All project detail pages are generated through a single reusable App Router implementation.

File: src/app/projects/[slug]/page.tsx

Each page conditionally displays the available information.
Detail section Rendering behavior
Project name Always displayed
Short summary Always displayed
Category Displayed from JSON
Academic classification Displayed when applicable
Overview Displayed when a description exists
Key features Displayed when the array contains entries
Technologies Displayed when available
Personal contributions Displayed when verified entries exist
Implementation information Included through the existing description
Project image Displayed when supplied
Image placeholder Displayed when the image is unavailable
Live demo Displayed when a valid URL exists
GitHub repository Displayed when a valid URL exists
Server repository Displayed when available
Database repository Displayed when available
API endpoint Displayed when available
Back to projects Always available
Empty optional sections remain hidden.

No fabricated technical decisions, responsibilities or business outcomes have been included.
How dynamic routing works
#chatgpt-mermaid-_r_3bh_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_3bh_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3bh_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_3bh_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_3bh_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_3bh_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_3bh_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_3bh_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_3bh_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_3bh_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3bh_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3bh_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_3bh_ p{margin:0;}#chatgpt-mermaid-_r_3bh_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_3bh_ .label text,#chatgpt-mermaid-_r_3bh_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .node rect,#chatgpt-mermaid-_r_3bh_ .node circle,#chatgpt-mermaid-_r_3bh_ .node ellipse,#chatgpt-mermaid-_r_3bh_ .node polygon,#chatgpt-mermaid-_r_3bh_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .rough-node .label text,#chatgpt-mermaid-_r_3bh_ .node .label text,#chatgpt-mermaid-_r_3bh_ .image-shape .label,#chatgpt-mermaid-_r_3bh_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_3bh_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .rough-node .label,#chatgpt-mermaid-_r_3bh_ .node .label,#chatgpt-mermaid-_r_3bh_ .image-shape .label,#chatgpt-mermaid-_r_3bh_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_3bh_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_3bh_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3bh_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3bh_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_3bh_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3bh_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3bh_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3bh_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_3bh_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_3bh_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_3bh_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_3bh_ .icon-shape,#chatgpt-mermaid-_r_3bh_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_3bh_ .icon-shape p,#chatgpt-mermaid-_r_3bh_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_3bh_ .icon-shape .label rect,#chatgpt-mermaid-_r_3bh_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_3bh_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_3bh_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_3bh_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_3bh_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_3bh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_3bh_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_3bh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_3bh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3bh_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_3bh_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_3bh_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3bh_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_3bh_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_3bh_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_3bh_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .node rect,#chatgpt-mermaid-_r_3bh_ .node circle,#chatgpt-mermaid-_r_3bh_ .node ellipse,#chatgpt-mermaid-_r_3bh_ .node polygon,#chatgpt-mermaid-_r_3bh_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_3bh_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_3bh_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_3bh_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_3bh_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_3bh_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}projects.jsonZod validationTyped project data helpersgetProjectsgetFeaturedProjectsgetProjectBySlugProjects listinggenerateStaticParamsHomepage featured cardsDynamic project routesProject exists?Project details and metadataCustom 404YesNo

Adding projects in future
When you have another approved project, you can add the record to src/data/projects.json, provide a unique slug and run the content checks and build.

The existing architecture will automatically handle:

1. Content validation.
2. Projects listing.
3. Category availability.
4. Featured homepage placement when enabled.
5. Individual detail route generation.
6. Project-specific metadata.
   You will not need to create a separate React page for each new project.
7. Updated JSON and validation architecture
   The existing project schema already supported most Phase 8 requirements.

Only one additional optional project field was needed.
New project field
Field Type Purpose
databaseGithubUrl Optional HTTP(S) URL Separate database repository
This field is currently used by EventHive.
Current project data structure
JSON field Purpose
name Project name
slug Unique route identifier
category Project classification
origin Academic, practice or other supported origin
summary Short description
description Detailed overview and implementation information
technologies Technology names
githubUrl Primary repository
serverGithubUrl Server-side repository
databaseGithubUrl Database repository
liveUrl Live application URL
apiUrl API endpoint
image.src Project image location
image.alt Meaningful image description
featured Homepage featured status
features Verified project features
contributions Verified personal contributions
Additional JSON file
src/data/project-labels.json centralizes project interface text, including:

- Page introduction
- Category labels
- Filtering labels
- Featured label
- View details
- View all projects
- Back to projects
- Repository labels
- Detail section headings
- Empty-state text
  TypeScript and Zod
  The new repository field uses the existing optional URL validation pattern.

The implementation preserves:

- Schema-derived TypeScript types
- Unique slug validation
- Lowercase slug conventions
- HTTP(S) URL validation
- Empty optional URL support
- Existing content helpers
- Strict TypeScript compatibility
- Existing project records
  No duplicated project interfaces or any types were introduced.

8. Homepage and navigation integration
   Homepage improvements
   The Featured Projects section now provides:

- Individual View details links
- Existing repository links
- Existing live demo links
- Featured project indicators
- Technology badges
- A View all projects link
  The original homepage project anchor remains available.
  Action Destination
  Hero — View Projects #projects
  Featured Zap Shift — View details /projects/zap-shift
  Featured EventHive — View details /projects/eventhive
  Featured CourseNest — View details /projects/coursenest
  View all projects /projects
  Updated shared navigation
  Navigation item Destination
  Home /
  About /about
  Skills /skills
  Projects /projects
  Experience /experience
  Journey /journey
  Contact #contact
  The Projects navigation item remains visually active when visitors open individual project pages.

Existing mobile menu behavior and theme controls have been preserved. 9. Files created and modified
Newly created files
File Purpose
src/app/projects/page.tsx Projects listing page
src/app/projects/[slug]/page.tsx Dynamic project details and metadata
src/components/projects/project-grid.tsx Interactive category filtering and responsive grid
src/data/project-labels.json Centralized interface content
Modified files
File Changes
src/components/projects/project-card.tsx Improved cards, featured status, categories, detail links and shared external links
src/components/home/previews.tsx Added View all projects navigation
src/components/layout/navigation.tsx Added nested-route active navigation
src/data/navigation.json Changed Projects destination to /projects
src/data/projects.json Added EventHive database repository
src/lib/validations/index.ts Added optional database repository validation
README.md Phase 8 documentation and roadmap
Patch statistics
Metric Count
New files 4
Modified files 7
Total changed files 11
Insertions 325
Deletions 40
Existing package files, global CSS tokens, font files, theme provider, About, Skills, Experience and Journey implementations were left unchanged. 10. SEO implementation
Project-specific metadata uses the existing Next.js Metadata API.
Implemented

- Unique project titles
- Project-specific descriptions
- Open Graph titles
- Open Graph descriptions
- Open Graph website type
- Static project parameter generation
- Proper unknown-slug handling
- Project listing metadata
  Generated metadata examples
  Project Page title
  Zap Shift Zap Shift | Mirazul Islam
  EventHive EventHive | Mirazul Islam
  CourseNest CourseNest | Mirazul Islam
  Backend-NestJS Backend-NestJS | Mirazul Islam
  Descriptions are generated directly from the validated project summaries.
  Intentionally deferred SEO information
- Production canonical URLs
- Production domain configuration
- Project-specific Open Graph screenshots
  A confirmed production domain and actual project screenshots have not been supplied. These fields remain omitted.

11. Design and accessibility
    Design consistency
    Phase 8 continues the approved Phase 4–7 visual system.
    Design element Implementation
    Default appearance Existing dark-first visual direction
    Light mode Existing theme system
    Heading typography Space Grotesk
    Body typography Inter
    Accent colors Existing cyan and blue tokens
    Project cards Existing card surfaces and borders
    Technology badges Existing shared Tags component
    Image placeholders Existing ImagePlaceholder component
    Heading layout Existing PageIntro component
    Mobile layout Single-column listing
    Tablet and desktop Two-column listing
    Detail layout Two columns from 1024px
    The listing uses two columns on wider screens to give project descriptions, badges and repository links sufficient room.
    Accessibility improvements

- One primary heading per page
- Appropriate heading levels for homepage and listing cards
- Native links for navigation
- Native buttons for category filtering
- Visible keyboard focus
- Accessible external-link labels
- Active navigation states
- aria-pressed for selected filters
- Screen-reader filter result announcements
- Responsive technology badge wrapping
- Reduced-motion support
- Descriptive image alt-text support
- Maintained 16:9 image placeholder ratios
  No generated project screenshots or invented visual assets have been introduced.

12. Actual testing and validation
    All required commands were executed against the updated project.
    12.1 Required npm checks
    Command Actual result
    npm run typecheck ✅ Passed
    npm run lint ✅ Passed
    npm run format:check ✅ Passed
    npm run test:content ✅ Passed
    npm run build ✅ Passed
    The content validation confirmed four project records and three featured projects.

The formatting check was repeated successfully after the documentation update.
12.2 Production build
The production build generated all expected routes.
Route Build result
/ ✅ Static
/about ✅ Static
/skills ✅ Static
/experience ✅ Static
/journey ✅ Static
/projects ✅ Static
/projects/zap-shift ✅ Statically generated
/projects/eventhive ✅ Statically generated
/projects/coursenest ✅ Statically generated
/projects/backend-nestjs ✅ Statically generated
/\_not-found ✅ Static
12.3 Responsive browser testing
Actual Chromium automation was executed against the production build.

Each cell represents testing in both dark and light themes.
Viewport Projects Zap Shift EventHive CourseNest Backend-NestJS
320px ✅ ✅ ✅ ✅ ✅
375px ✅ ✅ ✅ ✅ ✅
768px ✅ ✅ ✅ ✅ ✅
1024px ✅ ✅ ✅ ✅ ✅
1440px ✅ ✅ ✅ ✅ ✅
Total: 50 of 50 page, viewport and theme combinations passed.

The tests checked document overflow, interactive element boundaries, placeholder aspect ratios, headings, reduced-motion styles, project links and theme state.
12.4 Functional browser testing
Test Actual result
Projects listing returns HTTP 200 ✅ Passed
All four project detail routes return HTTP 200 ✅ Passed
All four project names match JSON ✅ Passed
Homepage featured project links ✅ Passed
Homepage View all projects link ✅ Passed
Back to projects navigation ✅ Passed
Desktop Projects navigation ✅ Passed
Mobile Projects navigation ✅ Passed
Mobile menu keyboard opening and closing ✅ Passed
Nested Projects active state ✅ Passed
Dark/light theme switching ✅ Passed
Theme retained during subsequent page loads ✅ Passed
Keyboard category filtering ✅ Passed
Visible keyboard focus ✅ Passed
Technology badge boundaries ✅ Passed
Placeholder aspect ratios ✅ Passed
Reduced-motion styles ✅ Passed
Project-specific metadata ✅ Passed
Open Graph metadata ✅ Passed
Unknown project slug ✅ HTTP 404
Custom 404 heading ✅ Passed
Unexpected browser console errors ✅ None detected
Uncaught browser exceptions ✅ None detected
12.5 Category filter testing
Selected filter Expected Actual Result
All projects 4 4 ✅ Passed
Full-stack & backend 3 3 ✅ Passed
Learning & practice 1 1 ✅ Passed
The category filters were exercised using keyboard controls at mobile and desktop widths.
12.6 External link testing
All nine project-related HTTP destinations were requested directly.
Project Destination HTTP status
Zap Shift GitHub repository ✅ 200
Zap Shift Live demo ✅ 200
EventHive API repository ✅ 200
EventHive Database repository ✅ 200
EventHive API endpoint ✅ 200
CourseNest Client repository ✅ 200
CourseNest Server repository ✅ 200
CourseNest Live demo ✅ 200
Backend-NestJS GitHub repository ✅ 200
Result: 9 of 9 destinations returned HTTP 200.

The rendered listing and detail page URLs were also compared against the JSON records.

These checks establish URL reachability at the time of testing. They do not establish that every authentication flow, API operation or application feature inside the external projects works correctly. 13. Incremental Git patch verification
The Phase 8 patch was generated against the actual Phase 7 workspace baseline.

I saved the baseline before making changes and subsequently tested the completed patch against a clean copy.
Verification step Result
Captured original Phase 7 file tree ✅ Passed
Generated incremental Git diff ✅ Passed
Included all 11 changed files ✅ Passed
Reconstructed clean Phase 7 baseline ✅ Passed
Verified original baseline tree ✅ Passed
Executed git apply --check ✅ Passed
Applied Phase 8 patch ✅ Passed
Compared resulting Git file tree with completed implementation ✅ Exact match
This verifies that the supplied patch reproduces the implemented Phase 8 project from the inspected Phase 7 baseline.

Download the verified patch: portfolio-phase8.patch

No GitHub push was performed. 14. Windows 10 and VS Code instructions
If you want to review Phase 8 locally before the final ZIP delivery, follow these steps.
Step 1 — Download the patch
Save portfolio-phase8.patch in your Windows Downloads folder.
Step 2 — Open the existing project

1. Open VS Code.
2. Select File → Open Folder.
3. Select your existing Phase 7 portfolio folder.
4. Select Terminal → New Terminal.
5. Choose Command Prompt (CMD).
   Make sure the current directory contains package.json.
   Step 3 — Check compatibility
   git status
   git apply --check "%USERPROFILE%\Downloads\portfolio-phase8.patch"

If the second command completes without reporting an error, the patch is compatible with your current files.

If it reports a conflict, preserve your local changes and stop before applying the patch.
Step 4 — Apply Phase 8
git apply "%USERPROFILE%\Downloads\portfolio-phase8.patch"
git status

The new files should now appear in VS Code.
Step 5 — Install dependencies
No application dependencies changed during Phase 8.

If your dependencies are already installed, you can skip this step. For a clean installation, use Node.js 24 or newer and run:
npm ci

Step 6 — Run validation
npm run typecheck
npm run lint
npm run format:check
npm run test:content
npm run build

Step 7 — Start the development server
npm run dev

Step 8 — Review the new pages
Page Local address
Homepage http://localhost:3000
Projects http://localhost:3000/projects
Zap Shift http://localhost:3000/projects/zap-shift
EventHive http://localhost:3000/projects/eventhive
CourseNest http://localhost:3000/projects/coursenest
Backend-NestJS http://localhost:3000/projects/backend-nestjs
Invalid project test http://localhost:3000/projects/invalid-project
Press Ctrl+C in the terminal to stop the development server. 15. Known limitations and missing information
The following items remain intentionally pending.
Missing information Current handling
Actual project screenshots Existing image placeholders
Zap Shift personal contributions Hidden
EventHive personal contributions Hidden
CourseNest personal contributions Hidden
Detailed technical challenges and solutions Limited to existing verified descriptions
Zap Shift project origin Preserved as unconfirmed
CourseNest project origin Preserved as unconfirmed
EventHive frontend demo Hidden
Backend-NestJS live deployment Hidden
Production portfolio domain Canonical URLs omitted
Project-specific Open Graph images Deferred
Testing environment limitations
The testing environment restricted automatic network interface discovery. I resolved this for production testing by explicitly binding the application to 127.0.0.1 on port 3088.

The installed Chromium launcher also lacked its browser executable. A temporary Chromium installation outside the portfolio directory was used for automation.

Neither workaround introduced application dependencies or changes to the project's deployment configuration.

The following remain untested:

- Physical mobile devices
- Windows 10 execution on your own computer
- Safari
- Firefox
- Formal screen-reader accessibility audit
- Complete workflows inside third-party project demos

16. Updated README
    The README now includes:

- Phase 8 implementation summary
- Project listing architecture
- Dynamic routing explanation
- Project data structure
- New database repository field
- Reusable components
- Category filtering behavior
- SEO implementation
- Responsive behavior
- Accessibility decisions
- Validation results
- Environment limitations
- Windows CMD instructions
- Updated 12-phase roadmap
  Previous phase documentation has been preserved.

Download: README-phase8.md

The updated documentation is also included in the patch under the original README.md filename. 17. Suggested Git commit
After applying and reviewing the patch locally, you can create the commit.
git add README.md src/app/projects src/components/home/previews.tsx src/components/layout/navigation.tsx src/components/projects src/data/navigation.json src/data/project-labels.json src/data/projects.json src/lib/validations/index.ts

git commit -m "feat: implement projects showcase and dynamic project pages"

Recommended commit message
feat: implement projects showcase and dynamic project pages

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
    9 Scope pending your approval ⏳ Awaiting approval
    10 Contact Form & Backend Planned
    11 Scope pending your approval Planned
    12 Final Verification & Complete Runnable ZIP Planned
    Overall progress — 8 of 12 phases completed (66.7%).

Four phases remain. Phase 9 and Phase 11 scopes have been left open for your instructions.
Phase 8 final status
Deliverable Status
Dedicated Projects page ✅ Completed
Dynamic project detail pages ✅ Completed
Reusable project cards ✅ Completed
Category filtering ✅ Completed
Verified project data preservation ✅ Completed
EventHive database repository ✅ Added
Homepage integration ✅ Completed
Shared navigation integration ✅ Completed
Project-specific SEO ✅ Completed
Responsive and accessibility checks ✅ Passed within tested scope
Required npm checks ✅ Passed
External URL checks ✅ 9/9 passed
Browser viewport checks ✅ 50/50 passed
Incremental Git patch ✅ Generated and verified
README update ✅ Completed
Cumulative project state ✅ Preserved
GitHub push Not performed
Deployment Not performed
Final ZIP Reserved for Phase 12
Your Phase 8 deliverables
Your final delivery requirement remains unchanged. Phase 12 will provide one complete runnable portfolio ZIP containing the cumulative implementation, configuration, dependencies manifest, lockfile, content files and documentation.

Phase 8 is complete. I have stopped here and will wait for your approval before beginning Phase 9.
