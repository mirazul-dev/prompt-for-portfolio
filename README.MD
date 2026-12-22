Phase 3 — JSON Architecture, TypeScript Types & Zod Validation
Status: ✅ Successfully completed
Project: Mirazul Islam — Personal Portfolio
Current phase: Phase 3 of 12
Next phase: Awaiting your approval

The portfolio now has a centralized, type-safe content architecture with all eight JSON files, reusable TypeScript types, Zod validation schemas, data access helpers and automated content tests.

All required checks passed successfully. The existing Phase 2 homepage and 404 page remain functional.

No Phase 4 implementation has been started.

1. Download Phase 3 Project Update
   This incremental patch contains the changes required to upgrade your existing Phase 2 project to Phase 3.
   Property Details
   Files created or modified 14
   JSON content files 8
   New dependencies 0
   New npm test commands 1
   Project records 4
   Featured projects 3
   Patch application verification ✅ Passed
   Final ZIP Deferred to Phase 12
   I verified the patch by applying it to a clean copy of the original Phase 2 project and comparing the resulting files with the completed Phase 3 project. They matched exactly.

Repository access limitation: The connection to your GitHub repository failed certificate verification. I therefore used the existing local Phase 2 project as the implementation baseline. No changes have been pushed to GitHub.

Instructions for applying the patch on Windows are provided in Section 11. 2. Initial Project Inspection
Before modifying the project, I inspected the existing architecture and configuration.
File or directory Inspection result
README.md Phase 2 documentation reviewed
AGENTS.md Existing framework instructions reviewed
package.json Dependencies and scripts verified
tsconfig.json Strict TypeScript and import aliases confirmed
profile.json Existing authoritative information confirmed
about.json Empty paragraphs
skills.json Empty categories
experience.json WebAppick employment confirmed
education.json Empty array
projects.json Empty array
journey.json Empty milestones
social-links.json Current professional URLs confirmed
src/types/ No previous type implementation
src/lib/ No previous data or validation implementation
src/app/page.tsx Existing placeholder reviewed
src/app/layout.tsx Existing metadata and layout reviewed
src/app/not-found.tsx Existing 404 implementation reviewed
2.1 Existing technology versions
The installed dependencies were reused throughout this phase.
Technology Installed version
Node.js 24.24.0
Next.js 16.5.3
React 19.3.1
TypeScript 6.0.3
Tailwind CSS 4.3.5
Zod 4.6.7
ESLint 10.17.0
Prettier 3.10.3
No dependency reinstallation was necessary. The existing package lockfile remains unchanged. 3. Summary of Completed Work
Task Status
Inspect existing Phase 2 files ✅ Completed
Preserve existing application configuration ✅ Completed
Retain eight JSON files ✅ Completed
Improve JSON content structures ✅ Completed
Populate supported professional information ✅ Completed
Separate professional and learning technologies ✅ Completed
Add repository-supported projects ✅ Completed
Create TypeScript types using z.infer ✅ Completed
Create Zod validation schemas ✅ Completed
Validate required fields ✅ Completed
Validate optional and empty values ✅ Completed
Validate email addresses and URLs ✅ Completed
Validate date formats ✅ Completed
Validate project slugs ✅ Completed
Detect duplicate project slugs ✅ Completed
Create centralized data helpers ✅ Completed
Implement featured project filtering ✅ Completed
Implement project lookup by slug ✅ Completed
Connect existing homepage to validated data ✅ Completed
Add automated content tests ✅ Completed
Update README documentation ✅ Completed
Update development roadmap ✅ Completed
Verify production build ✅ Passed
Verify Phase 2 functionality ✅ Passed 4. Final Folder Structure
The project retains the approved Phase 2 foundation.
portfolio/
│
├── public/
│ ├── images/
│ ├── icons/
│ └── files/
│
├── src/
│ ├── app/
│ │ ├── layout.tsx
│ │ ├── page.tsx
│ │ ├── globals.css
│ │ └── not-found.tsx
│ │
│ ├── components/
│ │ ├── layout/
│ │ ├── shared/
│ │ └── ui/
│ │
│ ├── data/
│ │ ├── profile.json
│ │ ├── about.json
│ │ ├── skills.json
│ │ ├── experience.json
│ │ ├── education.json
│ │ ├── projects.json
│ │ ├── journey.json
│ │ └── social-links.json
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
Generated files, dependencies, build output and empty-directory markers are omitted from this diagram.
4.1 New files
File Responsibility
src/lib/validations/index.ts All content validation schemas and validation error handling
src/lib/data/index.ts Centralized JSON imports and reusable data helpers
src/types/index.ts Reusable TypeScript types inferred from Zod
tests/content.ts Automated content validation and helper tests
tests/tsconfig.json TypeScript configuration for executing content tests
4.2 Modified files
File Changes
src/data/about.json Introduction, development journey, interests, strengths and goals
src/data/skills.json Categorized skills with usage context
src/data/experience.json Responsibilities and confirmed professional technology
src/data/projects.json Four repository-supported projects
src/data/journey.json Professional and learning milestones
src/app/layout.tsx Uses validated profile data
src/app/page.tsx Uses validated profile data
package.json Added content testing command
README.md Added Phase 3 documentation and roadmap
The existing profile.json, education.json and social-links.json already had suitable content or empty states. They are now covered by the validation architecture without unnecessary modifications. 5. Implemented Content Architecture
5.1 How everything works
#chatgpt-mermaid-_r_2ri_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_2ri_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_2ri_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_2ri_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_2ri_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_2ri_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_2ri_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_2ri_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_2ri_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_2ri_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ri_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ri_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_2ri_ p{margin:0;}#chatgpt-mermaid-_r_2ri_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_2ri_ .label text,#chatgpt-mermaid-_r_2ri_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .node rect,#chatgpt-mermaid-_r_2ri_ .node circle,#chatgpt-mermaid-_r_2ri_ .node ellipse,#chatgpt-mermaid-_r_2ri_ .node polygon,#chatgpt-mermaid-_r_2ri_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .rough-node .label text,#chatgpt-mermaid-_r_2ri_ .node .label text,#chatgpt-mermaid-_r_2ri_ .image-shape .label,#chatgpt-mermaid-_r_2ri_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_2ri_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .rough-node .label,#chatgpt-mermaid-_r_2ri_ .node .label,#chatgpt-mermaid-_r_2ri_ .image-shape .label,#chatgpt-mermaid-_r_2ri_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_2ri_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_2ri_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ri_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ri_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_2ri_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_2ri_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ri_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ri_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_2ri_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_2ri_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ri_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_2ri_ .icon-shape,#chatgpt-mermaid-_r_2ri_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_2ri_ .icon-shape p,#chatgpt-mermaid-_r_2ri_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_2ri_ .icon-shape .label rect,#chatgpt-mermaid-_r_2ri_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ri_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_2ri_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_2ri_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_2ri_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_2ri_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_2ri_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_2ri_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_2ri_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ri_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_2ri_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ri_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_2ri_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_2ri_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_2ri_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_2ri_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .node rect,#chatgpt-mermaid-_r_2ri_ .node circle,#chatgpt-mermaid-_r_2ri_ .node ellipse,#chatgpt-mermaid-_r_2ri_ .node polygon,#chatgpt-mermaid-_r_2ri_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_2ri_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_2ri_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_2ri_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_2ri_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ri_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Eight JSON filesZod validation schemasValid content?Typed data helpersFile and field errorInferred TypeScript typesExisting Server ComponentsFuture portfolio pagesAutomated content testsYesNo
This structure separates the main responsibilities of the project.
Layer Responsibility
JSON Stores your actual portfolio information
Zod Checks whether the information follows the expected structure
TypeScript Helps developers use the validated information correctly
Data helpers Retrieve and filter portfolio information
React components Display the information
Automated tests Check that important behaviors continue to work
Simple example
Suppose you change your professional email in profile.json.

