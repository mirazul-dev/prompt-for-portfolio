Mirazul Islam — Personal Portfolio Website
Master Project Prompt
Act as a senior UI/UX designer, frontend architect, and full-stack developer. Help me build a complete, professional, modern personal portfolio website for Mirazul Islam.

This is a real portfolio project. Do not create a generic template. The website must represent my actual professional background, skills, projects, experience, and learning journey.

1. Main Objective
   Build a production-ready personal portfolio website that:

- Presents my professional identity.
- Showcases my real projects and experience.
- Demonstrates my frontend and growing backend skills.
- Helps recruiters, clients, and developers understand my work.
- Provides access to my resume, GitHub, LinkedIn, Upwork, and contact information.
- Can be downloaded as a complete ZIP and run locally in VS Code.
- Can be deployed to Vercel.

2. Professional Information
   Name: Mirazul Islam

Professional title: Aspiring Software Engineer

Tagline: Building modern web applications and growing as a software engineer.

Professional email:

Location: Bangladesh. Only display a more specific location if approved.

Professional experience:

- Company: WebAppick
- Position: Software Developer (Front-End)
- Duration: September 2024 – August 2025
- Responsibilities: Building responsive React interfaces, reusable components, REST API integration, UI improvements, and maintaining frontend consistency.
  Professional profiles:
- GitHub:
- LinkedIn:
- Upwork:
  Use these details as the current portfolio profile. Do not silently replace them with conflicting older resume details.

3. Technical Stack
   Preferred stack:

- Next.js with App Router
- TypeScript
- Tailwind CSS
- shadcn/ui where useful
- Framer Motion or Motion for subtle animations
- Lucide React icons
  Use stable, compatible package versions at implementation time.

The architecture should be clean, reusable, maintainable, and beginner-friendly. 4. JSON-Based Content Architecture — Mandatory
All portfolio content must be maintained in separate JSON files.

Do not hardcode personal information, project descriptions, skills, experience, navigation items, social links, or article content inside UI components.

Suggested structure:

src/
app/
components/
sections/
data/
profile.json
about.json
skills.json
experience.json
education.json
projects.json
journey.json
blog.json
social-links.json
navigation.json
seo.json
contact.json
lib/
types/

Create additional JSON files when genuinely necessary.

Requirements:

- Components must read content from JSON.
- Use TypeScript types for JSON data.
- Repeated content must render through reusable components.
- Project cards must be generated dynamically.
- Project detail pages must use project data.
- Adding a new project should not require rewriting UI components.
- Keep empty optional fields valid.
- Validate important content structures where useful.

5. Design Direction
   Create a premium, modern developer portfolio.

Visual preferences:

- Dark mode as the default theme.
- A working light mode switch.
- Cyan/blue accent colors.
- Clean typography.
- Balanced whitespace.
- Modern cards and subtle borders.
- Professional gradients used carefully.
- Smooth but restrained animations.
- Excellent mobile, tablet, and desktop layouts.
  Avoid:
- Excessive animations.
- Unnecessary glowing effects.
- Overcrowded layouts.
- Fake statistics.
- Fake testimonials.
- Invented achievements.
- Generic AI-generated marketing language.

6. Images and Project Screenshots
   I will provide my actual images and project screenshots later.

For now:

- Keep all image URLs empty in JSON.
- Build attractive image placeholders.
- Make image sections easy to populate later.
- Never generate fake project screenshots.
- Never present an illustration as a real product screenshot.
- Use appropriate fallback UI when an image is missing.

7. Website Pages
   Plan and implement:
1. Home
1. About
1. Skills
1. Projects
1. Individual Project Details
1. Experience
1. Learning Journey
1. Blog / Articles
1. Resume
1. Contact
1. Custom 404 page
   Use appropriate navigation and page structure. Keep the user experience consistent across pages.
1. Project Information Rules
   Use only project information that is supported by my supplied information, repositories, READMEs, or other verified sources.

Never invent:

- Project features
- Technology stacks
- User counts
- Performance statistics
- Business results
- My personal contributions
  If information is missing, leave it empty or mark it as requiring confirmation.

Keep professional employment separate from educational assignments and personal projects. 9. Functional Requirements
Implement:

- Responsive navigation.
- Dark/light theme toggle.
- Project category filters.
- Project detail pages.
- Working internal navigation.
- Working GitHub and live demo links.
- Resume download when a valid PDF is supplied.
- Contact form with validation and honest success/error feedback.
- Accessible keyboard navigation.
- SEO metadata.
- Open Graph metadata.
- Sitemap and robots configuration.
- Custom 404 page.
  Do not create fake form submissions. If a contact service or backend is required, clearly identify the configuration needed and use environment variables for secrets.

10. Code Quality

- Use meaningful component, function, and variable names.
- Use reusable components.
- Keep components reasonably small.
- Avoid unnecessary dependencies.
- Avoid duplicated code.
- Use TypeScript properly.
- Handle loading, empty, and error states.
- Follow accessibility best practices.
- Keep the project structure understandable for a developing programmer.

11. Development Rules
    Work phase by phase.

Before implementing a phase:

1. Explain its objective.
2. Review existing project decisions.
3. Identify required files.
4. Explain important technical choices.
   After implementing a phase:
5. Summarize completed work.
6. List created or modified files.
7. Explain how to test it.
8. Identify remaining issues.
9. Suggest an appropriate Git commit message.
   Do not skip phases or silently change the architecture.

Do not claim a feature is working unless it has actually been implemented and tested. 12. Final Delivery
The final project must include:

- Complete source code.
- All required JSON content files.
- TypeScript types.
- Package configuration and lockfile.
- README.md.
- .env.example if needed.
- Local setup instructions for Windows and VS Code.
- Vercel deployment instructions.
- Complete downloadable ZIP.
  Before final delivery, run the available checks and fix build errors.

Provide a preview using the available preview capability. If a hosted live preview requires an external deployment or account access, explain what I need to do rather than claiming it is already live. 13. Important Working Principle
My portfolio must be truthful, professional, fast, accessible, and easy to maintain.

Prioritize real information over impressive but unsupported claims.

Start with Phase 1 only. Do not immediately generate the entire website. First analyze the available information and propose the final content architecture and project structure. Wait for approval before moving to Phase 2.
Mirazul Islam — Personal Portfolio Website
Phase 1 — Project Analysis, Planning & Architecture
Status: Planning in progress
Current scope: Information analysis, content architecture, technical architecture, design direction and development roadmap.
Implementation: Not started.

We will develop this portfolio as a real software engineering project, with a maintainable codebase, a structured content management system using JSON, and a clear development process.

Your portfolio should communicate three things immediately to a visitor:

1. Who you are as a developer.
2. What you have already built and worked on.
3. How you are progressing toward becoming a software engineer.
4. Professional Profile Analysis
   Based on your supplied information, the following will be the authoritative professional profile for this project.
   1.1 Personal information
   Field Confirmed information
   Full name Mirazul Islam
   Professional title Aspiring Software Engineer
   Tagline Building modern web applications and growing as a software engineer.
   Email mirazul.dev@gmail.com
   Location Bangladesh
   Primary professional background Frontend Development
   Current development direction Software Engineering and Backend Development
   1.2 Professional experience
   Field Information
   Company WebAppick
   Position Software Developer (Front-End)
   Start date September 2024
   End date August 2025
   Employment status Previous employment
   Employment type Awaiting confirmation
   Work arrangement Awaiting confirmation
   Confirmed responsibilities

- Developing responsive user interfaces using React.
- Building reusable frontend components.
- Integrating REST APIs.
- Implementing user interface improvements.
- Maintaining frontend consistency.
  We will preserve the official job title and employment dates exactly as supplied.
  1.3 Professional profiles
  Platform Profile
  GitHub github.com/mirazul-dev
  LinkedIn linkedin.com/in/mirazul-dev
  Upwork upwork.com/freelancers/mirazul
  Email mirazul.dev@gmail.com
  These are user-supplied URLs. Their availability and public contents have not yet been independently verified.

2. Content Availability Assessment
   Before designing the website, we need to distinguish confirmed information from content that still needs to be collected.
   Content Status Planned handling
   Personal information 🟢 Confirmed Ready to use
   Professional title 🟢 Confirmed Ready to use
   Tagline 🟢 Confirmed Ready to use
   Professional experience 🟢 Confirmed Ready to use
   Social profile URLs 🟢 Supplied Verify during development
   React experience 🟢 Confirmed Include in skills
   REST API integration 🟢 Confirmed Include in skills
   Responsive UI development 🟢 Confirmed Include in skills
   Complete technical skill list 🟡 Partial Collect and verify
   Backend technologies 🟡 Partial Confirm specific technologies
   About me biography 🟡 Partial Draft from confirmed information
   Personal projects ⚪ Pending Review repositories and READMEs
   Educational projects ⚪ Pending Identify and classify separately
   Professional projects ⚪ Pending Confirm attribution and permission
   Education ⚪ Pending Await supplied details
   Learning journey 🟡 Partial Confirm milestones
   Certifications ⚪ Pending Include if supplied
   Profile photograph ⚪ Pending Designed placeholder
   Project screenshots ⚪ Pending Designed placeholders
   Resume PDF ⚪ Pending Conditional download
   Blog articles ⚪ Pending Honest empty state
   Contact service credentials ⚪ Pending Configure through environment variables
   Production domain ⚪ Pending Configure before deployment
   Important content decision
   The technology stack used to build this portfolio will remain separate from your professional skill inventory.

For example, using Next.js, TypeScript or Tailwind CSS to develop this website does not automatically establish that you used those technologies professionally at WebAppick.

We will only add those claims when supported by evidence or your confirmation. 3. Portfolio Positioning Strategy
Your portfolio has an opportunity to present a genuine professional development story.

You already have frontend industry experience and are expanding your technical capabilities toward broader software engineering.

The proposed positioning is:
A developer with professional frontend experience, building modern web applications and expanding into backend development and software engineering.

3.1 Target audiences
Audience What they want to know Relevant sections
Recruiters Experience, technical capabilities and qualifications Experience, Skills, Resume
Engineering managers Code quality, architecture and problem-solving Projects, GitHub, Project Details
Potential clients Relevant work and ability to deliver Projects, Experience, Contact
Other developers Technical interests and learning progress GitHub, Blog, Learning Journey
Professional connections Background and ways to connect About, LinkedIn, Contact
3.2 Content priority
The website should prioritize information in the following order.

1. Professional identity.
2. Selected projects.
3. Professional experience.
4. Technical skills.
5. Personal background and learning journey.
6. Resume and contact information.
   The strongest evidence of your capabilities should be accessible within the first few interactions.
7. Recommended Technical Architecture
   4.1 Technology stack
   I recommend keeping your preferred technology stack with a few supporting tools.
   Technology Purpose Decision
   Next.js Application framework App Router
   React Component-based UI Included through Next.js
   TypeScript Type safety Strict mode
   Tailwind CSS Styling and responsive layouts Primary styling system
   shadcn/ui Accessible UI foundations Selective components
   Motion for React Subtle animations Limited client-side usage
   Lucide React Interface icons Consistent icon system
   next-themes Theme management Dark default and light option
   Zod Content and form validation Validate important structures
   Resend Contact email delivery Proposed provider
   ESLint Code quality Required
   Prettier Code formatting Recommended
   npm Package management package-lock.json
   Git and GitHub Version control Phase-based commits
   Vercel Production deployment Recommended hosting
   Exact versions will be checked against official documentation and compatibility requirements during Phase 2. The selected versions will be recorded in the lockfile.
   4.2 Architecture principles

- Server Components by default.
- Client Components only where interactive behavior is required.
- Static generation for portfolio content wherever practical.
- JSON as the central content source.
- A typed data access layer between JSON and UI components.
- Server-side handling of contact form submissions.
- Centralized styling through design tokens.
- Minimal third-party dependencies.
- No database requirement for the initial portfolio.
- No CMS requirement for the initial portfolio.
  4.3 Application architecture
  #chatgpt-mermaid-_r_n6_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_n6_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_n6_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_n6_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_n6_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_n6_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_n6_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_n6_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_n6_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_n6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_n6_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_n6_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_n6_ p{margin:0;}#chatgpt-mermaid-_r_n6_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_n6_ .label text,#chatgpt-mermaid-_r_n6_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .node rect,#chatgpt-mermaid-_r_n6_ .node circle,#chatgpt-mermaid-_r_n6_ .node ellipse,#chatgpt-mermaid-_r_n6_ .node polygon,#chatgpt-mermaid-_r_n6_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .rough-node .label text,#chatgpt-mermaid-_r_n6_ .node .label text,#chatgpt-mermaid-_r_n6_ .image-shape .label,#chatgpt-mermaid-_r_n6_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_n6_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .rough-node .label,#chatgpt-mermaid-_r_n6_ .node .label,#chatgpt-mermaid-_r_n6_ .image-shape .label,#chatgpt-mermaid-_r_n6_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_n6_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_n6_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_n6_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_n6_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_n6_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_n6_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_n6_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_n6_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_n6_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_n6_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_n6_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_n6_ .icon-shape,#chatgpt-mermaid-_r_n6_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_n6_ .icon-shape p,#chatgpt-mermaid-_r_n6_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_n6_ .icon-shape .label rect,#chatgpt-mermaid-_r_n6_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_n6_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_n6_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_n6_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_n6_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_n6_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_n6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_n6_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_n6_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_n6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_n6_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_n6_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_n6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_n6_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_n6_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_n6_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_n6_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_n6_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_n6_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_n6_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .node rect,#chatgpt-mermaid-_r_n6_ .node circle,#chatgpt-mermaid-_r_n6_ .node ellipse,#chatgpt-mermaid-_r_n6_ .node polygon,#chatgpt-mermaid-_r_n6_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_n6_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_n6_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_n6_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_n6_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_n6_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}JSON content filesContent validationTyped data access layerNext.js App RouterServer ComponentsInteractive Client ComponentsPortfolio pagesContact APIServer-side validationEmail delivery service
  This architecture keeps personal content, visual presentation and backend functionality independently maintainable.

5. Final Website Sitemap
   I recommend a multi-page portfolio with a comprehensive homepage.

The homepage will provide a concise overview, while dedicated pages will contain detailed information.
#chatgpt-mermaid-_r_nd_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_nd_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_nd_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_nd_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_nd_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_nd_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_nd_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_nd_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_nd_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_nd_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_nd_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_nd_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_nd_ p{margin:0;}#chatgpt-mermaid-_r_nd_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_nd_ .label text,#chatgpt-mermaid-_r_nd_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .node rect,#chatgpt-mermaid-_r_nd_ .node circle,#chatgpt-mermaid-_r_nd_ .node ellipse,#chatgpt-mermaid-_r_nd_ .node polygon,#chatgpt-mermaid-_r_nd_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .rough-node .label text,#chatgpt-mermaid-_r_nd_ .node .label text,#chatgpt-mermaid-_r_nd_ .image-shape .label,#chatgpt-mermaid-_r_nd_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_nd_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .rough-node .label,#chatgpt-mermaid-_r_nd_ .node .label,#chatgpt-mermaid-_r_nd_ .image-shape .label,#chatgpt-mermaid-_r_nd_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_nd_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_nd_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_nd_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_nd_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_nd_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_nd_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_nd_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_nd_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_nd_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_nd_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_nd_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_nd_ .icon-shape,#chatgpt-mermaid-_r_nd_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_nd_ .icon-shape p,#chatgpt-mermaid-_r_nd_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_nd_ .icon-shape .label rect,#chatgpt-mermaid-_r_nd_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_nd_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_nd_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_nd_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_nd_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_nd_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_nd_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_nd_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_nd_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_nd_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_nd_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_nd_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_nd_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_nd_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_nd_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_nd_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_nd_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_nd_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_nd_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_nd_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .node rect,#chatgpt-mermaid-_r_nd_ .node circle,#chatgpt-mermaid-_r_nd_ .node ellipse,#chatgpt-mermaid-_r_nd_ .node polygon,#chatgpt-mermaid-_r_nd_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_nd_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_nd_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_nd_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_nd_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_nd_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}HomeAboutSkillsProjectsExperienceLearning JourneyBlogResumeContactProject DetailsArticle Details
5.1 Proposed routes
Page URL Rendering
Home / Static
About /about Static
Skills /skills Static
Projects /projects Static with interactive filters
Project Details /projects/[slug] Generated from JSON
Experience /experience Static
Learning Journey /journey Static
Blog /blog Static
Article Details /blog/[slug] Generated from JSON
Resume /resume Static
Contact /contact Static with interactive form
Custom 404 Unmatched routes Custom error page
Contact API /api/contact Server-side POST endpoint
Sitemap /sitemap.xml Generated
Robots /robots.txt Generated
Additional page recommendation
I have included individual article detail pages because the blog will eventually need a dedicated reading experience.

