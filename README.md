# AI Workflow Agent

> An AI-powered workflow automation system built with [VoltAgent](https://voltagent.dev) featuring intelligent agents, human-in-the-loop workflows, and a modern React frontend.

[![Built with VoltAgent](https://img.shields.io/badge/built%20with-VoltAgent-blue)](https://github.com/voltagent/voltagent)
[![Node Version](https://img.shields.io/badge/node-%3E%3D22-brightgreen)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)

## ✨ Features

- **🤖 AI Agent**: Powered by OpenAI GPT-3.5 Turbo with extensible tool system
- **🔄 Smart Workflows**: Human-in-the-loop expense approval with suspend/resume capability
- **🎨 Modern UI**: React frontend with AI-optimized components and real-time chat
- **💾 Persistent Memory**: SQLite-based conversation history and state management
- **🔍 Real-time Observability**: VoltOps platform integration for debugging and monitoring
- **🛠️ Weather Tool**: Example tool integration with mock weather API
- **⚡ Full-Stack TypeScript**: End-to-end type safety across server and client

## 🏗️ Architecture

This is a monorepo containing:

- **`server/`** - VoltAgent backend with Hono server, tools, and workflows
- **`client/`** - React frontend with AI chat interface and components
- **Root** - Workspace configuration and shared tooling

### Tech Stack

**Backend:**
- [VoltAgent](https://voltagent.dev) - AI agent framework
- [Hono](https://hono.dev) - Fast web framework
- [LibSQL](https://github.com/tursodatabase/libsql) - SQLite-compatible database
- OpenAI API - Language model integration

**Frontend:**
- [React 19](https://react.dev) - UI framework
- [Vite](https://vitejs.dev) - Build tool and dev server
- [Tailwind CSS](https://tailwindcss.com) - Styling
- [Radix UI](https://www.radix-ui.com) - Accessible components
- [AI SDK](https://sdk.vercel.ai) - AI chat interface

## 🚀 Quick Start

### Prerequisites

- **Node.js 22+** - [Download here](https://nodejs.org)
- **pnpm** - Package manager (included)
- **Git** - Version control
- **OpenAI API Key** - [Get yours here](https://platform.openai.com/api-keys)

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd voltagent-example

# Install dependencies
pnpm install

# Set up environment variables
cp server/.env.example server/.env
```

### Configuration

Edit `server/.env` with your API keys:

```env
# Required: OpenAI API key
OPENAI_API_KEY=your-openai-api-key-here

# Optional: VoltOps Platform (for production monitoring)
# Get keys at: https://console.voltagent.dev/tracing-setup
# VOLTAGENT_PUBLIC_KEY=your-public-key
# VOLTAGENT_SECRET_KEY=your-secret-key
```

### Development

```bash
# Start both server and client in development mode
pnpm dev

# Or start individually:
pnpm dev:server    # Server only (http://localhost:3141)
pnpm dev:client    # Client only (http://localhost:5173)
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3141
- **VoltOps Console**: https://console.voltagent.dev (auto-connects to local)

### Production Build

```bash
# Build both applications
pnpm build

# Start production servers
pnpm start:server
pnpm start:client
```

## 🧪 Testing the Workflows

### Expense Approval Workflow

The included workflow demonstrates human-in-the-loop automation with different approval thresholds:

#### Scenario 1: Auto-approved (< $500)
```json
{
  "employeeId": "EMP-123",
  "amount": 250,
  "category": "office-supplies",
  "description": "New laptop mouse and keyboard"
}
```

#### Scenario 2: Manager approval required ($500+)
```json
{
  "employeeId": "EMP-456",
  "amount": 750,
  "category": "travel",
  "description": "Flight tickets for client meeting"
}
```

**Resume with approval:**
```json
{
  "approved": true,
  "managerId": "MGR-001",
  "comments": "Approved for important client",
  "adjustedAmount": 700
}
```

#### Scenario 3: Rejection
```json
{
  "approved": false,
  "managerId": "MGR-002",
  "comments": "Budget exceeded for this quarter"
}
```

### Weather Tool Testing

Ask the AI agent about weather in any city:
- "What's the weather like in New York?"
- "Check the weather in Tokyo"
- "Get weather conditions for London"

## 📁 Project Structure

```
voltagent-example/
├── server/                          # VoltAgent backend
│   ├── src/
│   │   ├── index.ts                 # Main agent configuration
│   │   ├── tools/                   # Custom tools
│   │   │   ├── index.ts             # Tool exports
│   │   │   └── weather.ts           # Weather tool implementation
│   │   └── workflows/               # Workflow definitions
│   │       └── index.ts             # Expense approval workflow
│   ├── .env.example                 # Environment variables template
│   ├── .voltagent/                  # Agent memory storage (auto-created)
│   ├── Dockerfile                   # Container deployment
│   └── package.json                 # Server dependencies
├── client/                          # React frontend
│   ├── src/
│   │   ├── App.tsx                  # Main application
│   │   ├── components/
│   │   │   ├── ai-elements/         # AI chat components
│   │   │   └── ui/                  # Base UI components
│   │   └── main.tsx                 # App entry point
│   ├── index.html                   # HTML template
│   ├── vite.config.ts               # Vite configuration
│   └── package.json                 # Client dependencies
├── pnpm-workspace.yaml              # Workspace configuration
├── package.json                     # Root package config
└── README.md                        # This file
```

## 🔍 VoltOps Platform Integration

### Local Development Monitoring

The VoltOps Platform provides real-time visualization of your agent's execution:

1. **Start your agent**: Run `pnpm dev`
2. **Open console**: Visit [console.voltagent.dev](https://console.voltagent.dev)
3. **Auto-connect**: Console automatically connects to `http://localhost:3141`

**Features:**
- 🎯 Real-time execution tracing
- 🔍 Step-by-step workflow debugging
- 📊 Performance metrics and insights
- 🔒 Privacy-first (data stays local)

### Production Monitoring

For production deployments:

1. **Create project**: Sign up at [console.voltagent.dev](https://console.voltagent.dev/tracing-setup)
2. **Get API keys**: Copy your Public and Secret keys
3. **Configure environment**:
   ```env
   VOLTAGENT_PUBLIC_KEY=your-public-key
   VOLTAGENT_SECRET_KEY=your-secret-key
   ```

## 🛠️ Development

### Available Scripts

**Root workspace:**
- `pnpm dev` - Start both server and client
- `pnpm build` - Build both applications
- `pnpm dev:server` - Server only
- `pnpm dev:client` - Client only

**Server (`server/`):**
- `pnpm dev` - Development with hot reload
- `pnpm build` - TypeScript compilation
- `pnpm start` - Production server
- `pnpm lint` - ESLint code checking
- `pnpm typecheck` - TypeScript validation

**Client (`client/`):**
- `pnpm dev` - Vite dev server
- `pnpm build` - Production build
- `pnpm preview` - Preview production build
- `pnpm lint` - ESLint code checking

### Adding Custom Tools

Create new tools in `server/src/tools/`:

```typescript
import { createTool } from '@voltagent/core';
import { z } from 'zod';

export const myTool = createTool({
  name: 'myTool',
  description: 'Description of what this tool does',
  parameters: z.object({
    input: z.string().describe('Input parameter'),
  }),
  execute: async ({ input }) => {
    // Tool implementation
    return { result: `Processed: ${input}` };
  },
});
```

Register in `server/src/index.ts`:
```typescript
import { myTool } from './tools/my-tool';

const agent = new Agent({
  // ...
  tools: [weatherTool, myTool],
});
```

### Creating New Workflows

Add workflows in `server/src/workflows/`:

```typescript
import { createWorkflowChain } from '@voltagent/core';
import { z } from 'zod';

export const myWorkflow = createWorkflowChain({
  id: 'my-workflow',
  name: 'My Custom Workflow',
  purpose: 'Description of workflow purpose',
  input: z.object({
    data: z.string(),
  }),
  result: z.object({
    output: z.string(),
  }),
})
  .andThen({
    id: 'process-step',
    execute: async ({ data }) => {
      const processed = data.toUpperCase();
      return { processed };
    },
  })
  .andThen({
    id: 'final-step',
    execute: async ({ data }) => {
      return { output: `Result: ${data.processed}` };
    },
  });
```

## 🐳 Docker Deployment

### Build and Run

```bash
# Build server image
cd server
docker build -t ai-workflow-agent-server .

# Run with environment file
docker run -p 3141:3141 --env-file .env ai-workflow-agent-server
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  server:
    build: ./server
    ports:
      - "3141:3141"
    env_file:
      - ./server/.env
    volumes:
      - ./server/.voltagent:/app/.voltagent

  client:
    build: ./client
    ports:
      - "80:80"
    depends_on:
      - server
```