The content architecture will:

1. Read the updated JSON.
2. Validate the email address.
3. Make the validated profile available through getProfile().
4. Allow future components to display the updated email.
   If the email address is invalid, validation reports the relevant file and field.

You do not need to update individual components every time your personal information changes. 6. JSON Content Overview
6.1 profile.json
Your authoritative professional information remains unchanged.
{
"name": "Mirazul Islam",
"title": "Aspiring Software Engineer",
"tagline": "Building modern web applications and growing as a software engineer.",
"email": "mirazul.dev@gmail.com",
"location": {
"country": "Bangladesh"
},
"image": {
"src": "",
"alt": ""
}
}
Validation

- Name must contain meaningful text.
- Professional title is required.
- Tagline is required.
- Email must have a valid format.
- Country is required.
- Profile image is optional.
- Image URLs may remain empty.
- A supplied image requires alternative text.
  6.2 about.json
  The About content now contains five main fields.
  Field Purpose
  introduction Short professional introduction
  paragraphs Development and employment journey
  interests Technical interests
  strengths Supported development capabilities
  goals Professional development direction
  Current introduction
  I’m an aspiring software engineer from Bangladesh with professional experience in frontend development.

Development journey
At WebAppick, I built React interfaces and integrated REST APIs. I’m expanding my backend skills through projects and programming exercises.