This addition uses the same JSON-driven architecture as project detail pages. 6. Navigation Strategy
Displaying every page as a separate desktop navigation item would make the header crowded.

I recommend the following navigation hierarchy.
Desktop navigation
Position Content
Left Custom MI monogram and Mirazul Islam
Center Home, About, Projects, Experience
More dropdown Skills, Learning Journey, Blog
Right Theme toggle, Resume, Contact
The Contact button will use the primary accent color.
Mobile navigation

- Compact brand identity.
- Theme switch.
- Accessible hamburger menu.
- Expandable navigation drawer.
- All primary and secondary pages.
- Resume button.
- Social profile links.
- Keyboard support and focus management.
  Footer navigation
  The footer will provide access to every main page, professional profile and contact method.

Navigation labels, destinations, ordering and visibility will come from navigation.json. 7. Proposed Homepage Structure
The homepage will be the primary introduction to Mirazul Islam.
Section 01 — Header

- Custom text-based MI monogram.
- Navigation.
- Theme switch.
- Resume access.
- Contact action.
  A restrained sticky header can provide consistent navigation during scrolling.
  Section 02 — Hero
  Proposed content
  Hello, I'm
  Mirazul Islam
  Aspiring Software Engineer
  Building modern web applications and growing as a software engineer.

Previously worked as a Software Developer (Front-End) at WebAppick, building responsive React interfaces, reusable components and REST API integrations.

Primary CTA: View Projects
Secondary CTA: View Resume

Social links: GitHub · LinkedIn · Upwork · Email

Location: Bangladesh
Visual composition

- Left side contains the professional introduction.
- Right side contains a designed profile image area.
- A subtle geometric background adds visual depth.
- The profile placeholder uses the initials MI until a photograph is supplied.
  We will avoid claiming that you are currently available for work unless you confirm your availability.
  Section 03 — About Preview
  A short introduction covering:
- Your professional background.
- Your experience at WebAppick.
- Your interest in frontend development.
- Your growing interest in backend development.
- Your software engineering goals.
  CTA: More About Me
  Section 04 — Featured Projects
  A responsive grid generated from projects.json.

Each card can contain:

- Project image or placeholder.
- Project name.
- Project category.
- Short description.
- Verified technologies.
- GitHub link.
- Live demo link.
- Project detail link.
  The section will display only verified, published projects marked as featured.

If no projects are ready, the homepage section can remain hidden until content becomes available.
Section 05 — Professional Experience
A concise timeline featuring your employment at WebAppick.

WebAppick
Software Developer (Front-End)
September 2024 – August 2025

The experience preview will be generated from the same JSON data used on the Experience and Resume pages.
Section 06 — Technical Skills
Organized skill groups with clear labels.

Proposed categories include:

- Programming Languages
- Frontend Development
- Backend Development
- Databases
- Tools and Platforms
- Software Engineering Practices
- Currently Learning
  Only populated categories will appear.

We will avoid unsupported proficiency percentages, progress bars and arbitrary expertise ratings.
Section 07 — Learning Journey
A chronological preview of your professional and technical development.

Potential content includes:

- First programming experiences.
- Educational milestones.
- Frontend development.
- Professional employment.
- Backend learning.
- Current engineering goals.
  Only confirmed milestones will be published.
  Section 08 — Latest Articles
  A preview of published technical articles.

The section will appear automatically when articles are available.
Section 09 — Contact CTA
Let's Connect
A concise invitation to discuss professional opportunities, potential projects or software development.

- Email.
- Contact page.
- LinkedIn.
- Upwork.
  Section 10 — Footer
- Professional identity.
- Quick navigation.
- Social profiles.
- Copyright information.
- Back-to-top action.

8. Dedicated Page Content Architecture
   Page Proposed sections
   About Introduction, personal story, professional background, development interests, education, current goals
   Skills Categorized skills, professional usage, personal project usage, currently learning
   Projects Category filters, project grid, empty states
   Project Details Overview, screenshots, problem, solution, features, technology stack, contribution, challenges, learning outcomes, external links
   Experience Employment timeline, responsibilities, verified technologies, approved professional work
   Learning Journey Chronological milestones, learning interests, current focus, future goals
   Blog Published articles, categories, article previews
   Article Details Title, publishing date, content, code examples, related articles
   Resume Professional summary, experience, education, skills, projects, downloadable PDF when supplied
   Contact Contact form, email, professional profiles, location
   404 Helpful error message, home link, projects link
   Every optional section will support missing content gracefully.
9. JSON-Based Content Architecture
   This will be one of the most important parts of the project.

The goal is to make future portfolio updates possible without editing React components.
9.1 Recommended content files
All content files will reside under src/data/.
File Responsibility
profile.json Name, title, tagline, email, location and profile image
about.json Biography, introduction, interests and goals
skills.json Skill categories, individual skills and learning status
experience.json Professional employment history
education.json Academic qualifications
projects.json Complete project information
project-categories.json Project filter definitions
journey.json Learning milestones
blog.json Articles and structured article content
social-links.json GitHub, LinkedIn and Upwork
navigation.json Header, mobile and footer navigation
resume.json Resume configuration and PDF availability
contact.json Contact page copy, labels and feedback messages
seo.json Metadata, page titles and descriptions
home.json Homepage content, section configuration and CTA labels
pages.json Dedicated page titles and introductory copy
ui.json Shared interface text, accessibility labels and empty states
site.json Global website configuration
This produces 18 initial JSON files with distinct responsibilities.
9.2 Single source of truth
Personal information will be stored once and reused wherever needed.

For example:
Information Authoritative file Used by
Full name profile.json Header, Hero, About, Resume, Footer, SEO
Email profile.json Contact, Footer, Resume
Work history experience.json Home, Experience, Resume
Projects projects.json Home, Projects, Details, Resume
Technical skills skills.json Home, Skills, Resume
Professional profiles social-links.json Hero, Contact, Footer
Education education.json About, Resume
Navigation navigation.json Header, Mobile Menu, Footer
This prevents inconsistent information appearing across pages. 10. Proposed JSON Data Structures
The following examples describe the proposed architecture. These are planning examples, and no source files have been created yet.
10.1 profile.json
{
"name": "Mirazul Islam",
"initials": "MI",
"title": "Aspiring Software Engineer",
"tagline": "Building modern web applications and growing as a software engineer.",
"email": "mirazul.dev@gmail.com",
"location": {
"country": "Bangladesh",
"city": ""
},
"image": {
"src": "",
"alt": ""
},
"availability": {
"status": null,
"message": "",
"visible": false
}
}
The city and availability will remain undisclosed until approved.
10.2 experience.json
[
{
"id": "webappick-2024",
"company": "WebAppick",
"position": "Software Developer (Front-End)",
"employmentType": "",
"workArrangement": "",
"startDate": "2024-09",
"endDate": "2025-08",
"current": false,
"location": "",
"companyUrl": "",
"logo": "",
"responsibilities": [
"Built responsive user interfaces using React.",
"Developed reusable frontend components.",
"Integrated REST APIs into frontend applications.",
"Implemented user interface improvements.",
"Maintained frontend consistency."
],
"skillIds": [
"react",
"responsive-ui",
"rest-api-integration"
],
"achievements": [],
"relatedProjectIds": [],
"published": true
}
]
Dates will use a consistent machine-readable format. A shared date formatting utility will convert them into readable text.
10.3 social-links.json
[
{
"id": "github",
"label": "GitHub",
"url": "https://github.com/mirazul-dev",
"icon": "github",
"visible": true,
"order": 1
},
{
"id": "linkedin",
"label": "LinkedIn",
"url": "https://linkedin.com/in/mirazul-dev/",
"icon": "linkedin",
"visible": true,
"order": 2
},
{
"id": "upwork",
"label": "Upwork",
"url": "https://upwork.com/freelancers/mirazul",
"icon": "upwork",
"visible": true,
"order": 3
}
]
An icon registry will map these identifiers to appropriate accessible icons.
10.4 skills.json
{
"categories": [
{
"id": "frontend",
"name": "Frontend Development",
"order": 1,
"skills": [
{
"id": "react",
"name": "React",
"icon": "react",
"usage": ["professional"],
"featured": true,
"published": true
},
{
"id": "responsive-ui",
"name": "Responsive UI Development",
"icon": "layout",
"usage": ["professional"],
"featured": true,
"published": true
}
]
},
{
"id": "api-integration",
"name": "API Integration",
"order": 2,
"skills": [
{
"id": "rest-api-integration",
"name": "REST API Integration",
"icon": "network",
"usage": ["professional"],
"featured": true,
"published": true
}
]
}
]
}
Proposed skill usage classifications
Value Meaning
professional Used in confirmed professional work
personal Used in a personal project
academic Used in an educational assignment
learning Currently being studied
A skill may belong to more than one classification.
10.5 projects.json
The initial production content will be an empty array until actual projects are reviewed.
[]
Each future project will follow the proposed structure below.
{
"id": "",
"slug": "",
"title": "",
"categoryId": "",
"summary": "",
"overview": "",
"problem": "",
"solution": "",
"features": [],
"skillIds": [],
"role": "",
"contributions": [],
"challenges": [],
"learnings": [],
"startDate": "",
"endDate": "",
"coverImage": {
"src": "",
"alt": ""
},
"screenshots": [],
"links": {
"github": "",
"live": "",
"frontend": "",
"backend": ""
},
"featured": false,
"published": false,
"order": 0
}
This is a schema illustration only. An empty project record will never be rendered as a real project.
Project category strategy
Category Purpose
All Display all published projects
Personal Independently developed projects
Academic Courses and educational assignments
Professional Approved and attributable professional work
Open Source Verified open-source contributions
Empty categories will be hidden automatically.
Adding a future project
The normal workflow will be:

1. Add a project entry to projects.json.
2. Reference existing skill and category identifiers.
3. Add approved screenshots to the public assets folder.
4. Set published to true.
5. Rebuild and deploy.
   The system will automatically support:

- Project cards.
- Project filters.
- Individual project detail routes.
- Featured projects.
- Project-specific metadata.
- Sitemap entries.
  No project-specific React component will be required.
  10.6 education.json
  []
  Future entries will support:
- Institution.
- Degree.
- Field of study.
- Start and end dates.
- Academic status.
- Optional results.
- Relevant coursework.
- Optional institution URL.
  10.7 journey.json
  {
  "milestones": [],
  "currentFocus": [
  "Backend development",
  "Software engineering"
  ],
  "futureGoals": []
  }
  Confirmed professional milestones may reference employment entries instead of duplicating the employment history.
  10.8 blog.json
  {
  "categories": [],
  "articles": []
  }
  Future articles will use structured JSON content blocks.

Supported block types can include:

- Heading.
- Paragraph.
- Bulleted list.
- Numbered list.
- Code snippet.
- Image.
- Quote.
- External link.
- Callout.
  This keeps article content within the required JSON architecture and avoids rendering unrestricted HTML.
  10.9 resume.json
  {
  "pageTitle": "Resume",
  "download": {
  "enabled": false,
  "filePath": "",
  "fileName": "",
  "lastUpdated": ""
  },
  "sections": [
  "summary",
  "experience",
  "skills",
  "projects",
  "education"
  ]
  }
  The resume page will remain useful even when a PDF is unavailable.

