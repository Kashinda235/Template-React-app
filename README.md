# React Frontend

A modern React application built with **Vite**, **TypeScript**, and **Tailwind CSS**. This project includes a comprehensive UI component library and advanced features like animations and data visualization.

## Quick Start

### Prerequisites

- **Node.js** 16+
- **npm** or **yarn**

### Installation

1. Clone the repository (if not already done)
2. Install dependencies:

```bash
npm install
```

3. Paste Your code in the `App.jsx`.

4. Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## 📦 Available Scripts

| Command           | Description                                               |
| ----------------- | --------------------------------------------------------- |
| `npm run dev`     | Starts the development server with hot module replacement |
| `npm run build`   | Builds the project for production                         |
| `npm run preview` | Preview the production build locally                      |
| `npm run lint`    | Run ESLint to check code quality                          |

## 🛠 Tech Stack

### Core

- **React** 19.2+ - UI library
- **Vite** 8+ - Lightning-fast build tool and dev server
- **TypeScript** - Type-safe JavaScript

### Styling & UI

- **Tailwind CSS** 4+ - Utility-first CSS framework
- **Radix UI** - Headless component library
- **shadcn components** - Re-usable component system
- **Lucide React** - Icon library

### Utilities & Animation

- **Framer Motion** - Advanced animation library
- **Recharts** - Chart library for data visualization
- **clsx & tailwind-merge** - CSS class utilities
- **Geist Font** - Modern variable font

### Development

- **ESLint** - Code linting and quality checks
- **Autoprefixer** - CSS vendor prefixes
- **PostCSS** - CSS transformation tool

## 📁 Project Structure

```
src/
├── components/          # React components
│   └── ui/             # Reusable UI components
├── lib/                # Utility functions
├── assets/             # Images, icons, etc.
├── App.jsx             # Main app component
├── main.jsx            # Entry point
├── index.css           # Global styles
└── App.css             # App-specific styles

public/                # Static assets
```

## 🎨 shadcn/ui Component Library

This project uses **shadcn/ui**, a collection of beautifully designed, accessible, and customizable React components built on top of **Radix UI** primitives and styled with **Tailwind CSS**.

### Available Components

Components are located in `src/components/ui/` and include:

- **button.tsx** - Versatile button component with multiple variants (default, outline, secondary, ghost, destructive, link) and sizes (xs, sm, default, lg, icon)
- **card.tsx** - Card layout component with flexible sizing and nested header/footer support
- **input.tsx** - Form input component for text entry with validation support
- **select.tsx** - Dropdown select component for form selections

### Component Features

- **Accessible** - Built on Radix UI primitives for keyboard navigation and screen reader support
- **Customizable** - Use Tailwind CSS utilities to style and extend components
- **Type-Safe** - Full TypeScript support with proper prop typing
- **Themeable** - Easy to customize colors and styles using Tailwind CSS variables
- **Responsive** - Mobile-first design patterns

### Usage Example

```jsx
import { Button } from "@/components/ui/button";
import { Card, CardHeader, CardTitle } from "@/components/ui/card";

export function MyComponent() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Welcome</CardTitle>
      </CardHeader>
      <Button variant="default">Click Me</Button>
    </Card>
  );
}
```

### Styling Components

All components use Tailwind CSS and support the `className` prop for custom styling:

```jsx
<Button variant="outline" className="w-full">
  Wide Button
</Button>
```

## 📝 Configuration Files

- **vite.config.js** - Vite configuration
- **tailwind.config.js** - Tailwind CSS configuration
- **tsconfig.json** - TypeScript configuration
- **eslint.config.js** - ESLint rules
- **components.json** - UI component configuration

## 🔧 Development Tips

- Use the component library for consistent UI
- Follow TypeScript best practices for type safety
- Run `npm run lint` before committing to maintain code quality
- Tailwind CSS classes are available for rapid styling

## 📦 Build for Production

To create an optimized production build:

```bash
npm run build
npm run preview
```

The optimized build will be available in the `dist/` directory.

## 📄 License

This project is open source and available under the MIT License.