This content distinguishes your professional frontend background from your developing backend capabilities.
6.3 skills.json
The implemented skill architecture separates technologies according to the context in which you have used them.
Category Usage Skills
Frontend development Professional React, reusable components, responsive interfaces, REST API integration
Application development Project JavaScript, TypeScript, Node.js, Express.js, MongoDB, PostgreSQL, Firebase Authentication
Backend learning Learning NestJS, TypeORM
Supported usage classifications
"professional" | "project" | "learning" | "academic"
A future skill category can use one of these four values.

For example, the professional frontend category follows this structure:
{
"name": "Frontend development",
"usage": "professional",
"skills": [
"React",
"Reusable components",
"Responsive interfaces",
"REST API integration"
]
}
Content integrity decisions

- No arbitrary proficiency percentages.
- No unsupported expertise levels.
- No claim of professional backend employment.
- No automatic addition of Next.js to your professional experience simply because this portfolio uses it.
  6.4 experience.json
  The confirmed employment record now includes responsibilities and technologies.
  [
  {
  "company": "WebAppick",
  "position": "Software Developer (Front-End)",
  "startDate": "2024-09",
  "endDate": "2025-08",
  "responsibilities": [
  "Built responsive interfaces and reusable components with React.",
  "Integrated REST APIs.",
  "Improved the user interface and maintained frontend consistency."
  ],
  "technologies": ["React"]
  }
  ]
  Validation
- Company name is required.
- Position is required.
- Start date is required.
- End date is optional.
- Dates must use YYYY-MM.
- An end date cannot come before its start date.
- Technologies can remain empty for a record where the stack has not been confirmed.
  6.5 education.json
  Current content:
  []
  Education information remains empty because no confirmed academic record was available.

The schema is ready to accept future records with the following fields.
Field Requirement
institution Required
degreeOrCourse Required
program Optional
startDate Optional
endDate Optional
status Optional
result Optional
Supported education statuses include:

- planned
- ongoing
- completed
- paused
  An empty education array successfully passes validation.
  6.6 projects.json
  Four project records have been added using the repository information reviewed during Phase 1.
  Current project inventory
  Project Category Origin Featured
  Zap Shift Full-Stack / Backend Unconfirmed Yes
  EventHive Full-Stack / Backend Academic Yes
  CourseNest Full-Stack / Backend Unconfirmed Yes
  Backend-NestJS Learning / Practice Practice No
  Featured project order

1. Zap Shift
2. EventHive
3. CourseNest
   The order follows the JSON array, making it easy to rearrange later.
   Project data structure
   Field Purpose
   name Project name
   slug Unique project URL identifier
   category Technical category
   origin Academic, personal, professional or other context
   summary Short project description
   description More detailed explanation
   technologies Repository-supported technologies
   githubUrl Primary repository
   serverGithubUrl Optional separate server repository
   liveUrl Optional live application
   apiUrl Optional API server
   image Image source and alternative text
   featured Featured project selection
   features Supported functionality
   contributions Confirmed individual contributions
   Example project record
   {
   "name": "Zap Shift",
   "slug": "zap-shift",
   "category": "full-stack-backend",
   "origin": "unconfirmed",
   "summary": "A parcel delivery management application.",
   "description": "The application supports parcel booking and provides separate dashboards for users, riders and administrators.",
   "technologies": [
   "React",
   "Node.js",
   "Express.js",
   "MongoDB"
   ],
   "githubUrl": "https://github.com/mirazul-dev/zap-shift",
   "liveUrl": "https://zap-shift-53715.web.app/",
   "image": {
   "src": "",
   "alt": ""
   },
   "featured": true,
   "features": [
   "Parcel booking",
   "Role-based dashboards"
   ],
   "contributions": []
   }
   Project-specific decisions
   Zap Shift

