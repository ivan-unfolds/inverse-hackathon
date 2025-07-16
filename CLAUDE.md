# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Plan and Review

Before you start working, write a plan to `.claude/tasks/TASK_NAME.md`.  
The plan should be a detailed description of the changes you will make and the reasoning behind them.

When unsure about implementation details, ALWAYS ask the developer. Do not make assumptions about business logic, user requirements, or architectural decisions.

If you need more information before making the plans, please ask the develoeper all the questions you need.

Once you have written the plan, **stop and ask me to review it**.  
Do not continue until I have reviewed and approved the plan.

After I have approved the plan, continue with the work.  
You may update the plan as you work.

Once you are done with your work, append a **review** to the same file.  
The review should be a detailed description of the changes you made and the reasoning behind them.  
It should also serve to help me perform the final code review.

If I ask you to start working on a new task during our session, then create a separate

`.claude/tasks/TASK_NAME.md` file for the new task and repeat the process.

## Rules

- Always follow the plan and review process.

## Repository Purpose

This repository is designed to convert Figma designs into coded React components. The primary workflow involves:

1. **Figma Analysis**: Using Figma MCP tools to analyze Figma designs and extract component specifications
2. **Component Creation**: Converting Figma designs into TypeScript React components with proper styling
3. **Component Integration**: Adding new components to the components directory and displaying them in `page.tsx`
4. **Component Showcase**: Each component in `page.tsx` should be clearly marked with comments indicating which component is being displayed

## Project Overview

This is a Next.js 15 application bootstrapped with `create-next-app`, using the App Router architecture. The project is written in TypeScript and uses React 19.

## Common Development Commands

- `npm run dev` - Start development server with Turbopack (opens on localhost:3000)
- `npm run build` - Build application for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint for code quality checks

## Architecture and Structure

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript with strict mode enabled
- **Styling**: Tailwind CSS v4 with PostCSS
- **Fonts**: Geist Sans and Geist Mono from Google Fonts
- **Entry Point**: `src/app/layout.tsx` (root layout)
- **Main Page**: `src/app/page.tsx` (component showcase page)
- **Components**: `src/components/` (directory for all Figma-converted components)
- **Styling**: `src/app/globals.css` (global styles with CSS variables)

## Key Configuration Files

- `tsconfig.json` - TypeScript configuration with path mapping (`@/*` → `./src/*`)
- `eslint.config.mjs` - ESLint configuration using Next.js core-web-vitals and TypeScript rules
- `next.config.ts` - Next.js configuration (currently minimal)
- `postcss.config.mjs` - PostCSS configuration for Tailwind CSS
- `tailwindcss` - Uses Tailwind CSS v4 with inline theme configuration

## Component Development Workflow

### 1. Initial Figma Analysis Phase

- Use `mcp__figma-dev-mode-mcp-server__get_code` to get the component structure and generated code
- Use `mcp__figma-dev-mode-mcp-server__get_image` to see the visual design
- Extract high-level component requirements (props, states, variations)
- Document the component structure in the planning document

### 2. Planning Phase

- Write a detailed plan to `.claude/tasks/COMPONENT_NAME.md`
- Include component analysis, props, visual characteristics, and variations
- Document the implementation approach
- **Stop and get approval before proceeding**

### 3. Implementation Phase - WITH CONTINUOUS FIGMA REFERENCE

**IMPORTANT**: During implementation, continuously reference Figma MCP for precise details rather than relying solely on the planning document.

#### Before Writing Code:
- Use `mcp__figma-dev-mode-mcp-server__get_variable_defs` to get design system variables (colors, spacing, typography)
- Check for any design tokens that should be used

#### During Component Development:
- **For Each Design Element**: Reference Figma MCP to verify:
  - Exact spacing values (padding, margin, gap)
  - Precise dimensions (width, height)
  - Color values and opacity
  - Typography details (font-size, line-height, letter-spacing, font-weight)
  - Border radius, shadows, and other visual effects
  
- **For Component States**: Use `get_image` with specific node IDs to:
  - Verify each state's visual appearance
  - Ensure transitions and interactions are correct
  - Check hover, active, focus, and disabled states

- **For Assets**: 
  - Extract SVGs and images as needed
  - Verify icon sizes and positioning

#### Implementation Steps:
- Create component files in `src/components/` directory
- Implement with TypeScript and proper type definitions
- Apply styling using exact values from Figma
- Ensure accessibility and responsive design

### 4. Verification Phase

- Use `mcp__figma-dev-mode-mcp-server__get_image` to do a final visual comparison
- Verify the implementation matches Figma pixel-for-pixel
- Check all component states and variations
- Run linting and type checking

### 5. Integration Phase

- Add component to `src/app/page.tsx` with all variations
- Use clear section comments: `{/* === ComponentName === */}`
- Include examples of all states and types

### 6. Documentation & Review

- Add JSDoc comments to the component
- Append implementation review to the planning document
- Document any deviations and reasoning

## Figma MCP Best Practices

### DO:
- Use Figma MCP **iteratively throughout implementation**, not just at the beginning
- Cross-reference every numerical value with Figma during coding
- Get specific node images for different component states
- Use `get_variable_defs` for design system consistency
- Verify final implementation visually against Figma

### DON'T:
- Rely solely on the initial code generation from `get_code`
- Assume values from the planning document are sufficient
- Trust memory for specific measurements
- Skip the verification phase

### Figma MCP Tools Reference:

1. **`get_code`**: Initial structure and generated code (use at start)
2. **`get_variable_defs`**: Design tokens and variables (use before coding)
3. **`get_image`**: Visual reference (use throughout for verification)
4. **`get_code_connect_map`**: Component library mappings (if applicable)

Remember: The planning document is a guide, but Figma is the source of truth for all design details.

## Development Notes

- The project uses CSS variables for theming with automatic dark mode support
- Images are stored in the `public/` directory and referenced with absolute paths
- The app follows Next.js App Router conventions with the `src/app/` directory structure
- TypeScript is configured with strict mode and Next.js optimizations

### Component Development Best Practices

- **Naming**: Use PascalCase for component names and files (e.g., `ButtonComponent.tsx`)
- **File Structure**: Each component should have its own file in `src/components/`
- **Props Interface**: Define TypeScript interfaces for component props
- **Styling**: Use Tailwind CSS classes exclusively, avoid custom CSS unless necessary
- **Accessibility**: Include proper ARIA labels and semantic HTML elements
- **Reusability**: Design components to be reusable with different props/configurations

### Page.tsx Component Display Format

When adding components to `page.tsx`, use this format:

```tsx
{
  /* === ComponentName === */
}
<div className="mb-8">
  <h2 className="text-2xl font-bold mb-4">Component Name</h2>
  <ComponentName prop1="value1" prop2="value2" />
</div>;
```

### Figma Design Fidelity

- Aim for pixel-perfect implementation of Figma designs
- Use exact colors, spacing, and typography from Figma specifications
- Maintain proper visual hierarchy and layout structure
- Preserve interaction states (hover, focus, active) as defined in Figma
