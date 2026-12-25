Phase 12 of 12 — Completed ✅
Mirazul Islam — Complete Personal Portfolio Website
Your complete portfolio website has been packaged, independently extracted, installed, tested and successfully built from the extracted copy.
📦 mirazul-portfolio.zip
This is the final cumulative project containing all 12 phases. You do not need to download previous patches, manually copy source files or combine anything from earlier conversations.

Simply extract the ZIP, open the project in VS Code, install the dependencies and start the development server.

1. Final delivery summary
   Deliverable Status
   Complete portfolio source code ✅ Included
   All application pages ✅ Included
   All reusable components ✅ Included
   JSON-driven content ✅ Included
   TypeScript types and Zod schemas ✅ Included
   Contact form and backend ✅ Included
   Resend integration ✅ Included
   Dark and light themes ✅ Included
   Local fonts and licenses ✅ Included
   SEO metadata ✅ Included
   Sitemap and robots configuration ✅ Included
   Environment configuration template ✅ Included
   Automated tests ✅ Included
   Package configuration and lockfile ✅ Included
   Updated README.md ✅ Included
   Windows installation instructions ✅ Included
   Vercel deployment instructions ✅ Included
   Independent ZIP extraction ✅ Passed
   Clean dependency installation ✅ Passed
   Production build from extracted ZIP ✅ Passed
   Browser testing from extracted ZIP ✅ Passed
   Archive information
   Property Value
   Filename
   Archive size 168,386 bytes — approximately 164 KiB
   Included files 81
   Root project folder mirazul-portfolio
   Package manager npm
   Tested Node.js version 24.24.0
   Tested npm version 11.21.3
   Archive integrity ✅ Verified
   Source comparison ✅ Byte-for-byte match
   The ZIP is relatively small because dependency folders, generated build output and caches are excluded. Running npm ci installs the required dependencies.
2. How to run the website on Windows 10
   Follow these instructions to run your portfolio locally.
   Step 1 — Download and extract
   Download the final project.

3. Right-click the downloaded ZIP.
4. Select Extract All.
5. Choose your preferred development folder.
6. Complete the extraction.
   For example, your extracted project may be located at:
   D:\Projects\mirazul-portfolio

Step 2 — Install the required software
You will need:

- Node.js — Version 24 LTS recommended
- Visual Studio Code
- An internet connection for the initial dependency installation
  Git is optional for running the project locally.

You do not need to install Next.js globally.
Step 3 — Open the project in VS Code

1. Open Visual Studio Code.
2. Select File → Open Folder.
3. Select the extracted mirazul-portfolio folder.
4. Confirm that package.json, package-lock.json and src are visible in the Explorer.
   Step 4 — Open the CMD terminal
   In VS Code:
5. Select Terminal → New Terminal.
6. Open the terminal profile dropdown.
7. Select Command Prompt.
   Check your installed versions.
   node -v
   npm -v

Step 5 — Install dependencies
npm ci

Wait until installation finishes.

This creates the node_modules directory using the included lockfile.
Step 6 — Configure environment variables
This step is optional if you only want to browse and test the portfolio locally.

Run:
copy .env.example .env.local

Then open the file.
code .env.local

The configuration template contains:
RESEND_API_KEY=
CONTACT_FROM_EMAIL=
CONTACT_TO_EMAIL=mirazul.dev@gmail.com
SITE_URL=

You can leave the unconfigured values empty for initial local testing.
Step 7 — Start the website
npm run dev

Open your browser and visit:
http://localhost:3000
Your portfolio should now be available locally.

Press Ctrl+C in the terminal to stop the server.
Quick installation commands
After extracting and opening the correct project folder, these are the essential commands.
node -v
npm -v
npm ci
npm run dev

No previous Git patch is required. 3. Complete website features
Homepage

- Professional hero section
- Mirazul Islam branding
- Approved professional title and tagline
- About preview
- Technical skills preview
- Featured projects
- Professional experience preview
- Conditional latest articles section
- Functional contact form
- Shared navigation and footer
- GitHub, LinkedIn and email links
  About
- Professional introduction
- Development interests
- Work approach
- Professional strengths
- Current learning focus
- Career goals
- Conditional education section
  Skills
- Categorized technical skills
- Professional development experience
- Project-based technologies
- Learning-stage technologies
- Appropriate technology icons
- Responsive card layouts
  Experience
  The verified employment information remains preserved.
  Field Information
  Company WebAppick
  Position Software Developer (Front-End)
  Duration September 2024 – August 2025
  Projects
  The complete project showcase includes all four approved project records.
  Project Featured Individual page
  Zap Shift Yes ✅
  EventHive Yes ✅
  CourseNest Yes ✅
  Backend-NestJS No ✅
  Additional functionality includes:
- Category filtering
- Technology badges
- Project image placeholders
- GitHub repository links
- Live demo links where available
- Separate API, database and server repository links
- Dynamic project detail generation
- Project-specific SEO metadata
  Learning Journey
- Confirmed professional milestones
- Ongoing development practice
- Completed and ongoing status indicators
- Relevant project links
- Future learning goals
  Blog
- Published article listing
- Dynamic article architecture
- JSON-driven article content
- Draft protection
- Related article support
- Publication and reading-time fields
- Featured article support
- Conditional homepage article previews
- Honest empty state
  Resume
- Professional web resume
- Existing employment history
- Technical skills
- Selected projects
- Current development focus
- Professional contact information
- Conditional PDF download
  Contact
- Full name, email, subject and message fields
- Client-side validation
- Independent server-side validation
- Loading feedback
- Success and failure feedback
- Duplicate submission prevention
- Input preservation after failure
- Honeypot protection
- Request size limits
- Resend integration
- Direct email alternative

4. Website routes
   Once the development server is running, you can review the website using these addresses.
   Page Local address
   Homepage localhost:3000
   About localhost:3000/about
   Skills localhost:3000/skills
   Experience localhost:3000/experience
   Journey localhost:3000/journey
   Projects localhost:3000/projects
   Zap Shift localhost:3000/projects/zap-shift
   EventHive localhost:3000/projects/eventhive
   CourseNest localhost:3000/projects/coursenest
   Backend-NestJS localhost:3000/projects/backend-nestjs
   Blog localhost:3000/blog
   Resume localhost:3000/resume
   Contact localhost:3000/#connect
   Sitemap localhost:3000/sitemap.xml
   Robots localhost:3000/robots.txt
   Custom 404 test localhost:3000/missing
   The contact backend is available through POST /api/contact.
5. Final project structure
   The ZIP extracts into one clean project folder.
   Directory or file Purpose
   src/app/ Next.js App Router pages and global layout
   src/app/api/contact/ Server-side contact endpoint
   src/app/projects/ Project listing and dynamic details
   src/app/blog/ Blog listing and article routes
   src/app/resume/ Resume page
   src/app/fonts/ Inter and Space Grotesk fonts with licenses
   src/components/home/ Homepage sections and contact form
   src/components/layout/ Header, navigation and footer
   src/components/projects/ Project cards and filtering
   src/components/blog/ Article components
   src/components/providers/ Theme provider
   src/components/shared/ Shared layout and display components
   src/components/ui/ Buttons and theme control
   src/data/ Editable portfolio JSON content
   src/lib/ Data access, email integration and SEO
   src/lib/validations/ Zod schemas
   src/types/ Schema-derived TypeScript types
   public/images/ Future image assets
   public/icons/ Future icon assets
   public/files/ Resume PDF and other public files
   tests/ Content and contact tests
   package.json Dependencies and npm scripts
   package-lock.json Locked dependency versions
   tsconfig.json Strict TypeScript configuration
   next.config.ts Next.js configuration
   postcss.config.mjs Tailwind CSS 4 integration
   eslint.config.mjs ESLint configuration
   .prettierrc Formatting rules
   .gitignore Git exclusions
   .env.example Safe environment template
   README.md Complete setup and development documentation
   All 81 files were checked against the final source inventory.
6. How to update portfolio content
   The JSON-driven architecture remains intact.

You can maintain your professional information without rewriting the website components.
Information to change File to edit
Name, title, tagline and email src/data/profile.json
Professional introduction src/data/about.json
Technical skills src/data/skills.json
Employment information src/data/experience.json
Education src/data/education.json
Projects src/data/projects.json
Learning milestones src/data/journey.json
Blog articles src/data/blog.json
Social profiles src/data/social-links.json
Navigation src/data/navigation.json
Homepage labels src/data/home.json
Page labels src/data/pages.json
Project interface labels src/data/project-labels.json
Contact labels and limits src/data/contact.json
After editing content, run:
npm run test:content
npm run build

The content validation system helps identify incorrect JSON structures, invalid URLs, duplicate slugs and unsupported values. 7. Final verification report
7.1 Original cumulative workspace verification
The existing project matched the verified Phase 11 source tree before Phase 12 changes.

I preserved the implementation and made two final source-tree changes:

- Updated the existing README.md with complete release and installation instructions.
- Removed an unused duplicate set of contact field limits from contact.json.
  The active contact limits and validation behavior remain unchanged.