- Recorded as a full-stack application.
- Project origin remains unconfirmed.
- Individual contributions remain empty.
  EventHive
- Preserves its assignment attribution.
- Uses apiUrl for the backend server.
- Does not present the API server as a frontend demonstration.
  CourseNest
- Includes separate client and server repository URLs.
- Preserves the verified live application URL.
- Academic or personal classification remains unconfirmed.
  Backend-NestJS
- Classified as learning and practice.
- Excluded from featured projects.
- Provides a genuine non-featured project for filtering tests.
  Project publication limitation
  The current minimal architecture treats every record in projects.json as available to the data helpers.

There is currently no separate draft publication flag. Only information suitable for public use should be stored in this file.

No project cards or project detail pages have been implemented.
6.7 journey.json
Two milestones have been added.
Milestone Date Technologies
Started at WebAppick September 2024 React
Backend development practice Unconfirmed NestJS, TypeScript
The backend learning date remains empty.

The application will not need to invent dates to display future learning milestones.
6.8 social-links.json
Your latest approved contact details remain authoritative.
Platform URL
GitHub github.com/mirazul-dev
LinkedIn linkedin.com/in/mirazul-dev
Upwork upwork.com/freelancers/miraz
The schema supports an optional icon identifier for future UI components.

Your approved Upwork URL ending in /miraz has been preserved. 7. TypeScript Type Architecture
7.1 Type definitions
All reusable content types are centralized inside:

src/types/index.ts

The following nine types are available.
Type Represents
Profile Professional profile
About Biography and interests
Skills Skill categories and skills
Experience Employment records
Education Academic records
Projects Complete project collection
Project One individual project
Journey Learning milestones
SocialLinks Professional profile links
The eight content files have nine types because individual projects also need a reusable standalone type.
7.2 Why use z.infer?
The project uses Zod schemas to derive TypeScript types.

For example:
export type Project = z.infer<
typeof schemas.projectSchema

> ;
> This creates a TypeScript type directly from the project's validation schema.
> Benefits

- One authoritative definition for each data structure.
- Fewer duplicated interfaces.
- Better TypeScript autocomplete.
- Reduced risk of conflicting validation and type definitions.
- Easier future content maintenance.
  How changes propagate
  #chatgpt-mermaid-_r_2ue_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_2ue_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_2ue_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_2ue_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_2ue_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_2ue_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_2ue_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_2ue_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_2ue_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_2ue_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ue_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ue_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_2ue_ p{margin:0;}#chatgpt-mermaid-_r_2ue_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_2ue_ .label text,#chatgpt-mermaid-_r_2ue_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .node rect,#chatgpt-mermaid-_r_2ue_ .node circle,#chatgpt-mermaid-_r_2ue_ .node ellipse,#chatgpt-mermaid-_r_2ue_ .node polygon,#chatgpt-mermaid-_r_2ue_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .rough-node .label text,#chatgpt-mermaid-_r_2ue_ .node .label text,#chatgpt-mermaid-_r_2ue_ .image-shape .label,#chatgpt-mermaid-_r_2ue_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_2ue_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .rough-node .label,#chatgpt-mermaid-_r_2ue_ .node .label,#chatgpt-mermaid-_r_2ue_ .image-shape .label,#chatgpt-mermaid-_r_2ue_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_2ue_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_2ue_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ue_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ue_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_2ue_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_2ue_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ue_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ue_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_2ue_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_2ue_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_2ue_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_2ue_ .icon-shape,#chatgpt-mermaid-_r_2ue_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_2ue_ .icon-shape p,#chatgpt-mermaid-_r_2ue_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_2ue_ .icon-shape .label rect,#chatgpt-mermaid-_r_2ue_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_2ue_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_2ue_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_2ue_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_2ue_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_2ue_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_2ue_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_2ue_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_2ue_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ue_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_2ue_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_2ue_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_2ue_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_2ue_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_2ue_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_2ue_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .node rect,#chatgpt-mermaid-_r_2ue_ .node circle,#chatgpt-mermaid-_r_2ue_ .node ellipse,#chatgpt-mermaid-_r_2ue_ .node polygon,#chatgpt-mermaid-_r_2ue_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_2ue_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_2ue_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_2ue_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_2ue_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_2ue_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Update project schemaZod validationInferred Project typeData helpersFuture React componentsContent checks
  When a new project field becomes necessary, the schema can be updated and the corresponding inferred type will follow.