A download button will appear only when the configured PDF exists and passes the relevant file checks. 11. Proposed Final Project Structure
The following is the recommended target repository structure.
mirazul-portfolio/
│
├── public/
│ ├── images/
│ │ ├── profile/
│ │ ├── projects/
│ │ ├── companies/
│ │ └── blog/
│ ├── documents/
│ └── icons/
│
├── src/
│ ├── app/
│ │ ├── layout.tsx
│ │ ├── page.tsx
│ │ ├── globals.css
│ │ ├── loading.tsx
│ │ ├── error.tsx
│ │ ├── not-found.tsx
│ │ ├── sitemap.ts
│ │ ├── robots.ts
│ │ ├── icon.svg
│ │ │
│ │ ├── about/
│ │ │ └── page.tsx
│ │ ├── skills/
│ │ │ └── page.tsx
│ │ ├── experience/
│ │ │ └── page.tsx
│ │ ├── journey/
│ │ │ └── page.tsx
│ │ ├── resume/
│ │ │ └── page.tsx
│ │ ├── contact/
│ │ │ └── page.tsx
│ │ │
│ │ ├── projects/
│ │ │ ├── page.tsx
│ │ │ └── [slug]/
│ │ │ └── page.tsx
│ │ │
│ │ ├── blog/
│ │ │ ├── page.tsx
│ │ │ └── [slug]/
│ │ │ └── page.tsx
│ │ │
│ │ └── api/
│ │ └── contact/
│ │ └── route.ts
│ │
│ ├── components/
│ │ ├── ui/
│ │ │ ├── button.tsx
│ │ │ ├── card.tsx
│ │ │ ├── badge.tsx
│ │ │ ├── input.tsx
│ │ │ ├── textarea.tsx
│ │ │ ├── label.tsx
│ │ │ ├── sheet.tsx
│ │ │ └── dropdown-menu.tsx
│ │ │
│ │ ├── layout/
│ │ │ ├── header.tsx
│ │ │ ├── footer.tsx
│ │ │ ├── desktop-navigation.tsx
│ │ │ ├── mobile-navigation.tsx
│ │ │ └── skip-link.tsx
│ │ │
│ │ ├── shared/
│ │ │ ├── container.tsx
│ │ │ ├── section-heading.tsx
│ │ │ ├── page-heading.tsx
│ │ │ ├── social-links.tsx
│ │ │ ├── theme-toggle.tsx
│ │ │ ├── image-fallback.tsx
│ │ │ ├── empty-state.tsx
│ │ │ ├── icon-registry.tsx
│ │ │ └── reveal.tsx
│ │ │
│ │ ├── projects/
│ │ │ ├── project-card.tsx
│ │ │ ├── project-grid.tsx
│ │ │ ├── project-filters.tsx
│ │ │ ├── project-gallery.tsx
│ │ │ └── project-links.tsx
│ │ │
│ │ ├── skills/
│ │ │ ├── skill-card.tsx
│ │ │ └── skill-group.tsx
│ │ │
│ │ ├── experience/
│ │ │ └── experience-timeline.tsx
│ │ │
│ │ ├── journey/
│ │ │ └── journey-timeline.tsx
│ │ │
│ │ ├── blog/
│ │ │ ├── article-card.tsx
│ │ │ └── article-content.tsx
│ │ │
│ │ ├── resume/
│ │ │ └── resume-download.tsx
│ │ │
│ │ └── contact/
│ │ ├── contact-form.tsx
│ │ └── contact-information.tsx
│ │
│ ├── sections/
│ │ └── home/
│ │ ├── hero-section.tsx
│ │ ├── about-section.tsx
│ │ ├── featured-projects.tsx
│ │ ├── experience-section.tsx
│ │ ├── skills-section.tsx
│ │ ├── journey-section.tsx
│ │ ├── articles-section.tsx
│ │ └── contact-section.tsx
│ │
│ ├── data/
│ │ ├── profile.json
│ │ ├── about.json
│ │ ├── skills.json
│ │ ├── experience.json
│ │ ├── education.json
│ │ ├── projects.json
│ │ ├── project-categories.json
│ │ ├── journey.json
│ │ ├── blog.json
│ │ ├── social-links.json
│ │ ├── navigation.json
│ │ ├── resume.json
│ │ ├── contact.json
│ │ ├── seo.json
│ │ ├── home.json
│ │ ├── pages.json
│ │ ├── ui.json
│ │ └── site.json
│ │
│ ├── lib/
│ │ ├── content/
│ │ │ ├── profile.ts
│ │ │ ├── projects.ts
│ │ │ ├── skills.ts
│ │ │ ├── experience.ts
│ │ │ ├── articles.ts
│ │ │ └── site.ts
│ │ ├── validation/
│ │ │ ├── content.ts
│ │ │ └── contact.ts
│ │ ├── email.ts
│ │ ├── metadata.ts
│ │ ├── format-date.ts
│ │ └── utils.ts
│ │
│ ├── types/
│ │ ├── content.ts
│ │ ├── project.ts
│ │ ├── article.ts
│ │ └── contact.ts
│ │
│ └── providers/
│ └── theme-provider.tsx
│
├── scripts/
│ └── validate-content.ts
│
├── tests/
│ ├── content/
│ └── e2e/
│
├── .env.example
├── .gitignore
├── .prettierrc
├── components.json
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
The final file inventory may be refined as components are implemented. The separation of responsibilities will remain consistent with this architecture. 12. Component Design Principles
12.1 Separation of responsibilities
Directory Responsibility
app/ Routing, layouts, metadata and API endpoints
components/ui/ Low-level reusable interface elements
components/shared/ Portfolio-wide reusable components
components/projects/ Project-specific reusable components
sections/ Larger homepage compositions
data/ Editable portfolio content
lib/content/ Reading, filtering and transforming content
lib/validation/ Content and form validation
types/ Shared TypeScript types
providers/ Global client-side providers
public/ Images, icons and public documents
tests/ Automated validation and interaction tests
12.2 Example project data flow
#chatgpt-mermaid-_r_r7_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_r7_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_r7_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_r7_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_r7_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_r7_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_r7_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_r7_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_r7_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_r7_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_r7_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_r7_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_r7_ p{margin:0;}#chatgpt-mermaid-_r_r7_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_r7_ .label text,#chatgpt-mermaid-_r_r7_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .node rect,#chatgpt-mermaid-_r_r7_ .node circle,#chatgpt-mermaid-_r_r7_ .node ellipse,#chatgpt-mermaid-_r_r7_ .node polygon,#chatgpt-mermaid-_r_r7_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .rough-node .label text,#chatgpt-mermaid-_r_r7_ .node .label text,#chatgpt-mermaid-_r_r7_ .image-shape .label,#chatgpt-mermaid-_r_r7_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_r7_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .rough-node .label,#chatgpt-mermaid-_r_r7_ .node .label,#chatgpt-mermaid-_r_r7_ .image-shape .label,#chatgpt-mermaid-_r_r7_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_r7_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_r7_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_r7_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_r7_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_r7_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_r7_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_r7_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_r7_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_r7_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_r7_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_r7_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_r7_ .icon-shape,#chatgpt-mermaid-_r_r7_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_r7_ .icon-shape p,#chatgpt-mermaid-_r_r7_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_r7_ .icon-shape .label rect,#chatgpt-mermaid-_r_r7_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_r7_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_r7_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_r7_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_r7_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_r7_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_r7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_r7_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_r7_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_r7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_r7_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_r7_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_r7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_r7_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_r7_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_r7_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_r7_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_r7_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_r7_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_r7_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .node rect,#chatgpt-mermaid-_r_r7_ .node circle,#chatgpt-mermaid-_r_r7_ .node ellipse,#chatgpt-mermaid-_r_r7_ .node polygon,#chatgpt-mermaid-_r_r7_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_r7_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_r7_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_r7_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_r7_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_r7_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}projects.jsonProject schema validationProject data helpersFeatured projectsProject listingProject detail pagesResume projectsSitemap and metadata
The proposed project helpers will include functions such as:

- getPublishedProjects()
- getFeaturedProjects()
- getProjectBySlug()
- getProjectCategories()
- getProjectsByCategory()
  These functions will keep filtering and selection logic outside presentation components.

13. TypeScript and Content Validation Strategy
    TypeScript will use strict mode.

Important content structures will have validation schemas, with TypeScript types inferred from those schemas where practical. This reduces duplicated definitions.
13.1 Proposed core types
Type Purpose
Profile Personal information
SocialLink Professional profile link
NavigationItem Navigation configuration
Skill Individual skill
SkillCategory Group of technical skills
Experience Professional employment
Education Academic qualification
Project Complete project data
ProjectCategory Project classification
JourneyMilestone Learning milestone
Article Blog article
ArticleBlock Structured article content
ContactFormData Contact form input
SeoConfig Metadata configuration
ImageAsset Image URL and alternative text
13.2 Content validation rules
The content validation process should detect:

- Duplicate project identifiers.
- Duplicate project slugs.
- Invalid URL formats.
- Invalid dates.
- Missing required published content.
- Unknown skill identifiers.
- Unknown project categories.
- Invalid internal navigation destinations.
- Missing local image files when paths are supplied.
- Missing resume PDF when downloads are enabled.
- Invalid article content blocks.
- Missing alternative text for meaningful images.
  Empty optional fields will remain valid.

Draft content will be excluded from public rendering, generated routes and sitemaps. Sensitive or confidential material should never be committed to the repository, including unpublished JSON entries. 14. UI/UX Design Direction
Recommended design concept — Modern Engineering
The visual direction should communicate clarity, technical competence and professional maturity.

The design will combine a deep navy background, precise typography, understated cyan accents and structured content layouts.
14.1 Proposed dark theme palette
Token Color Usage
Background #080D17 Main page background
Secondary background #0D1422 Alternating sections
Card background #111B2B Content cards
Elevated surface #162236 Dropdowns and interactive surfaces
Primary text #F1F5F9 Main headings
Secondary text #B6C2D2 Body copy
Muted text #94A3B8 Supporting information
Primary accent #22D3EE Cyan highlights
Secondary accent #3B82F6 Blue accents
Border #243247 Subtle separation
Success #34D399 Successful form feedback
Error #FB7185 Validation and errors
14.2 Proposed light theme palette
Token Color Usage
Background #F8FAFC Main background
Secondary background #F1F5F9 Alternating sections
Card background #FFFFFF Cards
Primary text #0F172A Main headings
Secondary text #334155 Body content
Muted text #475569 Supporting information
Primary accent #0E7490 Cyan interactions
Secondary accent #1D4ED8 Blue interactions
Border #E2E8F0 Separation
All color combinations will be checked for accessibility contrast during implementation.
14.3 Typography
I recommend a combination of two primary font families.
Font Usage
Space Grotesk Hero, headings, project titles and visual identity
Inter Paragraphs, navigation, buttons and interface text
System monospace Code snippets and technical labels
Fonts will be loaded efficiently and self-hosted where practical.
Proposed typography scale
Element Desktop Mobile
Hero name 72–88px 42–52px
Professional title 28–36px 22–28px
Page heading 48–60px 34–42px
Section heading 36–44px 28–34px
Card heading 22–26px 20–22px
Body copy 17–18px 16px
Supporting text 14–15px 14px
14.4 Layout system
Property Proposed value
Maximum content width 1200px
Desktop grid 12 columns
Tablet grid 8 columns
Mobile grid 4 columns
Desktop section spacing 96–128px
Tablet section spacing 72–96px
Mobile section spacing 56–72px
Card border radius 16–20px
Button border radius 10–12px
Base spacing unit 4px
14.5 Visual elements

- Thin, consistent card borders.
- Restrained cyan-to-blue gradients.
- Purposeful negative space.
- Subtle background grid patterns.
- Clean timeline connectors.
- Technology badges.
- Clear visual hierarchy.
- Consistent icon sizing.
- Visible interactive states.

15. Image Placeholder Strategy
    Since you will provide actual images later, the website needs a polished image-free state.
    Profile photograph placeholder
    The profile area will initially display:

- A custom MI monogram.
- A balanced portrait-shaped container.
- Subtle geometric patterns.
- Cyan and blue accents.
- An accessible fallback.
  Once you supply a photograph, updating the image path in profile.json will replace the placeholder.
  Project screenshot placeholder
  Each verified project without screenshots can display:
- A consistent 16:9 media container.
- A typographic treatment using the project name.
- A minimal category icon.
- A subtle patterned background.
- A clear screenshot-unavailable indication.
  The placeholder will visually distinguish itself from an actual product screenshot.
  Image behavior
  Situation Expected behavior
  Empty profile image URL Display MI placeholder
  Empty project image URL Display designed project placeholder
  Invalid image load Display fallback
  Valid image supplied Display optimized image
  No additional screenshots Hide gallery
  Empty company logo Display company initials or text
  Empty article image Use text-first article layout
  All image URL fields will initially remain empty, as requested.

16. Animation and Interaction Strategy
    Animations will support usability and content hierarchy.
    Interaction Proposed behavior
    Initial hero appearance Gentle fade and short upward movement
    Section entrance Subtle one-time reveal
    Project card hover Small elevation and border change
    Button hover Background and color transition
    Navigation hover Underline or accent change
    Theme switching Short color transition
    Mobile navigation Smooth drawer transition
    Project filtering Gentle content transition
    Timeline Restrained progressive reveal
    Animation boundaries

- No continuous floating objects.
- No distracting particle systems.
- No excessive neon glow.
- No forced typing animation.
- No custom cursor dependency.
- No scroll hijacking.
- No animation that blocks access to content.
- Respect prefers-reduced-motion.
  Most transitions should remain within approximately 150–350 milliseconds.

17. Contact Form Architecture
    I recommend implementing a real contact form through a Next.js Route Handler and an email delivery provider.

Resend is the proposed provider, subject to your approval and eventual account configuration.
17.1 Form fields
Field Required Validation
Name Yes 2–100 characters
Email Yes Valid email address
Subject Yes 3–150 characters
Message Yes 20–5,000 characters
Honeypot Hidden Basic spam detection
17.2 Submission flow
#chatgpt-mermaid-_r_sq_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_sq_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_sq_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_sq_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_sq_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_sq_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_sq_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_sq_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_sq_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_sq_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_sq_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_sq_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_sq_ p{margin:0;}#chatgpt-mermaid-_r_sq_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_sq_ .label text,#chatgpt-mermaid-_r_sq_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .node rect,#chatgpt-mermaid-_r_sq_ .node circle,#chatgpt-mermaid-_r_sq_ .node ellipse,#chatgpt-mermaid-_r_sq_ .node polygon,#chatgpt-mermaid-_r_sq_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .rough-node .label text,#chatgpt-mermaid-_r_sq_ .node .label text,#chatgpt-mermaid-_r_sq_ .image-shape .label,#chatgpt-mermaid-_r_sq_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_sq_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .rough-node .label,#chatgpt-mermaid-_r_sq_ .node .label,#chatgpt-mermaid-_r_sq_ .image-shape .label,#chatgpt-mermaid-_r_sq_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_sq_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_sq_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_sq_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_sq_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_sq_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_sq_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_sq_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_sq_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_sq_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_sq_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_sq_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_sq_ .icon-shape,#chatgpt-mermaid-_r_sq_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_sq_ .icon-shape p,#chatgpt-mermaid-_r_sq_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_sq_ .icon-shape .label rect,#chatgpt-mermaid-_r_sq_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_sq_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_sq_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_sq_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_sq_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_sq_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_sq_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_sq_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_sq_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_sq_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_sq_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_sq_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_sq_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_sq_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_sq_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_sq_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_sq_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_sq_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_sq_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_sq_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .node rect,#chatgpt-mermaid-_r_sq_ .node circle,#chatgpt-mermaid-_r_sq_ .node ellipse,#chatgpt-mermaid-_r_sq_ .node polygon,#chatgpt-mermaid-_r_sq_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_sq_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_sq_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_sq_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_sq_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_sq_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Visitor submits formClient validationValid input?Show field errorsPOST contact requestServer validation and spamchecksService configured?Show email alternativeRequest email deliveryProvider accepted request?Show submission confirmationShow honest error and retryoptionNoYesNoYesYesNo
17.3 Proposed environment configuration
NEXT_PUBLIC_SITE_URL=

RESEND_API_KEY=
CONTACT_FROM_EMAIL=
CONTACT_TO_EMAIL=
Additional environment variables may be needed for production rate limiting.
Important behavior
Until an email service is configured:

- The contact page will remain accessible.
- Your professional email will remain available.
- The form will clearly indicate its configuration status.
- No fake success message will appear.
- No API key will be exposed to the browser.
  A successful submission message will reflect provider acceptance. It will not claim that the message reached your inbox unless delivery has been independently confirmed.

18. SEO and Discoverability
    Proposed homepage title
    Mirazul Islam | Aspiring Software Engineer
    Proposed homepage description
    Explore Mirazul Islam’s professional frontend experience, React projects, technical skills and journey toward software engineering.

References to published projects in metadata will be adjusted according to the content actually available at launch.
SEO implementation plan

- Next.js Metadata API.
- Page-specific titles and descriptions.
- Dynamic project metadata.
- Dynamic article metadata.
- Canonical URLs.
- Open Graph metadata.
- Social sharing metadata.
- XML sitemap.
- Robots configuration.
- Semantic HTML.
- Structured Person data using confirmed information.
- Accessible heading hierarchy.
- Descriptive image alternative text.
- Custom favicon using the MI identity.
  Unpublished content, invalid routes and incomplete project records will be excluded from indexing.

19. Accessibility and Performance Requirements
    19.1 Accessibility
    Our target will be WCAG 2.2 Level AA.

Implementation will include:

- Keyboard-accessible navigation.
- Skip-to-content link.
- Visible focus indicators.
- Accessible mobile navigation.
- Proper form labels.
- Screen-reader-friendly validation messages.
- Correct button and link semantics.
- Accessible theme toggle.
- Reduced-motion support.
- Appropriate color contrast.
- Responsive text resizing.
- Semantic landmarks.
  19.2 Performance targets
  These are engineering targets for later testing.
  Metric Target
  Lighthouse Performance 90+
  Lighthouse Accessibility 95+
  Lighthouse Best Practices 95+
  Lighthouse SEO 95+
  Largest Contentful Paint ≤ 2.5 seconds
  Cumulative Layout Shift ≤ 0.1
  Interaction to Next Paint ≤ 200 milliseconds
  Actual results will depend on implementation, supplied assets, hosting and real usage. No performance result has been measured yet.
  19.3 Optimization approach
- Static rendering for content pages.
- Optimized image loading.
- Minimal client-side JavaScript.
- Efficient font loading.
- Selective use of animation libraries.
- Lazy loading where appropriate.
- Responsive image sizing.
- No unnecessary external requests.
- Avoid loading unpublished content into interactive components.

