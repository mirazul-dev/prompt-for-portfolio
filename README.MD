Mirazul Islam portfolio
Minimal Next.js App Router starter. The homepage contains six sections inside the shared layout. Unknown URLs show a basic 404.
Windows 10 and VS Code
Install Node.js 24 with npm and VS Code. Open the portfolio folder containing package.json in VS Code. In Terminal > New Terminal choose Command Prompt. Run these lines one at a time.
node -v
npm -v
npm ci
npm run dev
Open localhost or the local URL printed by Next.js. Check /missing for the 404. Stop the server with Ctrl+C before building. No environment file or API keys are required.
Quality checks
npm run typecheck
npm run lint
npm run format:check
npm run build
npm start
Typecheck generates route types before running strict TypeScript. ESLint uses TypeScript recommendations and the Next.js Core Web Vitals plugin. Use npm run format to fix formatting. Run npm start only after a successful build.
Structure

- src/app contains Server Components and the global Tailwind 4 theme tokens. The default is dark.
- src/data contains JSON content. Update profile.json to change the displayed identity. Keep missing images empty.
- @/ resolves to src/. Shared components, configuration, utilities and types have reserved folders.
- public holds future static assets. Hidden .gitkeep files preserve empty folders.
- Keep package-lock.json with package.json. Use npm ci for repeatable installation.
- Next.js generates next-env.d.ts and .next locally. Git ignores generated files.
  The theme control uses CSS transitions and Lucide icons. No email provider or deployment is configured.
  Phase 3 — JSON Architecture, TypeScript Types & Zod Validation
  The server now validates eight local JSON documents before rendering. The homepage and layout use the validated profile. The placeholder design and 404 remain unchanged.
  Folder structure
- src/app/ contains layout.tsx, page.tsx, not-found.tsx and globals.css.
- src/data/ contains the eight files below.
- src/lib/validations/index.ts defines Zod schemas and file-aware error reporting.
- src/types/index.ts exports types inferred from the schemas using z.infer, including Project for one record and Projects for the array.
- src/lib/data/index.ts imports and parses each document once per module load. Treat the returned values as read-only.
- tests/content.ts and tests/tsconfig.json run checks with TypeScript and Node. Generated test files stay under .next.
- public/{images,icons,files}, src/config remain reserved.
  Content guide
  File Shape Access
  profile.json Name, title, tagline, email, country and optional image getProfile()
  about.json Introduction, journey paragraphs, interests, strengths and goals getAbout()
  skills.json Categories with name, usage and skill names getSkills()
  experience.json Jobs with dates, responsibilities and technologies getExperience()
  education.json Array of institution and degreeOrCourse records with optional program, dates, status and result getEducation()
  projects.json Array with name, slug, summary, category, origin, technologies, featured flag and optional details, links, image, features and contributions getProjects()
  journey.json Milestones with title, description, optional date and technologies getJourney() or getLearningMilestones()
  social-links.json Array of label, URL and optional icon records getSocialLinks()
  Edit JSON in src/data, then run npm run test:content. Keep all records suitable for public use. Featured selects records in file order. It is independent of project origin. EventHive is an assignment, and its API URL is separate from a web demo. Professional skills cover frontend work only.
  Example for a Server Component
  import { getFeaturedProjects, getProjectBySlug } from "@/lib/data";
  import type { Project } from "@/types";

const featured: Project[] = getFeaturedProjects();
const selected: Project | undefined = getProjectBySlug("zap-shift");
Unknown slugs return undefined. Check the result before accessing its properties. Import the data module on the server and pass only needed fields to future interactive components.
Validation and limitations
Use YYYY-MM for known dates. Leave optional dates and links blank or omit them. Use HTTP(S) URLs, unique lowercase hyphenated slugs and descriptive alt text when supplying images. Local images can use paths starting with a single slash. An invalid field stops loading with a file and path such as projects.json.0.slug. Malformed JSON fails during import before Zod runs.

No education details, project images, individual contributions or backend learning dates were confirmed. Zap Shift and CourseNest origins remain unconfirmed. URL validation checks syntax only. No remote sync was performed because Git could not verify the GitHub certificate. The local Phase 2 files served as the baseline.
Verification