No any types or unnecessary type assertions were introduced. 8. Zod Validation System
All validation rules are centralized in:

src/lib/validations/index.ts
8.1 Implemented schemas
Schema Purpose
profileSchema Validate profile information
aboutSchema Validate biography content
skillsSchema Validate skill classifications
experienceSchema Validate employment records
educationSchema Validate academic records
projectSchema Validate an individual project
projectsSchema Validate project collection and unique slugs
journeySchema Validate learning milestones
socialLinksSchema Validate social profile records
8.2 Validation behavior
Input Expected behavior
Valid professional email Accepted
Invalid professional email Rejected
Valid HTTP or HTTPS URL Accepted
Invalid project URL Rejected
Empty optional live URL Accepted
Empty image URL Accepted
Missing optional image Accepted
Supplied image without alt text Rejected
Empty education array Accepted
Empty project collection Accepted
Missing optional contribution list Accepted
Duplicate project slugs Rejected
Invalid project category Rejected
Invalid date format Rejected
Invalid calendar month Rejected
End date before start date Rejected
Unknown object properties Rejected
8.3 Project slug validation
Accepted examples
zap-shift
eventhive
coursenest
backend-nestjs
Rejected examples
Zap Shift
EventHive
course_nest
backend--nestjs
This ensures consistent future URLs such as:
/projects/zap-shift
/projects/eventhive
/projects/coursenest
The routes themselves remain deferred.
8.4 Helpful validation errors
A reusable validateContent() function is responsible for reporting validation errors.

It includes the JSON filename, array index where applicable, field name and validation message.

For example, an invalid project slug produces an error in this format:
projects.json.0.slug: Use lowercase words separated by single hyphens
The meaning is:
Part Meaning
projects.json File containing the problem
0 First project record
slug Invalid field
Remaining message Explanation of what needs correction
This makes it easier to locate content errors while maintaining the portfolio in VS Code.

Malformed JSON syntax is caught earlier by the JSON importer, before Zod validation runs. 9. Centralized Data Access Helpers
All data helpers are available through:

src/lib/data/index.ts

The eight files are imported and validated once when the module loads. The helpers then return the validated data.
9.1 Available helpers
Function Return value
getProfile() Professional profile
getAbout() About content
getSkills() Skill categories
getExperience() Employment records
getEducation() Education records
getProjects() All project records
getFeaturedProjects() Featured projects only
getProjectBySlug(slug) Matching project or undefined
getJourney() Complete journey content
getLearningMilestones() Learning milestone array
getSocialLinks() Professional social profiles
Total reusable data helpers: 11
9.2 Example — Accessing profile information
Future components can retrieve the validated profile using:
import { getProfile } from "@/lib/data";

const profile = getProfile();
The component can then access:
profile.name;
profile.title;
profile.tagline;
profile.email;
profile.location.country;
This approach is already used in the existing homepage and layout.
9.3 Example — Getting all projects
import { getProjects } from "@/lib/data";

const projects = getProjects();
Current result:
4 project records
9.4 Example — Getting featured projects
import { getFeaturedProjects } from "@/lib/data";

const featuredProjects = getFeaturedProjects();
Current tested result:
Project Included
Zap Shift Yes
EventHive Yes
CourseNest Yes
Backend-NestJS No
9.5 Example — Finding a project by slug
import { getProjectBySlug } from "@/lib/data";

const project = getProjectBySlug("eventhive");
This returns the EventHive project record.

An unknown slug returns undefined.
const project = getProjectBySlug("unknown-project");
Future dynamic routes can use this result to determine whether a project exists.
9.6 Example — Explicit TypeScript type usage
import { getProjectBySlug } from "@/lib/data";
import type { Project } from "@/types";