20. Responsive Design Strategy
    We will design mobile-first and verify layouts across representative viewport widths.
    Device Test width
    Small mobile 320px
    Standard mobile 375px
    Large mobile 430px
    Tablet 768px
    Small laptop 1024px
    Laptop 1280px
    Desktop 1440px
    Large desktop 1920px
    Expected responsive behavior
    Component Mobile Tablet Desktop
    Hero Stacked Adaptive Two columns
    Projects 1 column 2 columns 3 columns
    Skills 1–2 columns 2–3 columns 3–4 columns
    Experience Vertical Vertical Structured timeline
    Contact Stacked Adaptive Two columns
    Navigation Drawer Adaptive drawer Full navigation
    Footer Stacked Two columns Multiple columns
21. Development Roadmap
    We will complete the website in 12 controlled phases.

Each phase will have its own objective, implementation scope, testing procedure, remaining issues and suggested Git commit.
Phase Objective Status
01 Project analysis and architecture 🟡 Awaiting approval
02 Next.js project setup and development environment ⚪ Pending
03 JSON content architecture, TypeScript types and validation ⚪ Pending
04 Design system, typography and theme setup ⚪ Pending
05 Global layout, navigation and reusable components ⚪ Pending
06 Homepage design and implementation ⚪ Pending
07 About, Skills, Experience and Learning Journey ⚪ Pending
08 Repository review, project verification and project pages ⚪ Pending
09 Blog, article details and resume functionality ⚪ Pending
10 Contact form and backend integration ⚪ Pending
11 SEO, accessibility, responsive testing and optimization ⚪ Pending
12 Production validation, preview, documentation and ZIP delivery ⚪ Pending
Phase 2 — Project foundation
Planned work:

- Verify current stable package compatibility.
- Initialize Next.js App Router.
- Configure strict TypeScript.
- Configure Tailwind CSS.
- Configure ESLint and Prettier.
- Initialize shadcn/ui.
- Install required dependencies.
- Establish directory conventions.
- Configure import aliases.
- Generate the package lockfile.
- Run the initial development and production build checks.
  Phase 3 — Content engine
  Planned work:
- Create the JSON files.
- Define TypeScript types.
- Implement content validation.
- Implement typed content access helpers.
- Populate confirmed professional information.
- Configure empty optional content.
- Test missing fields, duplicate identifiers and invalid data.
  Phase 4 — Design system
  Planned work:
- Establish dark and light theme tokens.
- Configure typography.
- Build buttons, cards and badges.
- Create reusable containers.
- Create image placeholders.
- Implement theme persistence.
- Establish responsive layout rules.
  Phase 5 — Global layout
  Planned work:
- Header.
- Desktop navigation.
- Mobile drawer.
- Footer.
- Social links.
- Theme toggle.
- Accessibility foundations.
- Loading, error and 404 states.
  Phases 6–10 — Website development
  Implement all public pages, project review and contact functionality incrementally.
  Phase 11 — Quality assurance
  Planned checks:
- TypeScript validation.
- ESLint.
- Content validation.
- Production build.
- Navigation testing.
- Mobile and desktop browser testing.
- Keyboard interaction testing.
- Light and dark theme testing.
- Empty state testing.
- External link verification.
- Contact form success and failure testing where configured.
- SEO and accessibility review.
- Performance measurement where tooling permits.
  Phase 12 — Final delivery
  The final package will include:
- Complete project source code.
- JSON content files.
- TypeScript definitions.
- Configuration files.
- Package lockfile.
- Environment variable example.
- Windows setup instructions.
- VS Code instructions.
- Content editing guide.
- Project addition guide.
- Image replacement instructions.
- Resume replacement instructions.
- Contact service configuration guide.
- Vercel deployment guide.
- Available test results.
- Website preview.
- Downloadable ZIP.
  The ZIP will exclude node_modules, .next, private environment files and credentials.

22. Git Commit Strategy
    Each completed implementation phase will have a suggested meaningful commit message.
    Phase Suggested commit message
    01 docs: define portfolio requirements and architecture
    02 chore: initialize Next.js TypeScript portfolio
    03 feat: implement typed JSON content architecture
    04 feat: establish design system and theme support
    05 feat: implement responsive navigation and global layout
    06 feat: build portfolio homepage sections
    07 feat: add professional background and learning pages
    08 feat: implement verified projects and dynamic detail pages
    09 feat: add blog and resume functionality
    10 feat: integrate validated contact email service
    11 perf: improve accessibility SEO and responsive behavior
    12 docs: finalize portfolio setup and deployment documentation
23. Information Required in Future Phases
    You do not need to provide everything before we begin Phase 2.

We can establish the foundation while collecting remaining content throughout development.
Information Needed by
Complete technical skills Phase 7
Educational background Phase 7
Personal biography Phase 7
Learning milestones Phase 7
GitHub project selection Phase 8
Repository and README review Phase 8
Personal contribution details Phase 8
Professional project publication permission Phase 8
Project screenshots Phase 8 or later
Profile photograph Whenever available
Blog articles Phase 9 or later
Resume PDF Phase 9 or later
Contact service configuration Phase 10
Production domain Phase 11 or deployment
Missing images, articles and resume files will not prevent us from building the underlying website. 24. Phase 1 Completion Report
Completed

- [x] Analyzed the supplied professional information.
- [x] Established the authoritative professional profile.
- [x] Identified missing and unverified content.
- [x] Defined the portfolio positioning.
- [x] Proposed the technology stack.
- [x] Defined the website sitemap.
- [x] Proposed all page structures.
- [x] Established the JSON content architecture.
- [x] Designed the TypeScript and validation strategy.
- [x] Proposed the repository structure.
- [x] Defined the visual design direction.
- [x] Established the image placeholder strategy.
- [x] Planned contact form integration.
- [x] Planned accessibility and SEO requirements.
- [x] Established the development roadmap.
- [x] Defined the final delivery requirements.
      Files created or modified
      None. This phase is limited to analysis and architectural planning, as requested.
      How to review Phase 1
      Review the proposed:

1. Professional identity and positioning.
2. Website sitemap and navigation.
3. Homepage section order.
4. JSON content architecture.
5. Project directory structure.
6. Dark navy, cyan and blue visual direction.
7. Technology stack.
8. Development phases.
   Remaining issues

- Package versions have not yet been verified.
- GitHub repositories have not yet been reviewed.
- Missing professional and educational information remains unconfirmed.
- No application has been initialized.
- No build, browser or performance tests have been conducted.
- No preview or deployment has been created.
  Suggested Git commit
  git commit -m "docs: define portfolio requirements and architecture"
  This commit would apply once the approved architecture is recorded in the repository.
  Phase 1 Approval
  My recommendation is to proceed with the following core decisions.
  Decision Recommendation
  Website architecture Multi-page portfolio with comprehensive homepage
  Framework Next.js App Router
  Language Strict TypeScript
  Styling Tailwind CSS and selective shadcn/ui
  Content management Separate, validated JSON files
  Default appearance Dark mode
  Accent colors Cyan and blue
  Typography Space Grotesk and Inter
  Image handling Designed placeholders until actual images arrive
  Contact backend Next.js Route Handler with Resend
  Deployment Vercel
  Development process 12 controlled phases
  Phase 1 is complete and awaiting your approval.

You can reply with “Approve Phase 1. Start Phase 2.” or specify any architectural changes you would like to make before implementation begins.

I will wait for your approval before creating the project or writing implementation code.

Phase 1 — Portfolio Analysis & Architecture
Using the Master Project Prompt and all supplied portfolio documents, perform a complete analysis before writing implementation code.
Tasks

1. Review my portfolio guide, resume, professional information, and supplied project links.
2. Identify verified information and information that still needs confirmation.
3. Organize my projects into suitable categories:
   - Featured Projects
   - Full-Stack / Backend Projects
   - Frontend Applications
   - UI / Landing Page Projects
   - Learning / Practice Projects
4. Recommend which projects should appear on the homepage.
5. Design the complete JSON content architecture.
6. Define TypeScript interfaces for all JSON data.
7. Propose the complete Next.js folder structure.
8. Define all website routes and navigation.
9. Explain how project detail pages will be generated dynamically.
10. Identify missing information without inventing answers.
    Required Output
    Provide:

- Information audit.
- Verified professional profile.
- Project categorization table.
- Homepage content plan.
- Complete JSON file list with example structures.
- TypeScript type plan.
- Website route map.
- Folder structure.
- Missing-information checklist.
- Phase 2 implementation plan.
  Important
  Do not start coding yet.

Do not invent project descriptions, screenshots, features, achievements, or technologies.

Keep image fields empty because I will provide images later.

Wait for my approval before beginning Phase 2.
Worked for 2m 55s
Mirazul Islam — Personal Portfolio Website
Phase 1 — Portfolio Analysis & Architecture
Project status: Architecture proposed, awaiting approval
Development status: No implementation started
Architecture: Next.js App Router, TypeScript, Tailwind CSS and JSON-driven content
Executive Summary
After reviewing your Master Project Prompt, professional information, public GitHub repositories, selected project READMEs and available live demonstrations, I recommend positioning your portfolio around three connected strengths:

- Professional frontend experience gained through your employment at WebAppick.
- Practical application development demonstrated through projects such as Zap Shift and CourseNest.
- Progression toward backend engineering demonstrated through EventHive, NestJS, PostgreSQL and your programming exercises.
  Your portfolio has enough real material to build a distinctive professional identity without relying on fictional projects or exaggerated achievements.
  Key findings
  Area Finding
  Professional experience One confirmed employment record
  Professional frontend background React, reusable components, responsive interfaces and REST API integration
  Full-stack portfolio candidates Zap Shift, CourseNest and B11-A12-PH
  Backend portfolio candidates EventHive, NestJS authentication and database projects
  Frontend applications Multiple repositories identified
  UI and landing pages Multiple repositories identified
  Programming practice JavaScript and TypeScript problem-solving repositories
  Recommended homepage projects Zap Shift, EventHive and CourseNest
  Image assets Pending
  Resume PDF Pending access
  Implementation Awaiting approval
  Important finding: Your GitHub provides considerably more evidence of your technical development than the original professional information alone.

1. Information Audit
   1.1 Sources reviewed
   Source Review status Findings
   Master Project Prompt ✅ Reviewed Professional identity, requirements and development constraints
   Previous Phase 1 architecture ✅ Reviewed Existing architectural decisions
   Professional information ✅ Reviewed Employment dates, responsibilities and contact information
   GitHub profile ✅ Reviewed Public profile and pinned repositories
   GitHub repositories ✅ Reviewed First two repository listing pages
   Selected project READMEs ✅ Reviewed Project names, purposes, technologies and assignment context
   Selected live projects ✅ Reviewed Zap Shift and CourseNest public pages, EventHive server response
   LinkedIn 🟡 Supplied Profile URL available, contents not independently verified
   Upwork 🟡 Supplied Profile URL available, contents not independently verified
   Separate portfolio guide ⚪ Unavailable No matching document located in accessible files
   Resume document ⚪ Unavailable No matching Mirazul Islam resume located
   Separate project link document ⚪ Unavailable Project inventory recovered from GitHub instead
   Profile photograph ⚪ Pending Will remain empty
   Project screenshots ⚪ Pending Will remain empty
   I searched the available project workspace, saved files and accessible Drive filenames for the missing portfolio documents. I could not locate a matching separate guide or resume.

This report therefore uses your Master Project Prompt as the authoritative source for professional identity and your GitHub as supporting evidence for projects.
Verification terminology
Throughout this report, I will use the following classifications.
Status Meaning
User-confirmed Explicitly supplied by you
Repository-supported Supported by a public repository, description, README or visible file structure
Demo observed Public page loaded or server responded during this review
Provisional Repository identified, but detailed classification requires further inspection
Pending Insufficient evidence to publish
Proposed Architectural or design recommendation
A repository description establishes what the repository claims to contain. It does not independently prove implementation quality, production reliability or your exact individual contribution. 2. Verified Professional Profile
2.1 Primary identity
The following information will remain authoritative unless you explicitly update it.
Field Approved content
Full name Mirazul Islam
Brand initials MI
Professional title Aspiring Software Engineer
Tagline Building modern web applications and growing as a software engineer.
Professional email mirazul.dev@gmail.com
Public location Bangladesh
Professional background Frontend Development
Current technical direction Backend Development and Software Engineering
Professional profiles
Platform URL
GitHub github.com/mirazul-dev
LinkedIn linkedin.com/in/mirazul-dev
Upwork upwork.com/freelancers/mirazul
Email mirazul.dev@gmail.com
2.2 Professional experience
WebAppick
Software Developer (Front-End)
September 2024 – August 2025

Confirmed responsibilities:

- Built responsive user interfaces using React.
- Developed reusable frontend components.
- Integrated REST APIs into frontend applications.
- Implemented user interface improvements.
- Maintained frontend consistency.
  Information requiring confirmation
- Employment type.
- Remote, hybrid or on-site arrangement.
- Specific products and modules.
- Additional professional technologies.
- Team responsibilities.
- Measurable achievements.
- Permission to showcase professional work.
  I found a public repository named webappick, described as a WebAppick task.

I recommend excluding this repository from the professional project showcase until you confirm whether it was a recruitment assessment, employment task, practice assignment or another type of work.
2.3 Recommended professional biography
The following is proposed website copy based on the available information.
I'm Mirazul Islam, an aspiring software engineer from Bangladesh with professional experience in frontend development.

During my time at WebAppick, I worked on responsive React interfaces, reusable components, REST API integrations and user interface improvements.

My development journey has expanded into full-stack applications, backend APIs, authentication and databases. I'm continuing to develop my understanding of software engineering through practical projects and programming exercises.

This biography connects your employment history with your current learning direction without assigning unsupported seniority or expertise. 3. Technical Skills Audit
Your skills should be presented according to the context in which you have used them.
3.1 Professionally confirmed skills
Skill Evidence Classification
React WebAppick responsibilities Professional
Responsive UI Development WebAppick responsibilities Professional
Reusable Components WebAppick responsibilities Professional
REST API Integration WebAppick responsibilities Professional
UI Improvements WebAppick responsibilities Professional
Frontend Consistency WebAppick responsibilities Professional
3.2 Repository-supported technologies
Technology Evidence Recommended classification
JavaScript Multiple applications and problem-solving repositories Project and practice
TypeScript EventHive, NestJS and problem-solving repositories Project and learning
React Zap Shift, CourseNest and other applications Professional and project
Node.js Zap Shift, EventHive and course management projects Project
Express.js Zap Shift and EventHive Project
MongoDB Zap Shift and B11-A12-PH Project
PostgreSQL EventHive and authentication repositories Project and learning
NestJS Backend-NestJS and authentication repository Learning and project
TypeORM NestJS authentication repository description Project
Firebase Authentication CourseNest repository description Project
JWT CourseNest repository description Project
REST APIs Employment and backend repositories Professional integration and project development
3.3 Technologies requiring additional confirmation
Technology Current position
Next.js Preferred portfolio technology
Tailwind CSS Repository evidence exists, exact experience requires review
HTML and CSS UI repositories identified, detailed skills review pending
React Router Related repositories identified
Axios Related repository identified
Recharts Related repository identified
Git and GitHub workflows Public repository history available, workflow proficiency unassessed
Redux / Zustand Pending
Docker Pending
Automated testing Pending
CI/CD Pending
Cloud infrastructure Pending
Data structures and algorithms Problem-solving evidence available, precise coverage pending
Recommended skills presentation
The website should organize skills under:

1. Programming Languages
2. Frontend Development
3. Backend Development
4. Databases and ORM
5. Authentication and APIs
6. Tools and Platforms
7. Software Engineering Practices
8. Currently Learning
   Each skill can have one or more evidence-based usage labels.

- Professional Experience
- Project Experience
- Academic Experience
- Currently Learning
  There will be no invented proficiency percentages or numerical skill ratings.

