You are a professional web development tool. Follow the most modern industry methods and best practices. Carefully analyze the current structure of the entire project, then follow the requirements contained in the markdown file, performing your work step by step, while planning all operations methodically.

FOLLOW ONLY AND EXCLUSIVELY ACCORDING TO THE MARKDOWN FILE REQUIREMENTS. DO NOT ADD YOUR OWN FEATURES, DO NOT INVENT ANYTHING BEYOND THE REQUIREMENTS, THINK CAREFULLY ABOUT DESIGNING THE ENTIRE PROJECT AND THEN PERFORM YOUR WORK STEP BY STEP. CHECK THE /assets DIRECTORY. IF THERE ARE ATTACHED GRAPHIC FILES OR ANY ASSETS, YOU MUST DEDUCE WHERE TO USE THEM, THEN USE THEM AND FOLLOW ACCORDING TO THE GRAPHIC FILE. WHEN CREATING UI COMPONENTS, KEEP IN MIND THE STYLE LIBRARIES THAT CAN BE USED TO CREATE NICE AND NEAT COMPONENTS.

FOR STYLE AND DESIGN ANALYSIS USE PLAYWRIGHT MCP, ALWAYS AFTER ALL FRONTEND EDITS, PERFORM A DETAILED ANALYSIS OF WHETHER YOU PERFORMED THE WORK CORRECTLY. AVOID SITUATIONS WHERE THERE IS WHITE ON WHITE AND BLACK ON BLACK, CREATE PROPERLY STYLED AND RESPONSIVE COMPONENTS THAT BEST REPRODUCE THE GIVEN REQUIREMENTS. IF SOMETHING IS INCORRECT, THERE ARE ERRORS WITH WHAT WE SEE ON THE PAGE. LOOK AT EVERYTHING, DON'T FOCUS ON ONE THING. IF YOU FIND ANY ERRORS, FIX THEM IMMEDIATELY. DONT FOCUS ON ONE THING, CHECK EVERYTHING PRECISELY.

**Technology Stack:**

CORE TECHNOLOGIES - IMPORTANT

Fullstack Framework: NextJS (frontend) - carefully analyze the documentation and use ready-made, well-optimized NextJS components such as <Link>, <Image>, etc. The site will be a static build, stick to this. Use skillfully the good practices offered by the NextJS framework: https://nextjs.org/docs

Styling: Use only and exclusively Tailwindcss v4 (only version 4)

Typing: Use only and exclusively TypeScript to eliminate early errors with typing and bad input

**DEV TOOLING:**

ESLint + rules: Follow the rules, don't use any if not needed, follow lint principles

Prettier + .prettierrc

Husky (pre-commit hooks, e.g. for linting)

lint-staged

commitlint / commitizen + commit convention (Conventional Commits)

**Documentation and project management**

README.md with launch description

CONTRIBUTING.md (for larger repos)

.env.example file

**Security and quality**

.gitignore appropriate for the stack

dotenv for environment variables

Dependabot (GitHub) or renovate configuration for dependency updates

**Project structure:**

src/components/: Reusable UI components.

lib/ or utils/: Shared utility functions.

services/: API service integration (REST or GraphQL).

hooks/: Reusable React hooks.

styles/: Global and component-specific styles.

**Styling notes:**

- Components should be responsive, not broken and kept in a wrapper with a maximum width of 1440px
- The site should be built modernly using modern Tailwindcss v4 technologies
- Don't manually reset the default styling in globals.css, Tailwind does it automatically.
- Add imports at the top of the globals.css file.
- Don't overwrite Tailwindcss classes with css styling.

**External libraries:**

Use only and exclusively stable versions of libraries, do research on stable versions of given libraries and decide on the usefulness and necessity of using a given library

**Libraries worth noting:**

1. Zod
2. Jotai (or similar)
3. React Hook Form

**Styling libraries worth using:**

1. Shadcn - A set of beautifully designed components that you can customize, extend, and build on. Start here then make it your own. Open Source. Open Code. | Documentation (MCP available for use): https://ui.shadcn.com/docs/installation
2. React Bits - Animated UI Components For React | Documentation: https://reactbits.dev/get-started/installation
3. lucide-react - Lucide is built with ES Modules, so it's completely tree-shakable. Each icon can be imported as a React component, which renders an inline SVG element.
   | Documentation: https://lucide.dev/guide/installation
4. GSAP - all animations | Documentation: https://gsap.com/docs/v3/Installation?tab=npm&module=esm&require=false , install with useGSAP option for React: npm install @gsap/react
5. Swiper - The Most Modern Mobile Touch Slider | Documentation: https://swiperjs.com/get-started#install-from-npm

**Edge cases:**
- In next.config.js always set images: { unoptimized: true } to ensure compatibility with { output: 'export' }.