const project: Project | undefined =
getProjectBySlug("zap-shift");
The return type encourages developers to handle a missing project before accessing its properties. 10. Testing and Validation Report
10.1 New automated testing command
I added one npm command.
npm run test:content
This command compiles the content tests using the existing TypeScript installation and executes them through Node.js.

No additional testing framework was required.

The test implementation uses Node's built-in assertion utilities.
10.2 Required quality checks
All requested commands were executed successfully.
Command Actual result Status
npm run typecheck Type generation and strict TypeScript completed ✅ Passed
npm run lint No reported lint errors ✅ Passed
npm run format:check All matched files correctly formatted ✅ Passed
npm run test:content Four projects and three featured records verified ✅ Passed
npm run build Production compilation and static generation completed ✅ Passed
10.3 Additional content tests
Test Result
Import all eight JSON files ✅ Passed
Validate all eight documents using Zod ✅ Passed
Access profile information ✅ Passed
Access About information ✅ Passed
Access skill categories ✅ Passed
Access experience records ✅ Passed
Access education records ✅ Passed
Access social links ✅ Passed
Retrieve learning milestones ✅ Passed
Featured project filtering ✅ Passed
Look up all four projects by slug ✅ Passed
Unknown slug returns undefined ✅ Passed
Invalid email produces a field-specific error ✅ Passed
Invalid slug produces a field-specific error ✅ Passed
Duplicate project slug rejected ✅ Passed
Invalid URL rejected ✅ Passed
Invalid feature array rejected ✅ Passed
Invalid month rejected ✅ Passed
Reversed employment dates rejected ✅ Passed
Empty education array accepted ✅ Passed
Empty project array accepted ✅ Passed
Missing optional image accepted ✅ Passed
Missing optional contribution array accepted ✅ Passed
Empty optional live URL accepted ✅ Passed
10.4 Actual content test output

> portfolio@0.1.0 test:content
> tsc -p tests/tsconfig.json && node .next/content-tests/tests/content.js

Content checks passed 4 projects, 3 featured
10.5 Actual Prettier result
Checking formatting...
All matched files use Prettier code style!
10.6 Actual production build result
Next.js 16.5.3 (Turbopack)

Creating an optimized production build ...
Compiled successfully in 448ms

Running TypeScript ...
Finished TypeScript in 3.0s

Collecting page data using 4 workers ...
Generating static pages using 4 workers (3/3)

Route (app)
┌ ○ /
└ ○ /\_not-found

○ (Static) prerendered as static content
The reported compilation time comes from the final build in the existing development workspace and should not be treated as a performance benchmark.
10.7 Phase 2 regression testing
I started the production server and tested both existing page states.
npm start -- --hostname 127.0.0.1 -p 3148
Test Actual result Status
Homepage request HTTP 200 ✅ Passed
Homepage name Mirazul Islam ✅ Passed
Homepage title Aspiring Software Engineer ✅ Passed
Unknown route HTTP 404 ✅ Passed
Custom 404 content Return home ✅ Passed
The production server was stopped after verification.

The original Phase 2 application continues to function after the introduction of validated data helpers. 11. How to Apply Phase 3 on Windows and VS Code
Because Phase 2 is already initialized, you should apply this update inside the existing project.
Step 1 — Download the Phase 3 patch
Save the patch linked at the beginning of this report in your Windows Downloads folder.

The filename should be:
portfolio-phase3.patch
Step 2 — Open your existing project
Open VS Code and select your existing portfolio directory.