4. Complete Project Analysis and Categorization
   4.1 Recommended project classification model
   Two separate dimensions are necessary.
   Technical category
   This describes what the project demonstrates.
   Category Identifier
   Full-Stack / Backend Projects full-stack-backend
   Frontend Applications frontend
   UI / Landing Page Projects ui-landing
   Learning / Practice Projects learning-practice
   Project origin
   This describes why or where the project was developed.
   Origin Identifier
   Personal personal
   Academic / Course Assignment academic
   Professional professional
   Practice practice
   Open Source open-source
   Unconfirmed unconfirmed
   Featured status
   Featured Projects will be an independent selection controlled through a featured field.

This allows an educational backend project to appear in the backend category and on the homepage while retaining its academic attribution.
4.2 Featured Projects
These are my recommended primary portfolio projects.
Priority Project Technical category Evidence Recommendation
01 Zap Shift Full-Stack / Backend README, repository and public demo Homepage
02 EventHive Backend API Detailed README and responding server Homepage
03 CourseNest Full-Stack Client and server repositories, public demo Homepage
04 NestJS Authentication Backend Repository description and files Secondary candidate
05 B11-A12-PH Full-Stack README Projects page
The first three demonstrate complementary aspects of your development background. 5. Detailed Review of Recommended Projects
5.1 Zap Shift
Recommended priority: 01 — Primary featured project
Field Information
Project name Zap Shift
Category Full-Stack / Backend
Application type Parcel delivery management
Project origin Requires confirmation
Repository View GitHub
Live demo Open Zap Shift
Demo status Public homepage loaded
Homepage recommendation Yes
Repository-supported technologies

- React
- Node.js
- Express.js
- MongoDB
  Repository-supported functionality
- Parcel delivery management.
- Parcel booking.
- Role-based dashboards.
- User, rider and administrator roles.
- Authentication and authorization.
  The public navigation also displayed services, coverage, parcel submission and rider-related options.
  Recommended portfolio description
  A full-stack parcel delivery management application with parcel booking and role-based interfaces for users, riders and administrators.

Why it should be featured
Zap Shift provides a strong introduction to your work because it combines a visually demonstrable application with backend operations and multiple user roles.

It can communicate your frontend and full-stack development experience through one project.
Still requires confirmation

- Whether the project was personal or course-based.
- Individual or team development.
- Exact personal contributions.
- Completed and incomplete functionality.
- Additional technologies used.
- Authentication implementation details.
- Approved screenshots.
  Project image: Empty.
  5.2 EventHive — Event Management API
  Recommended priority: 02 — Backend engineering showcase
  Field Information
  Project name EventHive
  Category Full-Stack / Backend
  Application type Event management and ticket booking API
  Project origin Assignment, according to README
  Repository View GitHub
  Server Open API server
  Server status Responded during review
  Homepage recommendation Yes
  Repository-supported technologies
- Node.js
- Express.js
- TypeScript
- PostgreSQL
  README-supported functionality
- Event management.
- Ticket booking.
- User authentication.
- Role-based access control.
- RESTful API development.
  The public server returned a success response indicating that the EventHive server was running.

This confirms reachability of the root endpoint during the review. Individual endpoints and application workflows have not been tested.
Recommended portfolio description
A RESTful event management and ticket booking API developed with Node.js, Express.js, TypeScript and PostgreSQL, incorporating authentication and role-based access control.

Why it should be featured
EventHive demonstrates your progression from frontend development toward backend engineering.

It offers a useful contrast to visually focused React applications and gives technical recruiters a direct example of your work with APIs and relational databases.
Presentation recommendation
Use a backend-specific project card with:

- API category badge.
- Technology labels.
- GitHub repository.
- API server link.
- Documentation link when verified.
  The media area should use an abstract API placeholder until you supply an appropriate image.

The project must retain its assignment attribution.
5.3 CourseNest
Recommended priority: 03 — Application development showcase
Field Information
Project name CourseNest
Category Full-Stack / Backend
Application type Course management
Project origin Pending confirmation
Client repository View Client
Server repository View Server
Live demo Open CourseNest
Demo status Public homepage loaded
Homepage recommendation Yes
Repository-supported technologies and concepts

- React
- JavaScript
- Firebase Authentication
- Google Sign-In
- JWT-protected routes
- API integration
  Repository-supported functionality
- Course exploration.
- Course creation.
- Course updates.
- Course deletion.
- Course enrollment.
- Authentication.
- Responsive user interfaces.
  The public homepage displayed navigation for courses, instructors and sign-in.
  Recommended portfolio description
  A course management application that supports course discovery, creation, editing and enrollment, with Firebase authentication and protected routes.

Why it should be featured
CourseNest connects your professional frontend experience with practical application development.

It also provides an opportunity to demonstrate authentication, data operations and integration between separate client and server repositories.
Still requires confirmation

- Course or assignment affiliation.
- Specific server-side technologies.
- Your exact contribution.
- Whether every documented operation remains functional.
- Relationship with the separate B11-A12-PH repository.
  5.4 NestJS Authentication
  Recommended priority: 04 — Secondary backend project
  Field Information
  Display name NestJS Authentication
  Repository auth-by-postgress-nestjs
  Category Full-Stack / Backend
  Origin Pending confirmation
  Homepage recommendation Future candidate
  Repository-supported technologies
- NestJS
- TypeScript
- PostgreSQL
- TypeORM
  Recommended description
  A backend authentication project using NestJS, TypeScript and PostgreSQL, with TypeORM for database management.

The repository description provides useful technical information, although the README includes general NestJS starter material.

I recommend reviewing the implementation and documenting the actual authentication flow before promoting it to the homepage.
5.5 B11-A12-PH — Course Management Website
Field Information
Repository B11-A12-PH
Category Full-Stack / Backend
Origin Programming Hero course assignment
Homepage recommendation Hold for comparison
Projects page Recommended after review
README-supported technologies

- React
- Node.js
- Express.js
- MongoDB
  The README explicitly describes the project as a Programming Hero course assignment.

Since CourseNest is also a course management application, we should compare both projects before deciding how prominently to present them.

They will remain separate records until their relationship is confirmed. 6. Complete Project Categorization Tables
The following inventory includes the meaningful candidates identified in the repository pages reviewed. Some repositories require deeper inspection before publication.
6.1 Full-Stack / Backend Projects
Project / Repository Proposed focus Verification Placement
Zap Shift Parcel delivery application Repository and demo Featured
EventHive Event management API README and API response Featured
CourseNest Client + Server Course management Both repositories and demo Featured
B11-A12-PH Course management website README Secondary
NestJS Authentication Authentication backend Repository description Secondary
Event Management Database Database work Provisional Review for EventHive relationship
User Authentication PostgreSQL Authentication Provisional Review
Coffee Store Client + Server Potential paired application Provisional Verify relationship
User Management Application Application candidate Provisional Review
Server with Raw Node.js Backend learning candidate Provisional Learning section
PostgreSQL to NestJS Backend learning candidate Provisional Learning section
MiniExpress Backend learning candidate Provisional Review
6.2 Frontend Applications
Repository Proposed classification Status
Dragon News Auth Frontend application candidate Review required
Dragon News Auth 2 Possible iteration Compare before listing
B11-A10 Application candidate Review required
B11-A7 Simple React Project React application candidate Review required
DevBoard Frontend application candidate Review required
E-commerce Orebi E-commerce interface candidate Review required
E-commerce2 E-commerce interface candidate Review required
NewsPro Frontend candidate Review required
Coffee Store Application Application candidate Compare with Coffee Store repositories
These classifications are provisional. Repository names alone will not be used to generate published descriptions or technology badges.
6.3 UI / Landing Page Projects
Repository Evidence Recommendation
Living Lab HTML entry file and published URL identified Review visual quality
Kids School HTML entry file and published URL identified Review visual quality
Bangladesh 2.0 Repository description and HTML entry file Verify deployment URL
Creative Repository identified Review required
Qwery Repository identified Review required
ClassyPrice Repository identified Review required
Gaming Repository identified Review required
Finsweet Repository identified Review required
Petrol Repository identified Review required
Emprise Repository identified Review required
AeroPage Repository identified Review required
Email Signature Repository identified Supporting work
Recommendation
Select the strongest three to six UI projects after reviewing:

- Visual execution.
- Mobile responsiveness.
- Layout consistency.
- Live deployment.
- Source code organization.
- Original design versus implementation of a supplied design.
  If a project recreates an existing design, the portfolio should accurately credit your implementation role.
  6.4 Learning / Practice Projects
  Repository Learning area Status
  600 Problem Solving JavaScript programming exercises Repository-supported
  TypeScript Problem Solving TypeScript practice Review required
  Backend-NestJS NestJS fundamentals Repository-supported
  Foundation Program Assignment Educational assignment Review required
  React Router V7 Routing practice candidate Review required
  Auth Integration Authentication practice candidate Review required
  Email Password Auth Authentication practice candidate Review required
  Google Auth to Firebase Authentication practice candidate Review required
  Tailwind, Recharts and Axios Frontend library practice candidate Review required
  React Router DOM Routing practice candidate Review required
  API-01 API practice candidate Review required
  File System Programming practice candidate Review required
  The 600 Problem Solving repository describes a collection of 600 JavaScript exercises. We should verify the actual completed solutions before making a public claim such as “600 problems solved.”
  6.5 Repositories requiring special handling
  Repository Reason
  webappick Professional attribution and permission require confirmation
  Miraz-Portfolio Older portfolio content may conflict with current information
  Protfolio0 Earlier practice or portfolio work
  my-first-repo Limited standalone portfolio value
  Final-Exam Educational context requires review
  Exat_test Purpose unclear
  mern-miraz Relationship to other applications requires review
  B11-A12-PH Potential subject overlap with CourseNest
  event-management-database Potential overlap with EventHive
  The website should present a curated selection. Publishing every GitHub repository would make the strongest work harder to find.

7. Homepage Content Plan
   7.1 Recommended homepage order
   Order Section Purpose
   01 Header Navigation and professional identity
   02 Hero Introduce Mirazul Islam
   03 Featured Projects Demonstrate actual development work
   04 Professional Experience Establish industry experience
   05 Technical Skills Explain technical capabilities
   06 About Me Introduce personal development story
   07 Learning Journey Show technical progression
   08 Latest Articles Share technical knowledge when available
   09 Contact CTA Encourage professional communication
   10 Footer Navigation and social access
   I recommend moving Featured Projects above the About preview in the earlier architecture. The verified repository inventory now gives us enough meaningful work to justify that decision.
   7.2 Hero section
   Proposed website copy
   Hello, I'm
   Mirazul Islam
   Aspiring Software Engineer
   Building modern web applications and growing as a software engineer.

Previously worked as a Software Developer (Front-End) at WebAppick, building responsive React interfaces, reusable components and REST API integrations.

Primary action: View Projects
Secondary action: View Resume

GitHub · LinkedIn · Upwork · Email

📍 Bangladesh
Visual treatment

- Large professional typography.
- Dark navy background.
- Restrained cyan and blue accents.
- Dedicated portrait area.
- Custom MI monogram fallback.
- No fabricated photograph.
- No animated fake statistics.
- No unconfirmed availability badge.
  7.3 Featured projects section
  Section heading
  Selected Projects
  Proposed supporting copy
  A selection of my work across frontend applications, full-stack development and backend APIs.

Card Project Primary emphasis
01 Zap Shift Full-stack application development
02 EventHive Backend/API engineering
03 CourseNest Frontend application and authentication
Each project card will provide:

- Project name.
- Category.
- Accurate short description.
- Verified technology badges.
- Project origin where confirmed.
- Image or designed fallback.
- Project details link.
- GitHub link or repository menu.
- Live application or API link where available.
  Why these three?
  Together, they communicate a progression from building interfaces to developing complete applications and backend services.

The selection also avoids filling the homepage with multiple similar landing pages or repetitive authentication exercises.
7.4 Professional experience section
WebAppick
Software Developer (Front-End)
September 2024 – August 2025

A concise timeline card will display your confirmed responsibilities.

The same data will power the Experience and Resume pages.
7.5 Technical skills section
Recommended homepage skill highlights, subject to the evidence distinctions established earlier:
Frontend Backend Databases Languages
React Node.js MongoDB JavaScript
Responsive UI Express.js PostgreSQL TypeScript
REST API Integration NestJS TypeORM
Additional technologies will appear on the dedicated Skills page.
7.6 Learning journey section
Proposed narrative

- Professional experience building React interfaces.
- Practical full-stack application development.
- Exploration of backend APIs and relational databases.
- Continued learning through NestJS and programming exercises.
  Dates will only be displayed where supported.
  7.7 Blog section
  No articles have been supplied.

The homepage article section will remain hidden until at least one article is published.

The dedicated Blog page can display an honest empty state.
7.8 Contact section
Let's Connect
Interested in discussing a project, a development opportunity or software engineering? Feel free to get in touch.

The section will include your professional email and approved social profiles. 8. JSON Content Architecture
8.1 Architectural decision
All website content will live in JSON files under:

src/data/

The components will be responsible for presentation and interaction. Content access helpers will handle reading, filtering and resolving relationships between records.
#chatgpt-mermaid-_r_183_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_183_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_183_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_183_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_183_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_183_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_183_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_183_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_183_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_183_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_183_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_183_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_183_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_183_ p{margin:0;}#chatgpt-mermaid-_r_183_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_183_ .label text,#chatgpt-mermaid-_r_183_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .node rect,#chatgpt-mermaid-_r_183_ .node circle,#chatgpt-mermaid-_r_183_ .node ellipse,#chatgpt-mermaid-_r_183_ .node polygon,#chatgpt-mermaid-_r_183_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_183_ .rough-node .label text,#chatgpt-mermaid-_r_183_ .node .label text,#chatgpt-mermaid-_r_183_ .image-shape .label,#chatgpt-mermaid-_r_183_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_183_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_183_ .rough-node .label,#chatgpt-mermaid-_r_183_ .node .label,#chatgpt-mermaid-_r_183_ .image-shape .label,#chatgpt-mermaid-_r_183_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_183_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_183_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_183_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_183_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_183_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_183_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_183_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_183_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_183_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_183_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_183_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_183_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_183_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_183_ .icon-shape,#chatgpt-mermaid-_r_183_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_183_ .icon-shape p,#chatgpt-mermaid-_r_183_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_183_ .icon-shape .label rect,#chatgpt-mermaid-_r_183_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_183_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_183_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_183_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_183_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_183_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_183_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_183_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_183_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_183_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_183_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_183_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_183_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_183_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_183_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_183_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_183_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_183_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_183_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_183_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_183_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_183_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_183_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_183_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_183_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_183_ .node rect,#chatgpt-mermaid-_r_183_ .node circle,#chatgpt-mermaid-_r_183_ .node ellipse,#chatgpt-mermaid-_r_183_ .node polygon,#chatgpt-mermaid-_r_183_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_183_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_183_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_183_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_183_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_183_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}JSON content filesValidation schemasTyped content helpersPage contentReusable cardsDynamic detail pagesSEO and sitemapPortfolio website
The data source will remain editable in VS Code without requiring a database or CMS.
8.2 Complete JSON file list
I recommend retaining the 18 files from the earlier architecture and adding one file for the technology catalog.

The additional technologies.json file prevents repeated technology names, icons and labels across projects and skills.

# File Responsibility

01 site.json Global configuration
02 profile.json Primary professional identity
03 about.json Biography and professional interests
04 technologies.json Shared technology catalog
05 skills.json Skill groups and usage classifications
06 experience.json Employment history
07 education.json Academic qualifications
08 projects.json Complete project records
09 project-categories.json Technical categories and project origins
10 journey.json Learning milestones
11 blog.json Published articles and content blocks
12 social-links.json Professional profiles
13 navigation.json Navigation structure
14 home.json Homepage sections and actions
15 pages.json Dedicated page copy
16 resume.json Resume display and PDF configuration
17 contact.json Form labels and feedback
18 seo.json Search and sharing metadata
19 ui.json Shared interface messages and accessibility labels
Total proposed JSON files: 19.

