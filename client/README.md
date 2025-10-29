# AI Workflow Agent - Frontend

> Modern React frontend for the AI Workflow Agent, built with Vite, TypeScript, and AI-optimized components.

[![React](https://img.shields.io/badge/React-19.x-blue)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.x-38B2AC)](https://tailwindcss.com)

## ✨ Features

- **🤖 AI Chat Interface** - Real-time conversation with the VoltAgent backend
- **🎨 Modern UI Components** - Built with Radix UI primitives and Tailwind CSS
- **⚡ Fast Development** - Vite with Hot Module Replacement (HMR)
- **🔒 Type Safety** - Full TypeScript implementation
- **📱 Responsive Design** - Mobile-first responsive layout
- **🧩 Modular Architecture** - Reusable AI-specific components
- **🔄 Real-time Updates** - Live chat with streaming responses

## 🚀 Quick Start

### Prerequisites

- Node.js 22+
- pnpm (included in workspace)
- Running VoltAgent server (see `../server/README.md`)

### Installation

```bash
# From project root
pnpm install

# Start development server
pnpm dev:client
```

### Configuration

The client connects to the VoltAgent server via environment variables:

```bash
# Default configuration (no .env needed for local development)
VITE_API_ENDPOINT=http://localhost:3141/agents/agent/chat
```

### Running the Application

```bash
# Development mode with hot reload
pnpm dev

# Production build
pnpm build

# Preview production build
pnpm preview
```

The application will be available at: **http://localhost:5173**

## 🏗️ Architecture

### Tech Stack

- **React 19** - Latest React with concurrent features
- **TypeScript 5.x** - Static type checking
- **Vite 7.x** - Fast build tool and dev server
- **Tailwind CSS 4.x** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **AI SDK** - Vercel's AI chat integration
- **Lucide React** - Beautiful icons

### Component Structure

```
src/
├── components/
│   ├── ai-elements/         # AI-specific UI components
│   │   ├── conversation.tsx # Chat conversation wrapper
│   │   ├── message.tsx      # Individual message display
│   │   ├── prompt-input.tsx # Message input with attachments
│   │   ├── response.tsx     # AI response formatting
│   │   ├── loader.tsx       # Loading indicators
│   │   └── ...
│   └── ui/                  # Base UI components
│       ├── button.tsx       # Button variants
│       ├── input.tsx        # Form inputs
│       ├── avatar.tsx       # User avatars
│       └── ...
├── App.tsx                  # Main application component
├── main.tsx                 # Application entry point
└── lib/
    └── utils.ts             # Utility functions
```

## 🧩 Key Components

### AI Elements

**Conversation**
- `Conversation` - Chat container with scroll management
- `ConversationContent` - Message list wrapper
- `ConversationScrollButton` - Auto-scroll to bottom

**Messages**
- `Message` - Individual message wrapper
- `MessageContent` - Message content formatting
- `Response` - AI response with markdown support

**Input**
- `PromptInput` - Message input with file upload
- `PromptInputTextarea` - Multi-line text input
- `PromptInputSubmit` - Send button with loading states

**Advanced Features**
- `Sources` - Reference citations and links
- `Reasoning` - Collapsible AI reasoning display
- `Loader` - Loading animations

### UI Components

Built with Radix UI primitives:
- `Button` - Various button styles and states
- `Avatar` - User profile images
- `Tooltip` - Contextual help
- `ScrollArea` - Custom scrollbars
- `Collapsible` - Expandable content sections

## 🛠️ Development

### Available Scripts

- `pnpm dev` - Start Vite development server
- `pnpm build` - Build for production
- `pnpm preview` - Preview production build locally
- `pnpm lint` - Run ESLint code checking
- `pnpm lint-fix` - Fix ESLint issues automatically

### Adding New Components

1. **Create component** in appropriate directory:
   ```typescript
   // src/components/ui/my-component.tsx
   export function MyComponent({ children }: { children: React.ReactNode }) {
     return <div className="...">{children}</div>
   }
   ```

2. **Add to exports** (if needed):
   ```typescript
   // src/components/ui/index.ts
   export { MyComponent } from './my-component'
   ```

3. **Use in application**:
   ```typescript
   import { MyComponent } from './components/ui/my-component'
   ```

### Styling Guidelines

- **Tailwind Classes** - Use utility classes for styling
- **CSS Variables** - Leverage CSS custom properties for themes
- **Responsive Design** - Mobile-first approach with `sm:`, `md:`, `lg:` prefixes
- **Dark Mode** - Support via `dark:` variant classes

### Component Patterns

**Compound Components**
```typescript
<Conversation>
  <ConversationContent>
    {messages.map(message => (
      <Message key={message.id} from={message.role}>
        <MessageContent>{message.content}</MessageContent>
      </Message>
    ))}
  </ConversationContent>
</Conversation>
```

**Conditional Rendering**
```typescript
{status === 'streaming' && <Loader />}
{message.sources?.length > 0 && (
  <Sources>
    <SourcesTrigger count={message.sources.length} />
    <SourcesContent>
      {message.sources.map(source => (
        <Source key={source.id} href={source.url} />
      ))}
    </SourcesContent>
  </Sources>
)}
```

## 📁 Project Structure

```
client/
├── src/
│   ├── components/
│   │   ├── ai-elements/     # AI chat components
│   │   └── ui/              # Base UI components
│   ├── lib/
│   │   └── utils.ts         # Utility functions
│   ├── assets/              # Static assets
│   ├── App.tsx              # Main application
│   ├── App.css              # Global styles
│   ├── main.tsx             # Entry point
│   ├── index.css            # Tailwind imports
│   └── vite-env.d.ts        # Vite type definitions
├── public/                  # Public assets
├── index.html               # HTML template
├── vite.config.ts           # Vite configuration
├── tailwind.config.js       # Tailwind configuration
├── tsconfig.json            # TypeScript configuration
├── tsconfig.app.json        # App-specific TypeScript config
├── tsconfig.node.json       # Node-specific TypeScript config
├── eslint.config.ts         # ESLint configuration
├── components.json          # Radix UI configuration
└── package.json             # Dependencies and scripts
```

## 🔧 Configuration

### Environment Variables

```bash
# Optional: Custom API endpoint
VITE_API_ENDPOINT=http://localhost:3141/agents/agent/chat

# Optional: Development settings
VITE_DEBUG=true
```

### Vite Configuration

The `vite.config.ts` includes:
- React plugin with SWC for fast refresh
- TypeScript compilation
- Path aliases for clean imports
- Development server proxy (if needed)

### Tailwind Configuration

Customized for the AI interface:
- Custom color palette
- Typography scales
- Animation utilities
- Dark mode support

## 🚀 Production Deployment

### Build Process

```bash
# Create production build
pnpm build

# Output in dist/ directory
ls dist/
# index.html, assets/, ...
```

### Static Hosting

Deploy the `dist/` folder to any static hosting service:
- **Vercel** - `vercel deploy dist/`
- **Netlify** - Drag and drop `dist/` folder
- **GitHub Pages** - Push `dist/` to `gh-pages` branch
- **AWS S3** - Upload `dist/` contents to bucket

### Docker Deployment

```dockerfile
# Dockerfile
FROM nginx:alpine
COPY dist/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
# Build and run
docker build -t ai-workflow-client .
docker run -p 80:80 ai-workflow-client
```

## 🤝 Contributing

1. Follow the existing component patterns
2. Use TypeScript for all new components
3. Add proper prop types and documentation
4. Test components in isolation
5. Follow the established file structure

## 📚 Resources

- **React Documentation** - [react.dev](https://react.dev)
- **Vite Guide** - [vitejs.dev](https://vitejs.dev)
- **Tailwind CSS** - [tailwindcss.com](https://tailwindcss.com)
- **Radix UI** - [radix-ui.com](https://radix-ui.com)
- **AI SDK** - [sdk.vercel.ai](https://sdk.vercel.ai)
