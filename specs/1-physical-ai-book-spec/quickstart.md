# Quickstart: AI Humanoid Robotics Book Development

## Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- Git
- Text editor or IDE

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Start Local Development Server
```bash
npm start
# or
yarn start
```

This command starts a local development server and opens the documentation in your browser. Most changes are reflected live without restarting the server.

### 4. Project Structure
```
.
├── docs/                   # Documentation content
│   ├── intro.md           # Introduction page
│   └── chapter1/          # First chapter directory
│       ├── _category_.json # Chapter configuration
│       ├── lesson1.md     # First lesson
│       ├── lesson2.md     # Second lesson
│       └── lesson3.md     # Third lesson
├── blog/                  # Blog posts (if any)
├── src/                   # Custom React components
├── static/                # Static assets (images, files)
├── docusaurus.config.js   # Main configuration file
├── sidebars.js           # Navigation sidebar configuration
└── package.json          # Project dependencies and scripts
```

## Creating Content

### Adding a New Chapter
1. Create a new directory in the `docs/` folder:
   ```
   docs/new-chapter/
   ```

2. Add a `_category_.json` file in the new directory:
   ```json
   {
     "label": "New Chapter Title",
     "position": 2,
     "link": {
       "type": "generated-index",
       "description": "Brief description of the chapter."
     }
   }
   ```

### Adding a New Lesson
1. Create a new Markdown file in the appropriate chapter directory:
   ```
   docs/chapter1/new-lesson.md
   ```

2. Follow the lesson template:
   ```markdown
   ---
   title: Lesson Title
   sidebar_position: 1
   ---

   # Lesson Title

   ## Introduction
   Brief introduction to the topic...

   ## Theoretical Concepts
   Explanation of concepts...

   ## Hands-on Activity
   Step-by-step practical exercise...

   ## Code Examples
   ```js
   // Example code here
   ```

   ## Summary
   Key takeaways from this lesson...
   ```

## Building for Production
```bash
npm run build
# or
yarn build
```

This command generates static content in the `build/` directory, which can be served using any static hosting service.

## Useful Commands
- `npm run serve` - Locally preview the production build
- `npm run deploy` - Deploy to GitHub Pages (if configured)
- `npm run docusaurus -- --help` - Show all available Docusaurus commands