- npm ls --depth=0 confirmed installed dependencies. No reinstall was necessary.
- npm run typecheck, npm run lint, npm run format:check and npm run build passed.
- npm run test:content passed for eight imports, four projects, three featured entries, slug lookups, invalid fields, duplicate slugs, dates and empty values.
- npm start -- --hostname 127.0.0.1 -p 3148 served the existing identity at / (200) and return link at /missing (404). Stop the server with Ctrl+C.
  Suggested commit: feat: add typed JSON content architecture and Zod validation
  Phase 4 — Design System & Theme Management
  The dark-first foundation uses calm surfaces, readable text and restrained cyan accents. The placeholder is still the only home content, with a reusable theme switch.
  Color tokens
  Tailwind 4 exposes these CSS variables as utilities such as bg-card, text-muted and border-border. Edit src/app/globals.css to change either palette.
  Token Dark Light
  background #080D17 #F8FAFC
  secondary #0D1422 #EEF3F8
  card #111B2B #FFFFFF
  foreground #F1F5F9 #0F172A
  muted #B6C2D2 #475569
  accent #22D3EE #0E7490
  on-accent #080D17 #FFFFFF
  brand #3B82F6 #1D4ED8
  border #29374A #D3DEE9
  control #73849B #718097
  Use brand blue for decoration, accent for text and focus, and on-accent on filled buttons. Use control for interactive outlines and border for subtle dividers.
  Typography and responsive layout
  Next.js local fonts preload two Latin variable WOFF2 files with adjusted fallback metrics and swap display. Inter 400 supplies body text (16–18px at standard settings, line height 1.65). Space Grotesk 600 supplies headings (line height 1.2). H1 scales from 36 to 60px, H2 from 28 to 44px, H3 from 22 to 28px. Smaller headings use 20, 18 and 16px. Arial and generic sans-serif are fallbacks.

Use mobile-first Tailwind defaults. Container uses 20px side padding, 24px from sm (40rem) and 32px from lg (64rem), with up to 1200px of content. section-spacing scales block padding from 3.5rem to 7rem.
Structure and reusable components

- src/app/globals.css defines the tokens, typography, spacing and focus treatment.
- src/app/layout.tsx loads fonts and the provider. src/app/page.tsx renders the toggle.
- src/app/fonts/ holds Inter and Space Grotesk and their licenses.
- src/components/providers/theme-provider.tsx wraps next-themes.
- src/components/ui/theme-toggle.tsx uses a native button, visible action label and decorative sun/moon icons.
- src/components/ui/button.tsx supports primary, secondary and outline, native disabled and optional decorative icon. Supply visible children or an aria-label when icon-only.
- src/components/shared/container.tsx provides centered gutters.
- src/components/shared/section-heading.tsx renders an h2 with optional eyebrow and description.
- src/components/shared/image-placeholder.tsx reserves wide (16:9), standard (4:3), portrait (4:5) or square space. A missing or failed source shows a neutral icon and optional label.
- src/data, src/lib, src/types and tests retain Phase 3 content and validation.
  Example usage inside a future section with an existing project record:
  import { ImagePlaceholder } from "@/components/shared/image-placeholder";

<ImagePlaceholder
  image={project.image}
  ratio="wide"
  label="Screenshot unavailable"
/>;
Add a real image under public/images and set its JSON src to /images/filename.webp with descriptive alt text. External HTTP(S) sources bypass Next image optimization. No real photos or screenshots are included.
Preferences and accessibility
Dark is the base CSS palette. The next-themes startup script sets data-theme on html before hydration. With no saved choice, the browser's color scheme decides, so a light browser starts light. A manual selection stores light or dark under portfolio-theme in localStorage and overrides the system on subsequent visits. Clear that key to follow the system again. Persistence requires browser storage.

The toggle uses CSS to expose the correct action without waiting for a mounted state. Tab exposes a 3px focus outline. Enter or Space activates the control. Buttons have 44px minimum targets. Color transitions last 150ms only when reduced motion is off.
Dependencies and verification
Reused Next.js, next-themes 0.4.6, Lucide React and Tailwind 4. No app dependencies changed. Local font files were extracted using npm pack from @fontsource-variable/inter 5.3.2 and @fontsource-variable/space-grotesk 5.3.1. No runtime font service is needed.

- npm ls --depth=0 verified the installation. npm run format formatted the changed files.
- npm run typecheck initially flagged a possibly missing image object. An explicit guard fixed it.
- npm run typecheck, npm run lint, npm run format:check, npm run test:content and npm run build passed. The content checks retained four records and three featured projects.
- npm start -- --hostname 127.0.0.1 -p 3151 and local Chromium automation verified the home page, 404 return link, both fonts, dark and light system preferences, keyboard focus, Enter and Space, saved preferences on reload, and reduced motion. No opposite-theme frame appeared in sampled reloads. No horizontal overflow at 320, 375, 768 or 1440px.
- Minimum measured text contrast across foreground, muted and accent on the three surfaces plus filled button text was 9.56:1 dark and 4.80:1 light. Control outlines exceeded 3:1.
- A temporary test route verified disabled state, empty and failed image fallback, and square and wide proportions. It was removed before final delivery.
  Testing used headless Chromium, not physical devices or all browsers. Frame sampling cannot rule out flashes on every device. GitHub certificate verification failed, so this work uses the local Phase 3 baseline.