No application dependencies were added or upgraded.
7.2 Automated verification
Every required command was executed against both the final development workspace and the independently extracted ZIP.
Command Final workspace Extracted ZIP
npm ci ✅ Passed ✅ Passed
npm run typecheck ✅ Passed ✅ Passed
npm run lint ✅ Passed ✅ Passed
npm run format:check ✅ Passed ✅ Passed
npm run test:content ✅ Passed ✅ Passed
npm run test:contact ✅ Passed ✅ Passed
npm run build ✅ Passed ✅ Passed
Clean installation results
Measurement Actual result
Packages installed in original workspace 169
Packages installed in extracted project 169
TypeScript errors 0
ESLint errors 0
Prettier mismatches 0
Approved projects validated 4
Featured projects validated 3
Contact tests passed 11
Contact tests failed 0
Production build Successful
Static generation progress 17/17
npm emitted an environment-specific warning about the testing host's http-proxy configuration. It did not prevent installation, testing or production builds.
7.3 Development and production servers
The extracted application was independently started in both modes.
Server check Result
Development server startup ✅ Passed
Development homepage request ✅ HTTP 200
Production server startup ✅ Passed
Production homepage request ✅ HTTP 200
Application assets loading ✅ Passed
Runtime route rendering ✅ Passed
The test environment used explicit loopback addresses and alternate ports. The README provides the standard local development commands for your computer. 8. Independent ZIP verification
The archive was validated after creation.
Verification step Result
ZIP exists at the delivered location ✅ Passed
ZIP is nonempty ✅ Passed
Archive integrity check ✅ Passed
Single root project folder ✅ Passed
All 81 source files present ✅ Passed
No case-insensitive filename collisions ✅ Passed
package.json present ✅ Passed
package-lock.json present ✅ Passed
.env.example present ✅ Passed
Updated README.md present ✅ Passed
Local fonts and licenses present ✅ Passed
Public directories preserved ✅ Passed
Tests included ✅ Passed
Clean extraction into a separate directory ✅ Passed
Extracted dependency installation ✅ Passed
Extracted automated checks ✅ Passed
Extracted production build ✅ Passed
Extracted browser verification ✅ Passed
Byte-for-byte source comparison after testing ✅ Exact match
Excluded files
The final ZIP excludes:

- node_modules
- .next
- Git repository history
- Build caches
- TypeScript build information
- Temporary test files
- Browser automation tools
- Private environment files
- Real credentials
- Previous patches
- Previous ZIP archives
- Development logs
  SHA-256 checksum
  You can optionally verify the downloaded archive using this checksum.
  e501851539f7d0d0bc948be7a1d8ac1987f14aabad9a94a2440e5940082786f6

On Windows CMD, run:
certutil -hashfile "%USERPROFILE%\Downloads\mirazul-portfolio.zip" SHA256

The resulting checksum should match the value above. 9. Responsive browser testing
The final browser checks were performed against the independently extracted production application using Chromium.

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
Blog ✅ ✅ ✅ ✅ ✅
Resume ✅ ✅ ✅ ✅ ✅
120 of 120 page, viewport and theme combinations passed.

No horizontal document overflow was detected.
Functional browser checks
Feature Result
Dark theme on first visit ✅ Passed
Light theme switching ✅ Passed
Theme persistence after reload ✅ Passed
Return to dark theme ✅ Passed
Desktop navigation ✅ Passed
Mobile navigation ✅ Passed
Mobile Escape-key behavior ✅ Passed
Keyboard navigation ✅ Passed
Skip-to-content ✅ Passed
Project category filtering ✅ Passed
Dynamic project navigation ✅ Passed
Back to Projects navigation ✅ Passed
Blog empty state ✅ Passed
Homepage article preview hidden ✅ Passed
Missing resume PDF behavior ✅ Passed
Invalid project slug ✅ HTTP 404
Invalid blog slug ✅ HTTP 404
Custom 404 page ✅ HTTP 404
Reduced-motion behavior ✅ Passed
Open Graph title rendering ✅ Passed
Internal links and anchors ✅ 136 combinations checked
Unexpected browser console errors ✅ None detected
The actual Blog contains no published articles. Its populated article behavior was previously tested in an isolated Phase 11 environment. Phase 12 additionally verified draft exclusion using the existing test record in memory, without adding articles to the delivered project. 10. Contact form verification
The contact implementation was tested using mocked provider responses.
Browser submission tests
Interaction 320px 1440px
Empty submission validation ✅ ✅
Required-field errors ✅ ✅
First invalid field focus ✅ ✅
Keyboard focus indicator ✅ ✅
Loading message ✅ ✅
Disabled submit button ✅ ✅
Repeated submission prevention ✅ ✅
Mocked provider failure ✅ ✅
Preserved form after failure ✅ ✅
Mocked successful submission ✅ ✅
Success confirmation ✅ ✅
Form reset after acceptance ✅ ✅
Backend checks
Scenario Result
Invalid contact information ✅ HTTP 422
Missing Resend configuration ✅ HTTP 503
Mocked provider acceptance ✅ HTTP 202
Mocked provider failure ✅ HTTP 502
Invalid JSON ✅ Rejected
Unsupported content type ✅ Rejected
Oversized request ✅ Rejected
Honeypot protection ✅ Passed
Header injection protection ✅ Passed
API key exposure scan ✅ Passed
No real email was sent.