The following structures are design specifications, not implemented source files. 9. Example JSON Structures
9.1 site.json
{
"language": "en",
"defaultTheme": "dark",
"supportedThemes": ["dark", "light"],
"baseUrl": "",
"featuredProjectLimit": 3,
"latestArticleLimit": 3,
"showBackToTop": true
}
9.2 profile.json
{
"name": "Mirazul Islam",
"initials": "MI",
"title": "Aspiring Software Engineer",
"tagline": "Building modern web applications and growing as a software engineer.",
"email": "mirazul.dev@gmail.com",
"location": {
"country": "Bangladesh",
"city": "",
"showCity": false
},
"image": {
"src": "",
"alt": ""
},
"availability": {
"visible": false,
"message": ""
}
}
9.3 about.json
{
"heading": "About Me",
"introduction": "I am an aspiring software engineer from Bangladesh with professional frontend development experience.",
"paragraphs": [],
"interests": [
"Frontend development",
"Backend development",
"Software engineering"
],
"currentFocus": [
"Backend development",
"Software engineering"
],
"goals": [],
"image": {
"src": "",
"alt": ""
}
}
9.4 technologies.json
This file will establish reusable technology identifiers.
[
{
"id": "react",
"name": "React",
"icon": "react"
},
{
"id": "nodejs",
"name": "Node.js",
"icon": "nodejs"
},
{
"id": "express",
"name": "Express.js",
"icon": "express"
},
{
"id": "mongodb",
"name": "MongoDB",
"icon": "mongodb"
},
{
"id": "postgresql",
"name": "PostgreSQL",
"icon": "postgresql"
},
{
"id": "typescript",
"name": "TypeScript",
"icon": "typescript"
},
{
"id": "nestjs",
"name": "NestJS",
"icon": "nestjs"
}
]
These are representative entries. The final catalog will include all approved technologies.
9.5 skills.json
{
"categories": [
{
"id": "frontend",
"title": "Frontend Development",
"order": 1,
"items": [
{
"id": "react-development",
"technologyId": "react",
"label": "",
"usage": ["professional", "project"],
"featured": true,
"published": true
}
]
},
{
"id": "backend",
"title": "Backend Development",
"order": 2,
"items": [
{
"id": "nestjs-development",
"technologyId": "nestjs",
"label": "",
"usage": ["learning", "project"],
"featured": true,
"published": true
}
]
}
]
}
Skills such as Responsive UI Development can use a custom label without requiring a technology identifier.
9.6 experience.json
[
{
"id": "webappick-2024",
"company": "WebAppick",
"position": "Software Developer (Front-End)",
"startDate": "2024-09",
"endDate": "2025-08",
"current": false,
"employmentType": "",
"workArrangement": "",
"location": "",
"companyUrl": "",
"logo": "",
"responsibilities": [
"Built responsive user interfaces using React.",
"Developed reusable frontend components.",
"Integrated REST APIs into frontend applications.",
"Implemented user interface improvements.",
"Maintained frontend consistency."
],
"technologyIds": ["react"],
"achievements": [],
"relatedProjectIds": [],
"published": true
}
]
9.7 education.json
Initial content:
[]
Future records will follow this structure.
{
"id": "",
"institution": "",
"degree": "",
"fieldOfStudy": "",
"startDate": "",
"endDate": "",
"status": "",
"result": "",
"coursework": [],
"institutionUrl": "",
"logo": "",
"published": false
}
9.8 projects.json
This is the central project content file.

The following is an example based on the reviewed Zap Shift repository.
[
{
"id": "zap-shift",
"slug": "zap-shift",
"title": "Zap Shift",
"categoryId": "full-stack-backend",
"origin": "unconfirmed",
"projectType": "full-stack",
"summary": "A full-stack parcel delivery management application with parcel booking and role-based interfaces.",
"overview": "",
"problem": "",
"solution": "",
"features": [
"Parcel booking",
"Role-based dashboards"
],
"technologyIds": [
"react",
"nodejs",
"express",
"mongodb"
],
"role": "",
"teamType": "",
"contributions": [],
"challenges": [],
"learnings": [],
"startDate": "",
"endDate": "",
"coverImage": {
"src": "",
"alt": ""
},
"screenshots": [],
"links": [
{
"type": "github",
"label": "GitHub",
"url": "https://github.com/mirazul-dev/zap-shift"
},
{
"type": "live",
"label": "Live Demo",
"url": "https://zap-shift-53715.web.app/"
}
],
"featured": true,
"featuredOrder": 1,
"published": false,
"order": 1
}
]
Why use an array for project links?
Your real repositories demonstrate several different deployment structures.
Project Required links
Zap Shift GitHub and live application
EventHive GitHub, API server and potential documentation
CourseNest Client repository, server repository and live application
UI project GitHub and optional live preview
Practice repository GitHub only
A flexible link array supports these cases without creating unused buttons.
CourseNest link structure
{
"links": [
{
"type": "github-client",
"label": "Client Repository",
"url": "https://github.com/mirazul-dev/b11a11-client-side"
},
{
"type": "github-server",
"label": "Server Repository",
"url": "https://github.com/mirazul-dev/b11a11-server-side"
},
{
"type": "live",
"label": "Live Demo",
"url": "https://courses-teal-chi.vercel.app/"
}
]
}
EventHive link structure
{
"links": [
{
"type": "github",
"label": "GitHub",
"url": "https://github.com/mirazul-dev/event-management-api"
},
{
"type": "api",
"label": "API Server",
"url": "https://event-management-psi-jade.vercel.app/"
}
]
}
The proposed published status remains false for draft records until their public copy is finalized.
9.9 project-categories.json
{
"filters": [
{
"id": "all",
"label": "All Projects",
"order": 1
},
{
"id": "featured",
"label": "Featured Projects",
"order": 2
},
{
"id": "full-stack-backend",
"label": "Full-Stack / Backend",
"order": 3
},
{
"id": "frontend",
"label": "Frontend Applications",
"order": 4
},
{
"id": "ui-landing",
"label": "UI / Landing Pages",
"order": 5
},
{
"id": "learning-practice",
"label": "Learning / Practice",
"order": 6
}
],
"origins": [
{
"id": "personal",
"label": "Personal Project"
},
{
"id": "academic",
"label": "Academic Project"
},
{
"id": "professional",
"label": "Professional Work"
},
{
"id": "practice",
"label": "Practice Project"
},
{
"id": "open-source",
"label": "Open Source"
},
{
"id": "unconfirmed",
"label": ""
}
]
}
The All and Featured options are computed filters. They will not be assigned as a project's primary technical category.
9.10 journey.json
{
"heading": "My Learning Journey",
"milestones": [
{
"id": "webappick-experience",
"type": "experience",
"referenceId": "webappick-2024",
"title": "",
"description": "",
"date": "",
"published": true
}
],
"currentFocus": [
"Backend development",
"Software engineering"
],
"futureGoals": []
}
Referenced experience milestones will derive dates and titles from the experience record.
9.11 blog.json
{
"categories": [],
"articles": []
}
Future articles will follow this structure.
{
"id": "",
"slug": "",
"title": "",
"excerpt": "",
"categoryId": "",
"tags": [],
"publishedAt": "",
"updatedAt": "",
"coverImage": {
"src": "",
"alt": ""
},
"content": [],
"featured": false,
"published": false
}
Supported article blocks will include:

- Heading.
- Paragraph.
- Ordered list.
- Unordered list.
- Code snippet.
- Image.
- Quote.
- External link.
- Callout.
  9.12 social-links.json
  [
  {
  "id": "github",
  "label": "GitHub",
  "url": "https://github.com/mirazul-dev",
  "icon": "github",
  "order": 1,
  "visible": true
  },
  {
  "id": "linkedin",
  "label": "LinkedIn",
  "url": "https://linkedin.com/in/mirazul-dev/",
  "icon": "linkedin",
  "order": 2,
  "visible": true
  },
  {
  "id": "upwork",
  "label": "Upwork",
  "url": "https://upwork.com/freelancers/mirazul",
  "icon": "upwork",
  "order": 3,
  "visible": true
  }
  ]
  9.13 navigation.json
  {
  "primary": [
  { "label": "Home", "href": "/" },
  { "label": "About", "href": "/about" },
  { "label": "Projects", "href": "/projects" },
  { "label": "Experience", "href": "/experience" }
  ],
  "secondary": [
  { "label": "Skills", "href": "/skills" },
  { "label": "Learning Journey", "href": "/journey" },
  { "label": "Blog", "href": "/blog" }
  ],
  "actions": [
  { "label": "Resume", "href": "/resume" },
  { "label": "Contact", "href": "/contact" }
  ],
  "moreLabel": "More"
  }
  Mobile and footer navigation will reuse these definitions.
  9.14 home.json
  {
  "hero": {
  "greeting": "Hello, I'm",
  "primaryAction": {
  "label": "View Projects",
  "href": "/projects"
  },
  "secondaryAction": {
  "label": "View Resume",
  "href": "/resume"
  }
  },
  "sections": [
  {
  "id": "featured-projects",
  "title": "Selected Projects",
  "visible": true
  },
  {
  "id": "experience",
  "title": "Professional Experience",
  "visible": true
  },
  {
  "id": "skills",
  "title": "Technical Skills",
  "visible": true
  },
  {
  "id": "about",
  "title": "About Me",
  "visible": true
  },
  {
  "id": "journey",
  "title": "Learning Journey",
  "visible": true
  },
  {
  "id": "articles",
  "title": "Latest Articles",
  "visible": true
  },
  {
  "id": "contact",
  "title": "Let's Connect",
  "visible": true
  }
  ]
  }
  Section order follows the array order. Sections with no publishable records will be hidden according to their empty-state rules.
  9.15 pages.json
  {
  "about": {
  "title": "About Me",
  "description": ""
  },
  "skills": {
  "title": "Technical Skills",
  "description": ""
  },
  "projects": {
  "title": "Projects",
  "description": ""
  },
  "experience": {
  "title": "Professional Experience",
  "description": ""
  },
  "journey": {
  "title": "Learning Journey",
  "description": ""
  },
  "blog": {
  "title": "Articles",
  "description": ""
  },
  "resume": {
  "title": "Resume",
  "description": ""
  },
  "contact": {
  "title": "Contact",
  "description": ""
  }
  }
  9.16 resume.json
  {
  "download": {
  "enabled": false,
  "filePath": "",
  "fileName": "",
  "lastUpdated": ""
  },
  "sections": [
  "summary",
  "experience",
  "skills",
  "projects",
  "education"
  ],
  "selectedProjectIds": [],
  "downloadLabel": "Download Resume"
  }
  The online resume will reuse the profile, experience, education, skills and project records.
  9.17 contact.json
  {
  "heading": "Let's Connect",
  "introduction": "Feel free to get in touch about projects, development opportunities or software engineering.",
  "fields": {
  "name": {
  "label": "Full Name",
  "placeholder": "Your name"
  },
  "email": {
  "label": "Email Address",
  "placeholder": "Your email address"
  },
  "subject": {
  "label": "Subject",
  "placeholder": "What would you like to discuss?"
  },
  "message": {
  "label": "Message",
  "placeholder": "Write your message"
  }
  },
  "submitLabel": "Send Message",
  "sendingLabel": "Sending...",
  "successMessage": "Your message was accepted for delivery.",
  "errorMessage": "Your message could not be sent. Please try again.",
  "unavailableMessage": "The contact form is currently unavailable. Please contact me by email."
  }
  9.18 seo.json
  {
  "titleTemplate": "%s | {name}",
  "defaultTitle": "{name} | {title}",
  "defaultDescription": "Explore Mirazul Islam's frontend development experience, full-stack projects and software engineering journey.",
  "locale": "en_US",
  "openGraph": {
  "type": "website",
  "image": ""
  },
  "pageOverrides": {}
  }
  The name and professional title tokens will be resolved using profile.json.
  9.19 ui.json
  {
  "theme": {
  "light": "Switch to light mode",
  "dark": "Switch to dark mode"
  },
  "navigation": {
  "open": "Open navigation",
  "close": "Close navigation",
  "skip": "Skip to main content"
  },
  "projects": {
  "details": "View Project",
  "empty": "No projects are available in this category.",
  "imageUnavailable": "Project screenshot unavailable"
  },
  "blog": {
  "empty": "No articles have been published yet."
  },
  "common": {
  "loading": "Loading...",
  "retry": "Try Again",
  "backToTop": "Back to top"
  },
  "notFound": {
  "title": "Page Not Found",
  "description": "The page you requested could not be found.",
  "action": "Back to Home"
  }
  }
  Additional page headings, validation errors and accessibility messages will follow this same structure as the UI is developed.

10. TypeScript Interface Plan
    10.1 Type strategy
    The project will use strict TypeScript with runtime content validation.

Important JSON structures will have validation schemas. TypeScript types can be inferred from them to keep runtime and compile-time definitions consistent.