Suggested commit: feat: establish portfolio design system and theme management
Phase 5 — Global Layout & Navigation
The root layout keeps the existing fonts, metadata and ThemeProvider. It owns the header, skip link, one focusable main with Container and section-spacing, and the footer. Future pages should return their content without a second main.
Files and behavior

- Added src/components/layout/header.tsx and footer.tsx as Server Components. getProfile supplies the name, tagline and email. getSocialLinks supplies the footer links. Copyright uses the build year, so rebuild in January.
- Added src/components/layout/navigation.tsx as a client disclosure using the current pathname, an underlined aria-current link and a native menu button. Below 48rem it closes on selection, Escape, outside pointer interaction, focus leaving the group or crossing the breakpoint. Escape restores trigger focus.
- Added src/data/navigation.json as a shared list for both widths. Home opens / and Contact targets #contact on the current page. Add future destinations only when their routes exist. This small static list is imported directly, separate from the eight validated content documents.
- Updated src/app/layout.tsx, page.tsx and not-found.tsx to share landmarks. Updated src/components/ui/theme-toggle.tsx to use compact icons with screen-reader labels. Theme preference and reduced-motion rules remain unchanged.
- Updated README.md. No application dependencies changed.
  Windows and VS Code
  Open the Phase 4 project in VS Code and choose Command Prompt. Save the patch in Downloads. Review git status and preserve local work. Stop if the check reports a conflict.
  git status
  git apply --check "%USERPROFILE%\Downloads\portfolio-phase5.patch"
  git apply "%USERPROFILE%\Downloads\portfolio-phase5.patch"
  npm run typecheck
  npm run lint
  npm run format:check
  npm run test:content
  npm run build
  npm start
  Run npm ci before testing if dependencies are missing. Visit / and /missing. Use Tab, Enter and Escape on mobile, select Contact then Home, switch themes and reload. Stop with Ctrl+C.
  Verification and limits
  All five npm checks passed, including four projects and three featured records. Production Chromium checks passed at 320, 375, 768, 1024 and 1440px in both themes. Header and footer links and buttons stayed within the viewport and at least 44px high. No document overflow or uncaught page errors appeared. The skip link, disclosure keyboard focus, Escape, link selection, active state, 200/404 responses, JSON destinations, reduced motion and theme persistence passed. Minimum tested text contrast was 9.56:1 dark and 4.80:1 light. Tests used temporary browser automation, not physical devices. External profile availability was not tested. GitHub certificate verification failed. The local baseline was restored from saved patches.

Suggested commit: feat: implement global portfolio layout and navigation
Phase 6 — Homepage Implementation
src/app/page.tsx composes six Server Component sections within the Phase 5 shell. The existing local fonts, Container, SectionHeading, ImagePlaceholder, focus styles, motion preferences and theme provider remain in use.

- src/components/home/hero-section.tsx reads the profile, About introduction and social links. A decorative, static SVG wireframe occupies the visual area. View Projects jumps to #projects and Contact Me to #connect.
- src/components/home/previews.tsx contains the About paragraph with a link to #experience, skills grouped by usage, featured project grid, latest listed job and email invitation. Existing validated helpers supply personal content. Keep the most recent job first.
- src/components/projects/project-card.tsx uses Project records, real repository and demo URLs and the existing placeholder. Supply image.src and image.alt in projects.json to replace missing media. The API endpoint is not a web demo.
- src/data/home.json supplies interface copy. src/data/navigation.json links to live sections including /#about until standalone pages exist. Header Contact still targets the shared footer.
- src/components/layout/navigation.tsx uses the compact menu below 64rem. Hero columns start at 48rem. Project cards use one, two and three columns at the base, sm and lg widths. Skills stack below lg.
- src/data/social-links.json, src/lib/validations/index.ts and src/lib/data/index.ts support optional visible:false for unavailable links. Upwork returned HTTP 403, so its supplied URL remains stored but hidden pending confirmation. Remove the flag after verification.
  Windows CMD in VS Code
  Open the Phase 5 root, preserve local changes and download the patch to Downloads. Stop on a failed compatibility check. No dependencies changed. Run npm ci first if node_modules is missing.
  git status
  git apply --check "%USERPROFILE%\Downloads\portfolio-phase6.patch"
  git apply "%USERPROFILE%\Downloads\portfolio-phase6.patch"
  npm run typecheck
  npm run lint
  npm run format:check
  npm run test:content
  npm run build
  npm start
  Visit http://localhost:3000 and /missing. Tab through controls, use Enter and Escape on mobile, follow section links, switch themes and reload. Stop with Ctrl+C.
  Verification and limits
  All five npm checks passed, including four projects and three featured records. Production Chromium automation checked 320, 375, 768, 1024 and 1440px in both themes. No horizontal document overflow, homepage console errors or uncaught exceptions were detected. Tests covered six sections, title, card names, stacks and destinations, anchors, mailto address, footer links, skip focus, mobile disclosure, keyboard controls, theme persistence and reduced motion. Text token contrast minima were 9.56:1 dark and 4.80:1 light. Only the deliberate missing route and its Next.js data request logged 404 responses. All displayed external HTTP links returned 200 during checks. HTTP status does not verify authentication, email delivery or full demo workflows.