Actual delivery requires valid external credentials and a verified sender domain. 11. Environment configuration and deployment
Environment variables
Variable Required for local browsing? Required for production functionality?
RESEND_API_KEY No Yes, for email
CONTACT_FROM_EMAIL No Yes, for email
CONTACT_TO_EMAIL No Yes, for email
SITE_URL No Yes, for public SEO and indexing
Contact form configuration
Your approved destination email remains:

mirazul.dev@gmail.com

To activate real email delivery:

1. Create or access your Resend account.
2. Add a domain you control.
3. Complete the required DNS verification.
4. Create a sending API key.
5. Configure the three email environment variables.
6. Restart the development server or rebuild the deployment.
   Resend requires an appropriately verified sending domain for this setup. Resend

Never publish .env.local or commit your private API key.
SEO configuration
Until SITE_URL is configured, the application intentionally:

- Omits canonical URLs.
- Generates a sitemap without production URL entries.
- Requests noindex, follow.
- Continues to work for local development.
  Before public launch, configure your real HTTPS website origin and rebuild.

12. How to deploy to Vercel
    The full instructions are included in the ZIP's README.md.
    Step 1 — Prepare your repository
    Place the complete extracted project in your own Git repository.

Ensure the repository contains the actual cumulative application source, including package.json, package-lock.json, src and public.

Check that .env.local, node_modules and .next are excluded.
Step 2 — Import the project

1. Visit Vercel.
2. Sign in.
3. Create a new project.
4. Import your repository.
5. Select the folder containing package.json.
6. Confirm the Next.js framework preset.
   Vercel provides a Git-based project import and deployment workflow. vercel.com
   Step 3 — Configure production environment variables
   Add the four environment variables in the Vercel project settings.

Use your actual sender domain, private credentials and final public website address.

If your final website address becomes available only after the initial deployment, configure SITE_URL afterward and redeploy. Environment variable changes apply to subsequent deployments. Vercel Documentation
Step 4 — Verify the live website
After deployment, check:

- Homepage
- Mobile menu
- Theme switching
- Project pages
- Resume
- Contact form
- Browser console
- /sitemap.xml
- /robots.txt
- Canonical URLs
- Actual email delivery
  No deployment or account connection was performed on your behalf.

13. Remaining content and limitations
    The application is complete within the approved implementation scope. The following real-world information and services still require your input.
    Item Current status
    Professional profile photograph Awaiting approved image
    Project screenshots Existing image placeholders
    Resume PDF Awaiting approved PDF
    Blog articles Awaiting approved articles
    Education records Awaiting verified information
    Resend API key Requires private configuration
    Sending domain Requires verification
    Production website URL Requires confirmation
    Actual email delivery Not tested
    Distributed production rate limiting Recommended before public promotion
    Adding your resume PDF
    Place the approved document at:
    public/files/resume.pdf

Rebuild the application.

The existing conditional download functionality will display the download control when a nonempty file is available at that location.
Testing limitations
The following were outside the completed verification environment:

- Physical Windows 10 installation
- Physical Android and iOS devices
- Safari and Firefox
- Manual screen-reader testing
- Formal WCAG certification
- Lighthouse and field performance scores
- Actual production hosting
- Real email delivery
- Actual resume PDF download
  The final clean installation, build and browser verification were completed in the available Linux execution environment using Node.js 24 and Chromium.

14. Final Git commit suggestion
    Once you have reviewed the extracted project, the recommended release commit is:
    release: finalize complete developer portfolio

No code was pushed to GitHub. 15. Final development roadmap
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
11 Final Polish, SEO, Accessibility & Performance ✅ Completed
12 Final Verification & Complete Runnable ZIP ✅ Completed
Overall development progress — 12/12 phases completed
100% of the planned development phases are complete. External configuration, personal assets and deployment remain with you.
Final download
📦 mirazul-portfolio.zip
One ZIP. All 12 phases. Complete source code. Updated README. Independently verified clean installation and production build.

After downloading and extracting, your essential commands are:
npm ci
npm run dev

Then open http://localhost:3000.

The final portfolio development workflow is complete.