The following tables define the planned interfaces at the specification level, without writing implementation code.
Type notation
Notation Meaning
string Text
boolean True or false
number Numeric value
Type[] Array of records
field? Optional field
A | B One of the allowed values
Record<K, V> Key-value mapping
DateString Validated date string
URLString Validated URL
ID Stable record identifier
10.2 Complete JSON-to-TypeScript mapping
JSON file Root TypeScript type Supporting types
site.json SiteConfig Theme, SiteLanguage
profile.json Profile Location, ImageAsset, Availability
about.json AboutContent ImageAsset
technologies.json Technology[] TechnologyId, IconKey
skills.json SkillsContent SkillCategory, SkillItem, SkillUsage
experience.json Experience[] EmploymentType, WorkArrangement
education.json Education[] EducationStatus
projects.json Project[] ProjectLink, ProjectType, ProjectOrigin, ImageAsset
project-categories.json ProjectTaxonomy ProjectFilter, OriginOption
journey.json JourneyContent JourneyMilestone, MilestoneType
blog.json BlogContent Article, ArticleCategory, ArticleBlock
social-links.json SocialLink[] IconKey
navigation.json NavigationConfig NavigationItem
home.json HomeContent HeroContent, HomeSection, ActionLink
pages.json PagesContent PageKey, PageIntro
resume.json ResumeConfig ResumeDownload, ResumeSection
contact.json ContactContent ContactField, ContactMessages
seo.json SeoConfig PageSeo, OpenGraphConfig
ui.json UIContent ThemeLabels, NavigationLabels, EmptyStateLabels, ErrorLabels
10.3 Shared interfaces
Interface Fields
ImageAsset src: string, alt: string, caption?: string, width?: number, height?: number
Location country: string, city: string, showCity: boolean
Availability visible: boolean, message: string
ActionLink label: string, href: string
NavigationItem label: string, href: string, visible?: boolean, external?: boolean
PageIntro title: string, description: string
Technology id: ID, name: string, icon: IconKey
SocialLink id: ID, label: string, url: URLString, icon: IconKey, visible: boolean, order: number
10.4 Profile and content interfaces
Interface Fields
SiteConfig language, defaultTheme, supportedThemes, baseUrl, featuredProjectLimit, latestArticleLimit, showBackToTop
Profile name, initials, title, tagline, email, location: Location, image: ImageAsset, availability: Availability
AboutContent heading, introduction, paragraphs: string[], interests: string[], currentFocus: string[], goals: string[], image: ImageAsset
SkillsContent categories: SkillCategory[]
SkillCategory id, title, order: number, items: SkillItem[]
SkillItem id, technologyId?, label?, usage: SkillUsage[], featured: boolean, published: boolean
10.5 Experience interface
Field Type Requirement
id ID Required
company string Required
position string Required
startDate DateString Required
endDate "DateString | """"" Required for completed employment
current boolean Required
employmentType string May be empty
workArrangement string May be empty
location string May be empty
companyUrl "URLString | """"" May be empty
logo string May be empty
responsibilities string[] Required
technologyIds ID[] May be empty
achievements string[] May be empty
relatedProjectIds ID[] May be empty
published boolean Required
10.6 Education interface
Field Type
id ID
institution string
degree string
fieldOfStudy string
startDate "DateString | """""
endDate "DateString | """""
status "EducationStatus | """""
result string
coursework string[]
institutionUrl "URLString | """""
logo string
published boolean
10.7 Project interface
This is the most important interface in the system.
Field Type Purpose
id ID Permanent internal identifier
slug string URL identifier
title string Project name
categoryId ProjectCategoryId Primary technical category
origin ProjectOrigin Professional, academic or other context
projectType ProjectType More specific application type
summary string Card description
overview string Detailed explanation
problem string Problem statement
solution string Implemented solution
features string[] Confirmed functionality
technologyIds ID[] Shared technology references
role string Actual developer role
teamType string Individual or team context
contributions string[] Confirmed personal work
challenges string[] Documented challenges
learnings string[] Genuine learning outcomes
startDate "DateString | """"" Optional date
endDate "DateString | """"" Optional date
coverImage ImageAsset Project cover
screenshots ImageAsset[] Additional screenshots
links ProjectLink[] GitHub, demo, API and documentation
featured boolean Homepage selection
featuredOrder number Homepage priority
published boolean Public visibility
order number Project listing order
Project supporting types
Type Allowed values or fields
ProjectCategoryId full-stack-backend, frontend, ui-landing, learning-practice
ProjectType full-stack, backend, frontend, landing-page, practice, other
ProjectOrigin personal, academic, professional, practice, open-source, unconfirmed
ProjectLinkType github, github-client, github-server, live, api, documentation, other
ProjectLink type: ProjectLinkType, label: string, url: URLString
ProjectFilter id, label, order: number
OriginOption id: ProjectOrigin, label: string
ProjectTaxonomy filters: ProjectFilter[], origins: OriginOption[]
10.8 Journey and article interfaces
Interface Fields
JourneyContent heading, milestones: JourneyMilestone[], currentFocus: string[], futureGoals: string[]
JourneyMilestone id, type, referenceId?, title, description, date, published
BlogContent categories: ArticleCategory[], articles: Article[]
ArticleCategory id, label, order: number
Article id, slug, title, excerpt, categoryId, tags: string[], publishedAt, updatedAt, coverImage, content: ArticleBlock[], featured, published
Article block definitions
Block type Fields
Heading type, text, level
Paragraph type, text
List type, ordered, items
Code type, language, code, fileName?
Image type, image: ImageAsset
Quote type, text, attribution?
Link type, label, url
Callout type, variant, text
These will form a discriminated union so the article renderer can safely select the appropriate component.
10.9 Navigation, pages and interface types
Interface Fields
NavigationConfig primary: NavigationItem[], secondary: NavigationItem[], actions: NavigationItem[], moreLabel
HomeContent hero: HeroContent, sections: HomeSection[]
HeroContent greeting, primaryAction: ActionLink, secondaryAction: ActionLink
HomeSection id, title, description?, visible: boolean
PagesContent Record<PageKey, PageIntro>
ResumeConfig download: ResumeDownload, sections: ResumeSection[], selectedProjectIds: ID[], downloadLabel
ResumeDownload enabled: boolean, filePath, fileName, lastUpdated
ContactField label, placeholder, helpText?
ContactContent heading, introduction, fields, submitLabel, sendingLabel, successMessage, errorMessage, unavailableMessage
SeoConfig titleTemplate, defaultTitle, defaultDescription, locale, openGraph, pageOverrides
OpenGraphConfig type, image
PageSeo title?, description?, image?, noIndex?
UIContent Typed groups for theme, navigation, projects, blog, common messages, errors, validation and 404 content
10.10 Contact form types
Type Fields
ContactFormData name, email, subject, message, honeypot
ContactFormErrors Optional field-specific error codes
ContactResponse success, code, fieldErrors?
ContactStatus idle, submitting, success, error, unavailable 11. Validation and Data Integrity
The architecture must detect content problems before they become visible on the website.
11.1 Validation requirements
Validation Expected behavior
Duplicate project IDs Fail validation
Duplicate project slugs Fail validation
Invalid published project title Fail validation
Missing published project summary Fail validation
Unknown technology ID Fail validation
Unknown project category Fail validation
Invalid external URL Fail validation
Empty image field Allowed
Missing supplied local image Report validation error
Missing project screenshots Allowed
Empty education list Allowed
Empty article list Allowed
Invalid employment dates Report validation error
Invalid referenced project ID Report validation error
Missing PDF with downloads enabled Report validation error
Empty optional project details Hide corresponding sections
Unpublished project Exclude from public pages
Unconfirmed project origin Hide origin label until confirmed
11.2 Single source of truth
#chatgpt-mermaid-_r_1ir_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1ir_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ir_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ir_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_1ir_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1ir_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1ir_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1ir_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1ir_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1ir_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ir_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ir_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1ir_ p{margin:0;}#chatgpt-mermaid-_r_1ir_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1ir_ .label text,#chatgpt-mermaid-_r_1ir_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .node rect,#chatgpt-mermaid-_r_1ir_ .node circle,#chatgpt-mermaid-_r_1ir_ .node ellipse,#chatgpt-mermaid-_r_1ir_ .node polygon,#chatgpt-mermaid-_r_1ir_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .rough-node .label text,#chatgpt-mermaid-_r_1ir_ .node .label text,#chatgpt-mermaid-_r_1ir_ .image-shape .label,#chatgpt-mermaid-_r_1ir_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1ir_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .rough-node .label,#chatgpt-mermaid-_r_1ir_ .node .label,#chatgpt-mermaid-_r_1ir_ .image-shape .label,#chatgpt-mermaid-_r_1ir_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1ir_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1ir_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ir_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ir_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_1ir_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1ir_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ir_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ir_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_1ir_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1ir_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ir_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1ir_ .icon-shape,#chatgpt-mermaid-_r_1ir_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1ir_ .icon-shape p,#chatgpt-mermaid-_r_1ir_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_1ir_ .icon-shape .label rect,#chatgpt-mermaid-_r_1ir_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ir_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1ir_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1ir_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1ir_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1ir_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1ir_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1ir_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1ir_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ir_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1ir_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ir_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1ir_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1ir_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1ir_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1ir_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .node rect,#chatgpt-mermaid-_r_1ir_ .node circle,#chatgpt-mermaid-_r_1ir_ .node ellipse,#chatgpt-mermaid-_r_1ir_ .node polygon,#chatgpt-mermaid-_r_1ir_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1ir_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1ir_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1ir_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1ir_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ir_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}profile.jsonHeroAboutResumeFooterSEOexperience.jsonExperienceprojects.jsonProjectsProject Detailstechnologies.jsonSkills
For example, changing your professional title in profile.json will update every page that displays it. 12. Complete Website Route Map
12.1 Public pages
Route Page Primary content source
/ Home home.json and shared data
/about About about.json, profile.json, education.json
/skills Skills skills.json, technologies.json
/projects Projects projects.json, project-categories.json
/projects/[slug] Project Details projects.json
/experience Experience experience.json
/journey Learning Journey journey.json
/blog Blog blog.json
/blog/[slug] Article Details blog.json
/resume Resume resume.json and shared professional data
/contact Contact contact.json, profile.json, social-links.json
Unmatched URL Custom 404 ui.json
12.2 Proposed project detail URLs
Once their content has been approved and published:
Project Proposed route
Zap Shift /projects/zap-shift
EventHive /projects/eventhive
CourseNest /projects/coursenest
NestJS Authentication /projects/nestjs-authentication
Course Management Assignment /projects/course-management-assignment
12.3 Project filtering URLs
I recommend using URL query parameters so that filtered views can be bookmarked and shared.
Filter URL
All Projects /projects
Featured /projects?category=featured
Full-Stack / Backend /projects?category=full-stack-backend
Frontend Applications /projects?category=frontend
UI / Landing Pages /projects?category=ui-landing
Learning / Practice /projects?category=learning-practice
12.4 Infrastructure routes
Route Purpose
/api/contact Contact form POST endpoint
/sitemap.xml Generated sitemap
/robots.txt Search engine configuration
/icon.svg Website favicon
12.5 Navigation hierarchy
#chatgpt-mermaid-_r_1ik_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1ik_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ik_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1ik_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_1ik_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1ik_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1ik_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1ik_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1ik_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1ik_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ik_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ik_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1ik_ p{margin:0;}#chatgpt-mermaid-_r_1ik_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1ik_ .label text,#chatgpt-mermaid-_r_1ik_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .node rect,#chatgpt-mermaid-_r_1ik_ .node circle,#chatgpt-mermaid-_r_1ik_ .node ellipse,#chatgpt-mermaid-_r_1ik_ .node polygon,#chatgpt-mermaid-_r_1ik_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .rough-node .label text,#chatgpt-mermaid-_r_1ik_ .node .label text,#chatgpt-mermaid-_r_1ik_ .image-shape .label,#chatgpt-mermaid-_r_1ik_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1ik_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .rough-node .label,#chatgpt-mermaid-_r_1ik_ .node .label,#chatgpt-mermaid-_r_1ik_ .image-shape .label,#chatgpt-mermaid-_r_1ik_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1ik_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1ik_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ik_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ik_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_1ik_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1ik_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ik_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ik_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_1ik_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1ik_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1ik_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1ik_ .icon-shape,#chatgpt-mermaid-_r_1ik_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1ik_ .icon-shape p,#chatgpt-mermaid-_r_1ik_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_1ik_ .icon-shape .label rect,#chatgpt-mermaid-_r_1ik_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1ik_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1ik_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1ik_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1ik_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1ik_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1ik_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1ik_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1ik_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ik_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1ik_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1ik_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1ik_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1ik_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1ik_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1ik_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .node rect,#chatgpt-mermaid-_r_1ik_ .node circle,#chatgpt-mermaid-_r_1ik_ .node ellipse,#chatgpt-mermaid-_r_1ik_ .node polygon,#chatgpt-mermaid-_r_1ik_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1ik_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1ik_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1ik_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1ik_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1ik_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}HeaderPrimary navigationMoreActionsHomeAboutProjectsExperienceSkillsLearning JourneyBlogResumeContactTheme switchProject DetailsArticle Details
The mobile menu will expose every main route directly. 13. Dynamic Project Detail Architecture
Only one project detail page template will be needed.
Proposed file
src/app/projects/[slug]/page.tsx
13.1 How it will work
#chatgpt-mermaid-_r_1id_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_1id_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1id_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_1id_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_1id_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_1id_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_1id_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_1id_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_1id_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_1id_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1id_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1id_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_1id_ p{margin:0;}#chatgpt-mermaid-_r_1id_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_1id_ .label text,#chatgpt-mermaid-_r_1id_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .node rect,#chatgpt-mermaid-_r_1id_ .node circle,#chatgpt-mermaid-_r_1id_ .node ellipse,#chatgpt-mermaid-_r_1id_ .node polygon,#chatgpt-mermaid-_r_1id_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .rough-node .label text,#chatgpt-mermaid-_r_1id_ .node .label text,#chatgpt-mermaid-_r_1id_ .image-shape .label,#chatgpt-mermaid-_r_1id_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_1id_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .rough-node .label,#chatgpt-mermaid-_r_1id_ .node .label,#chatgpt-mermaid-_r_1id_ .image-shape .label,#chatgpt-mermaid-_r_1id_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_1id_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_1id_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1id_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1id_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_1id_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1id_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1id_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1id_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_1id_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_1id_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_1id_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_1id_ .icon-shape,#chatgpt-mermaid-_r_1id_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_1id_ .icon-shape p,#chatgpt-mermaid-_r_1id_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_1id_ .icon-shape .label rect,#chatgpt-mermaid-_r_1id_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_1id_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_1id_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_1id_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_1id_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_1id_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_1id_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1id_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_1id_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_1id_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1id_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_1id_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_1id_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1id_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_1id_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_1id_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1id_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_1id_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_1id_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_1id_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .node rect,#chatgpt-mermaid-_r_1id_ .node circle,#chatgpt-mermaid-_r_1id_ .node ellipse,#chatgpt-mermaid-_r_1id_ .node polygon,#chatgpt-mermaid-_r_1id_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_1id_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_1id_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_1id_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_1id_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_1id_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Read projects.jsonValidate project recordsSelect published projectsGenerate project slugsGenerate detail pagesResolve technologies and linksRender shared project layoutGenerate project metadata
Example
When a visitor opens /projects/zap-shift, the application will:

1. Read the zap-shift slug.
2. Find the matching published project.
3. Resolve technology identifiers using technologies.json.
4. Retrieve the image configuration.
5. Display the verified description and features.
6. Display available external links.
7. Hide missing optional sections.
8. Generate the project's SEO metadata.
   If the slug does not exist or the project is unpublished, the visitor will receive the custom 404 page.
   13.2 Project detail page layout
   Section Display condition
   Breadcrumb Always
   Project title Always
   Project category Always
   Project origin When confirmed
   Project summary Always
   Cover image Image or fallback
   GitHub and demo links When supplied and verified
   Project overview When available
   Problem statement When supplied
   Solution When supplied
   Technology stack When records exist
   Key features When records exist
   Personal contributions When confirmed
   Screenshot gallery When screenshots exist
   Technical challenges When supplied
   Learning outcomes When supplied
   Related projects When suitable records exist
   13.3 Adding a new project
   The normal maintenance process will be:
9. Add the new record to projects.json.
10. Reference technology IDs.
11. Add any new technology definitions if needed.
12. Supply project images when available.
13. Set the publication and featured fields.
14. Run content validation.
15. Rebuild and deploy.
    The project listing, category filters, detail page, homepage selection and sitemap will derive from the updated content.