The local baseline matched the saved Phase 5 patch. GitHub certificate verification prevented remote comparison. Tests used Chromium emulation, not physical Windows or mobile devices. Real screenshots remain pending. No deployment or separate pages were added.

Suggested commit: feat: implement responsive portfolio homepage
Phase 7 — About, Skills, Experience and Learning Journey
Four static App Router pages reuse the global layout, local fonts, theme tokens and validated data. No dependency changes. The homepage previews remain available.

- src/app/about/page.tsx uses profile, about, skills and education. The work examples reflect existing frontend responsibilities. Education stays hidden while empty.
- src/app/skills/page.tsx groups skills by usage with text and decorative Lucide icons. It reuses usage labels from home.json.
- src/app/experience/page.tsx renders each employment record with month ranges, responsibilities and documented technologies.
- src/app/journey/page.tsx combines milestone status, featured project summaries and goals. A reached milestone means the event occurred. Backend practice remains ongoing.
- src/components/shared/page-intro.tsx provides PageIntro, Tags and Month. src/data/pages.json holds interface labels. The new about.approach and about.practice fields and journey milestone status (completed or ongoing) are validated in src/lib/validations/index.ts. Existing inferred types and getters pick up these changes.
- src/data/navigation.json points to /about, /skills, /experience and /journey. Projects remains /#projects and Contact leads to the shared footer.
  Cards and timelines stack on small screens. Skill groups use three columns from 1024px. A single h1, descriptive headings, native links, text status labels and visible focus preserve keyboard and reduced-motion support.
  Windows CMD in VS Code
  Open the existing Phase 6 folder. Save the patch in Downloads. Preserve local work and stop if the compatibility check fails. Use npm ci if dependencies are absent.
  git status
  git apply --check "%USERPROFILE%\Downloads\portfolio-phase7.patch"
  git apply "%USERPROFILE%\Downloads\portfolio-phase7.patch"
  npm run typecheck
  npm run lint
  npm run format:check
  npm run test:content
  npm run build
  npm start
  Visit http://localhost:3000 and follow the four new links. Test Tab, Enter, Escape and changing themes before reloading. Stop with Ctrl+C.
  Phase 7 verification and limitations
  TypeScript, ESLint, Prettier, content validation and the production build passed. All four routes were statically generated. Chromium checked each page at 320, 375, 768, 1024 and 1440px in dark and light themes. All 40 combinations loaded without horizontal overflow. Checks covered heading order, icon geometry, image loading, active navigation, keyboard focus, mobile menu controls, reduced motion and theme persistence. Navigation tests at 375 and 1024px included Projects and Contact. No unexpected browser errors appeared. The missing route returned HTTP 404.

The workspace matched the saved Phase 6 baseline. A certificate error blocked comparison with GitHub. Physical devices, Windows and other browser engines remain untested. The supplied data does not document a personal origin story, academic qualifications or Programming Hero progress, so these details remain omitted.

Suggested commit — feat: implement about skills experience and journey pages
Development roadmap

- Phase 1 — Completed
- Phase 2 — Completed
- Phase 3 — Completed
- Phase 4 — Completed
- Phase 5 — Completed
- Phase 6 — Homepage Implementation — Completed
- Phase 7 — About, Skills, Experience and Journey — Completed
- Phase 8 — Projects and dynamic details — Awaiting approval