Open the integrated terminal using Ctrl + `.

Choose Command Prompt for the commands below.
Step 3 — Check your Git status
git status
If you have additional local changes, review and preserve them before applying the update.
Step 4 — Check patch compatibility
git apply --check "%USERPROFILE%\Downloads\portfolio-phase3.patch"
If no error appears, the patch is compatible with your existing files.

This check is especially important if your GitHub repository has received README or configuration updates since the original Phase 2 delivery.
Step 5 — Apply Phase 3
git apply "%USERPROFILE%\Downloads\portfolio-phase3.patch"
Step 6 — Verify the changed files
git status
You should see the new validation module, data module, types file, content tests and updated JSON files.
Step 7 — Check the application
Run the following commands individually:
npm run typecheck
npm run lint
npm run format:check
npm run test:content
npm run build
If your Phase 2 dependencies are already installed, you should not need to reinstall them.
Step 8 — Start development
npm run dev
Open http://localhost:3000.

You should still see the same minimal Phase 2 homepage.

This is intentional because Phase 3 changes the application's internal content architecture. 12. README Documentation
The existing README.md has been updated with a new section titled:
Phase 3 — JSON Architecture, TypeScript Types & Zod Validation
The documentation contains:

- Completed implementation summary.
- Updated folder structure.
- All eight JSON file descriptions.
- TypeScript type organization.
- Zod validation organization.
- Available helper functions.
- Example TypeScript usage.
- Content editing guidance.
- Validation requirements.
- Commands executed.
- Actual testing results.
- Known limitations.
- Recommended Git commit message.
- Updated development roadmap.
  The existing Windows installation instructions from Phase 2 have been preserved.

13. Remaining Issues and Limitations
    13.1 Information awaiting confirmation
    Information Current handling
    Education records Empty array
    Profile photograph Empty image fields
    Project screenshots Empty image fields
    Individual project contributions Empty arrays
    Zap Shift project origin Unconfirmed
    CourseNest project origin Unconfirmed
    Backend learning start date Empty
    Additional professional technologies Awaiting evidence
    Additional project records Deferred until detailed review
    Resume PDF Pending
    13.2 Technical limitations
    Item Current position
    GitHub synchronization Git certificate verification prevented remote access
    Link availability Zod checks URL format, not website availability
    Image file existence Deferred until real assets are supplied
    Project draft visibility No separate publication flag yet
    Windows execution Instructions prepared, tests executed in the development workspace
    npm proxy warning Existing workspace warning, no effect on completed checks
    Production deployment Deferred
    There are no unresolved TypeScript, ESLint, Prettier, content-test or production build failures in the implemented Phase 3 project.
14. Scope Compliance
    Feature Status
    JSON content architecture ✅ Implemented
    TypeScript types ✅ Implemented
    Zod schemas ✅ Implemented
    Data helpers ✅ Implemented
    Content validation tests ✅ Implemented
    README update ✅ Completed
    Existing homepage design Preserved
    Existing 404 page Preserved
    New homepage design Deferred
    Header and navigation Deferred
    Footer Deferred
    About and Skills UI Deferred
    Project cards Deferred
    Dynamic project pages Deferred
    Animations Deferred
    Theme toggle Deferred
    Contact form Deferred
    Email provider Deferred
    SEO implementation Deferred
    Vercel deployment Deferred
    Final ZIP Deferred
15. Recommended Git Commit
    After applying the patch and verifying the checks locally, use:
    git add .
    git commit -m "feat: add typed JSON content architecture and Zod validation"
    Recommended commit message
    feat: add typed JSON content architecture and Zod validation
    No commit or remote push has been performed on your behalf.
16. Updated Development Roadmap
    Phase Description Status
    01 Portfolio analysis and architecture ✅ Completed
    02 Project initialization and tooling ✅ Completed
    03 JSON architecture, TypeScript types and Zod validation ✅ Completed
    04 Design system and theme management ⏳ Awaiting approval
    05 Global layout and navigation Pending
    06 Homepage implementation Pending
    07 About, Skills, Experience and Journey Pending
    08 Projects and dynamic detail pages Pending
    09 Blog and Resume Pending
    10 Contact form and backend Pending
    11 SEO, accessibility and optimization Pending
    12 Final validation, preview, documentation and ZIP Pending
    Phase 3 — Final Verdict
    Evaluation Result
    Existing architecture preserved ✅
    Eight JSON documents validated ✅
    Nine reusable TypeScript types ✅
    Eleven data helpers ✅
    Four supported project records ✅
    Three featured projects ✅
    Professional and learning experience separated ✅
    Empty optional content supported ✅
    Automated validation tests ✅
    Production build ✅
    Phase 2 regression checks ✅
    README documentation ✅
    Incremental patch verification ✅
    Additional dependencies introduced None
    Phase 3 is complete.

The portfolio now has a reliable content foundation that future React components can consume through simple, typed data helpers.

Phase 4 will focus on the design system, typography, dark and light color themes, reusable UI foundations and image placeholders.

I will stop here and wait for your approval before starting Phase 4.
portfolio-phase3.patch