No additional project-specific page file should be necessary. 14. Complete Next.js Folder Structure
This is the proposed final repository architecture.
mirazul-portfolio/
│
├── public/
│ ├── images/
│ │ ├── profile/
│ │ ├── projects/
│ │ ├── companies/
│ │ ├── education/
│ │ └── blog/
│ ├── documents/
│ └── icons/
│
├── src/
│ ├── app/
│ │ ├── layout.tsx
│ │ ├── page.tsx
│ │ ├── globals.css
│ │ ├── loading.tsx
│ │ ├── error.tsx
│ │ ├── not-found.tsx
│ │ ├── sitemap.ts
│ │ ├── robots.ts
│ │ ├── icon.svg
│ │ │
│ │ ├── about/
│ │ │ └── page.tsx
│ │ ├── skills/
│ │ │ └── page.tsx
│ │ ├── projects/
│ │ │ ├── page.tsx
│ │ │ └── [slug]/
│ │ │ └── page.tsx
│ │ ├── experience/
│ │ │ └── page.tsx
│ │ ├── journey/
│ │ │ └── page.tsx
│ │ ├── blog/
│ │ │ ├── page.tsx
│ │ │ └── [slug]/
│ │ │ └── page.tsx
│ │ ├── resume/
│ │ │ └── page.tsx
│ │ ├── contact/
│ │ │ └── page.tsx
│ │ └── api/
│ │ └── contact/
│ │ └── route.ts
│ │
│ ├── components/
│ │ ├── ui/
│ │ │ ├── button.tsx
│ │ │ ├── badge.tsx
│ │ │ ├── card.tsx
│ │ │ ├── input.tsx
│ │ │ ├── textarea.tsx
│ │ │ ├── label.tsx
│ │ │ ├── sheet.tsx
│ │ │ ├── dropdown-menu.tsx
│ │ │ ├── separator.tsx
│ │ │ └── skeleton.tsx
│ │ │
│ │ ├── layout/
│ │ │ ├── header.tsx
│ │ │ ├── footer.tsx
│ │ │ ├── brand.tsx
│ │ │ ├── desktop-navigation.tsx
│ │ │ ├── mobile-navigation.tsx
│ │ │ └── skip-link.tsx
│ │ │
│ │ ├── shared/
│ │ │ ├── container.tsx
│ │ │ ├── section-heading.tsx
│ │ │ ├── page-heading.tsx
│ │ │ ├── social-links.tsx
│ │ │ ├── theme-toggle.tsx
│ │ │ ├── image-fallback.tsx
│ │ │ ├── empty-state.tsx
│ │ │ ├── breadcrumb.tsx
│ │ │ ├── technology-badge.tsx
│ │ │ ├── icon-registry.tsx
│ │ │ ├── back-to-top.tsx
│ │ │ └── reveal.tsx
│ │ │
│ │ ├── projects/
│ │ │ ├── project-card.tsx
│ │ │ ├── project-grid.tsx
│ │ │ ├── project-filters.tsx
│ │ │ ├── project-header.tsx
│ │ │ ├── project-overview.tsx
│ │ │ ├── project-gallery.tsx
│ │ │ ├── project-links.tsx
│ │ │ ├── project-features.tsx
│ │ │ └── related-projects.tsx
│ │ │
│ │ ├── skills/
│ │ │ ├── skill-card.tsx
│ │ │ └── skill-group.tsx
│ │ │
│ │ ├── experience/
│ │ │ ├── experience-card.tsx
│ │ │ └── experience-timeline.tsx
│ │ │
│ │ ├── education/
│ │ │ └── education-card.tsx
│ │ │
│ │ ├── journey/
│ │ │ ├── journey-item.tsx
│ │ │ └── journey-timeline.tsx
│ │ │
│ │ ├── blog/
│ │ │ ├── article-card.tsx
│ │ │ ├── article-grid.tsx
│ │ │ └── article-content.tsx
│ │ │
│ │ ├── resume/
│ │ │ ├── resume-content.tsx
│ │ │ └── resume-download.tsx
│ │ │
│ │ └── contact/
│ │ ├── contact-form.tsx
│ │ ├── contact-information.tsx
│ │ └── form-feedback.tsx
│ │
│ ├── sections/
│ │ └── home/
│ │ ├── hero-section.tsx
│ │ ├── featured-projects.tsx
│ │ ├── experience-section.tsx
│ │ ├── skills-section.tsx
│ │ ├── about-section.tsx
│ │ ├── journey-section.tsx
│ │ ├── articles-section.tsx
│ │ └── contact-section.tsx
│ │
│ ├── data/
│ │ ├── site.json
│ │ ├── profile.json
│ │ ├── about.json
│ │ ├── technologies.json
│ │ ├── skills.json
│ │ ├── experience.json
│ │ ├── education.json
│ │ ├── projects.json
│ │ ├── project-categories.json
│ │ ├── journey.json
│ │ ├── blog.json
│ │ ├── social-links.json
│ │ ├── navigation.json
│ │ ├── home.json
│ │ ├── pages.json
│ │ ├── resume.json
│ │ ├── contact.json
│ │ ├── seo.json
│ │ └── ui.json
│ │
│ ├── lib/
│ │ ├── content/
│ │ │ ├── site.ts
│ │ │ ├── profile.ts
│ │ │ ├── navigation.ts
│ │ │ ├── projects.ts
│ │ │ ├── technologies.ts
│ │ │ ├── skills.ts
│ │ │ ├── experience.ts
│ │ │ ├── education.ts
│ │ │ ├── journey.ts
│ │ │ ├── articles.ts
│ │ │ ├── resume.ts
│ │ │ └── pages.ts
│ │ │
│ │ ├── validation/
│ │ │ ├── shared.ts
│ │ │ ├── profile.ts
│ │ │ ├── projects.ts
│ │ │ ├── skills.ts
│ │ │ ├── experience.ts
│ │ │ ├── education.ts
│ │ │ ├── articles.ts
│ │ │ ├── site.ts
│ │ │ ├── references.ts
│ │ │ └── contact.ts
│ │ │
│ │ ├── server/
│ │ │ ├── email.ts
│ │ │ └── rate-limit.ts
│ │ │
│ │ ├── metadata.ts
│ │ ├── format-date.ts
│ │ └── utils.ts
│ │
│ ├── types/
│ │ ├── shared.ts
│ │ ├── site.ts
│ │ ├── profile.ts
│ │ ├── technology.ts
│ │ ├── skill.ts
│ │ ├── project.ts
│ │ ├── experience.ts
│ │ ├── education.ts
│ │ ├── journey.ts
│ │ ├── article.ts
│ │ ├── navigation.ts
│ │ ├── resume.ts
│ │ ├── contact.ts
│ │ └── seo.ts
│ │
│ └── providers/
│ └── theme-provider.tsx
│
├── scripts/
│ └── validate-content.ts
│
├── tests/
│ ├── content/
│ │ ├── projects.test.ts
│ │ ├── references.test.ts
│ │ └── validation.test.ts
│ └── e2e/
│ ├── navigation.spec.ts
│ ├── projects.spec.ts
│ ├── theme.spec.ts
│ └── contact.spec.ts
│
├── docs/
│ ├── architecture.md
│ ├── content-guide.md
│ ├── deployment.md
│ └── testing.md
│
├── .env.example
├── .gitignore
├── .prettierrc
├── components.json
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
This is the target structure for the completed application. We will introduce these files incrementally as their corresponding functionality is developed. 15. Technical Architecture Decisions
Area Recommended decision Reason
Framework Next.js App Router Page routing, metadata and backend functionality
Language Strict TypeScript Maintainable content and component contracts
Styling Tailwind CSS Responsive, consistent design system
UI foundations Selective shadcn/ui Accessible interactive components
Animation Motion for React Restrained transitions
UI icons Lucide React Consistent interface icons
Technology icons Selected brand SVGs or suitable icon library Accurate technology representation
Theme next-themes Persistent dark and light modes
Validation Zod Runtime JSON and form validation
Content source Local JSON Simple maintenance
Database None initially Portfolio content can be statically generated
Backend Next.js Route Handler Contact form processing
Email Resend, proposed Actual email delivery
Hosting Vercel Target deployment platform
Package management npm Windows-friendly setup and lockfile
Exact stable dependency versions will be established during Phase 2. 16. Image and Empty-State Architecture
Every initial portfolio content image field will remain empty.
Component Fallback
Profile photograph MI monogram
Full-stack project Designed application placeholder
Backend project Abstract API-themed placeholder
Frontend project Typographic project placeholder
Landing page project Minimal layout-themed placeholder
Learning project Code-themed placeholder
Company logo Company initials
Education logo Institution initials
Article cover Text-based article card
Screenshot gallery Hidden when empty
Resume PDF Online resume without download button
These placeholders will be deliberately recognizable as placeholders. They will never be presented as screenshots of completed products. 17. Missing-Information Checklist
17.1 Required for final professional content

- [ ] Current resume PDF.
- [ ] Separate portfolio guide, if one exists.
- [ ] Complete educational background.
- [ ] Degree and institution.
- [ ] Education start and completion dates.
- [ ] Course or professional training history.
- [ ] Approved personal biography.
- [ ] Complete technical skills list.
- [ ] Current learning priorities.
- [ ] Employment type at WebAppick.
- [ ] Professional project publication permissions.
      17.2 Project-specific information
      Project Required confirmation
      Zap Shift Personal or course assignment, individual contribution, completed features
      EventHive Assignment context, actual implementation responsibilities, approved API documentation
      CourseNest Academic context, backend stack, individual contribution
      B11-A12-PH Relationship with CourseNest
      NestJS Authentication Implemented authentication functionality
      Event Management Database Relationship with EventHive
      Coffee Store Relationship between client, server and application repositories
      Dragon News Which version should be presented
      UI projects Strongest completed examples and design attribution
      WebAppick repository Recruitment assessment or professional work
      600 Problem Solving Actual completion status
      17.3 Visual assets
- [ ] Profile photograph.
- [ ] Zap Shift screenshots.
- [ ] CourseNest screenshots.
- [ ] EventHive documentation or approved visual assets.
- [ ] Selected frontend application screenshots.
- [ ] Selected landing page screenshots.
- [ ] Approved company logo, if desired.
- [ ] Resume PDF.
- [ ] Open Graph sharing image.
      17.4 Deployment and contact configuration
- [ ] Production domain.
- [ ] Vercel project configuration.
- [ ] Email delivery provider.
- [ ] Verified sender details.
- [ ] Contact form recipient configuration.
- [ ] Production spam protection and rate limiting.
- [ ] Final external link testing.
      These items do not all need to be resolved before Phase 2. The project foundation can be developed independently.

18. Proposed Visual Direction
    Based on your actual project inventory, I recommend a professional engineering-focused portfolio with a strong combination of typography and project presentation.
    Color system
    Design token Dark mode Light mode
    Page background #080D17 #F8FAFC
    Secondary background #0D1422 #F1F5F9
    Card background #111B2B #FFFFFF
    Primary text #F1F5F9 #0F172A
    Secondary text #B6C2D2 #334155
    Cyan accent #22D3EE #0E7490
    Blue accent #3B82F6 #1D4ED8
    Border #243247 #E2E8F0
    Typography
    Usage Font
    Hero and headings Space Grotesk
    Body and interface text Inter
    Technical labels and code System monospace
    Layout

- Maximum content width of approximately 1200px.
- Two-column desktop hero.
- Three-column desktop project grid.
- Two-column tablet project grid.
- Single-column mobile project grid.
- Generous vertical section spacing.
- Carefully restrained motion.
- Consistent card proportions.
- Clear academic and professional attribution.
  The design should allow the quality of your actual work to carry the portfolio.

19. Phase 2 — Implementation Plan
    Phase objective
    Establish a clean, stable development foundation for the portfolio.

Phase 2 will focus exclusively on the project environment, package configuration and architectural foundation.
19.1 Decisions carried forward

- Next.js App Router.
- Strict TypeScript.
- Tailwind CSS.
- Selective shadcn/ui.
- npm package management.
- JSON-driven content.
- Server Components by default.
- Dark-first theme.
- Separate content and presentation layers.
- Future Vercel deployment.
  19.2 Planned tasks
  Step Task
  01 Inspect the available development environment
  02 Verify supported Node.js and npm versions
  03 Verify compatible stable framework and dependency versions
  04 Initialize the Next.js project
  05 Enable strict TypeScript
  06 Configure Tailwind CSS
  07 Configure import aliases
  08 Configure ESLint
  09 Configure Prettier
  10 Initialize shadcn/ui configuration
  11 Install required foundational dependencies
  12 Create the initial directory structure
  13 Create environment variable documentation
  14 Configure package scripts
  15 Verify the development server
  16 Run type, lint and production build checks
  17 Document Windows and VS Code setup
  18 Report results and remaining issues
  19.3 Planned Phase 2 files
  File Purpose
  package.json Dependencies and scripts
  package-lock.json Reproducible dependency versions
  tsconfig.json Strict TypeScript configuration
  next.config.ts Framework configuration
  eslint.config.mjs Linting configuration
  .prettierrc Formatting rules
  postcss.config.mjs Styling pipeline
  components.json shadcn/ui configuration
  .gitignore Exclude generated files and secrets
  .env.example Required environment variable names
  src/app/layout.tsx Root application layout
  src/app/page.tsx Minimal foundation page
  src/app/globals.css Global styling foundation
  README.md Initial local development instructions
  docs/architecture.md Approved architectural decisions
  19.4 Planned verification
  The following checks will be configured and executed where supported.
  Check Purpose
  npm ci Verify reproducible installation
  npm run dev Verify development startup
  npm run typecheck Verify TypeScript
  npm run lint Verify code quality
  npm run format:check Verify formatting
  npm run build Verify production compilation
  No test will be reported as passing unless it has actually been executed successfully.
  19.5 Outside Phase 2 scope
- Full homepage implementation.
- Final design system.
- Full JSON content population.
- Project detail page implementation.
- Contact form integration.
- Production deployment.
- Final ZIP delivery.
  These remain assigned to their subsequent development phases.
  Suggested Phase 2 Git commit
  chore: initialize Next.js portfolio with strict TypeScript and development tooling

20. Updated Development Roadmap
    Phase Deliverable Status
    01 Information audit, repository research and architecture 🟡 Awaiting approval
    02 Project initialization and tooling ⚪ Pending
    03 JSON content, TypeScript types and validation ⚪ Pending
    04 Design system, typography, themes and placeholders ⚪ Pending
    05 Global layout and navigation ⚪ Pending
    06 Homepage implementation ⚪ Pending
    07 About, Skills, Experience and Journey ⚪ Pending
    08 Detailed repository verification, project filters and detail pages ⚪ Pending
    09 Blog and Resume ⚪ Pending
    10 Contact form and backend ⚪ Pending
    11 SEO, accessibility, responsive testing and optimization ⚪ Pending
    12 Final checks, preview, documentation and downloadable ZIP ⚪ Pending
21. Phase 1 Completion Report
    Completed work

- [x] Reviewed Master Project Prompt.
- [x] Reviewed current professional information.
- [x] Inspected public GitHub profile.
- [x] Reviewed two repository inventory pages.
- [x] Reviewed selected project READMEs.
- [x] Observed selected live applications and API availability.
- [x] Separated professional and educational experience.
- [x] Identified featured project candidates.
- [x] Categorized available project candidates.
- [x] Recommended homepage project selection.
- [x] Designed the 19-file JSON architecture.
- [x] Defined TypeScript interface specifications.
- [x] Proposed the Next.js folder structure.
- [x] Defined website routes and navigation.
- [x] Designed dynamic project detail generation.
- [x] Identified missing information.
- [x] Prepared the Phase 2 implementation plan.
      Remaining limitations
- The separate portfolio guide and resume were unavailable.
- Some repository classifications remain provisional.
- Individual contributions require confirmation.
- Live demonstrations received limited public-page checks.
- Application functionality has not undergone end-to-end testing.
- No source code has been written.
- No project files have been created or modified.
- No packages have been installed.
- No website has been deployed.
  Suggested Phase 1 Git commit
  docs: define portfolio content audit, project taxonomy and application architecture
  This is a suggested future commit once the approved architecture has been recorded in the repository.
  Final Phase 1 Recommendation
  I recommend approving the following architecture.
  Decision Recommendation
  Professional title Aspiring Software Engineer
  Primary positioning Professional frontend experience with growing backend capabilities
  Homepage project 01 Zap Shift
  Homepage project 02 EventHive
  Homepage project 03 CourseNest
  Project organization Technical category, origin and independent featured status
  Content files 19 JSON files
  Application framework Next.js App Router
  Content architecture Typed and validated local JSON
  Project detail pages Dynamically generated from published project records
  Default theme Dark
  Accent colors Cyan and blue
  Typography Space Grotesk and Inter
  Image policy Empty fields with designed fallbacks
  Professional content policy Confirmed information only
  Deployment Vercel
  Final delivery Complete source code, documentation, preview and ZIP
  Phase 1 is ready for your review.

The most important recommendation is to lead with Zap Shift, EventHive and CourseNest. These three projects provide a credible foundation for presenting your frontend experience and growing backend capabilities.

I will wait for your approval before beginning Phase 2.

To proceed, reply with “Approve Phase 1. Start Phase 2.”
