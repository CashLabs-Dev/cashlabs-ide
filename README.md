# 🚀 CashLabs - Bitcoin Cash Development Platform

<div align="center">

![CashLabs Banner](https://img.shields.io/badge/CashLabs-Bitcoin%20Cash%20IDE-00D4AA?style=for-the-badge&logo=bitcoincash)

**A comprehensive web-based development environment for building, testing, and deploying Bitcoin Cash smart contracts**

[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)](https://nextjs.org/)

[🌐 Main Site](https://cashlabs.dev) • [💻 IDE](https://ide.cashlabs.dev) • [🔄 Flow Builder](https://flow.cashlabs.dev)

</div>

---

## 📌 Important Requirements

Before running this project, ensure you have:

- **Node.js** 18+ installed
- **npm** or **pnpm** package manager
- **Supabase** account for authentication and database
- **OpenRouter API** key for AI features
- **Hugging Face API** key for embeddings

---

## 🎯 About CashLabs

CashLabs is a **unified development platform** for the Bitcoin Cash blockchain ecosystem, providing developers with powerful tools to build, test, and deploy smart contracts without complex local setup.

---

## ✨ Key Features

### 🛠️ Multi-Framework Support
- **CashScript** - High-level language for Bitcoin Cash smart contracts
- **Bitcoin Cash TypeScript** - TypeScript-based contract development  
- **Libauth** - Powerful Bitcoin Cash library integration

### 💻 Development Environment
- **Monaco Editor** - Full-featured VS Code editor in browser
- **Real-time Compilation** - Instant feedback via external compiler API
- **Multi-tab Editing** - Work on multiple files simultaneously
- **File Management** - Complete CRUD operations on files and directories

### 🤖 AI-Powered Assistant
- **RAG Implementation** - Context-aware code assistance
- **Template-Specific Knowledge** - Framework-specific documentation
- **Code Generation** - AI-powered suggestions and completions

### 🔗 Blockchain Integration
- **Built-in Wallet** - Create and manage Bitcoin Cash wallets
- **TestNet/MainNet Support** - Deploy to both networks
- **Transaction Builder** - Visual interface for contract interactions
- **Deployment Tools** - One-click contract deployment

### 👥 Collaboration Features
- **Project Management** - Save and organize your projects
- **GitHub Authentication** - Secure login with GitHub OAuth
- **Public/Private Projects** - Share your work or keep it private
- **Contract Loading** - Import contracts via base64 encoding

---

## 🌐 Platform Components

### 1. **Main Site** - [cashlabs.dev](https://cashlabs.dev)
Landing page and project showcase

### 2. **IDE** - [ide.cashlabs.dev](https://ide.cashlabs.dev)
Full-featured development environment with:
- Code editor with syntax highlighting
- Integrated terminal for build output
- AI chat assistant
- Wallet integration
- Artifact management

### 3. **Flow Builder** - [flow.cashlabs.dev](https://flow.cashlabs.dev)
Visual smart contract workflow designer

---

## 🚀 Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/cashlabs/cashlabs-ide.git
cd cashlabs-ide

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
```

### Environment Configuration

Create a `.env` file with the following variables:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# OpenRouter API for AI
NEXT_PUBLIC_OPENROUTER_API_KEY=your_openrouter_api_key

# Hugging Face for embeddings
HF_API_KEY=your_huggingface_api_key

# Compiler API
NEXT_PUBLIC_COMPILER_API_URL=https://compiler.cashlabs.dev
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🏗️ Architecture

### Tech Stack

**Frontend:**
- Next.js 14 (App Router)
- React 18
- TypeScript 5
- Tailwind CSS
- shadcn/ui components

**Editor & Terminal:**
- Monaco Editor (VS Code in browser)
- XTerm.js (Terminal emulator)

**Blockchain:**
- CashScript SDK (Bitcoin Cash Smart Contracts)
- Libauth (High-level utilities)

**AI & Search:**
- OpenRouter API (LLM access)
- Supabase (Vector database for RAG)
- Hugging Face (Embedding generation)

**Database & Auth:**
- Supabase (PostgreSQL + Auth)
- GitHub OAuth

### Project Structure

```
cashlabs-ide/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   │   ├── compile/       # Compiler wrapper
│   │   ├── load-contract/ # Contract loading
│   │   └── projects/      # Project CRUD
├── components/            # React components
│   ├── algorand-ide.tsx  # Main IDE component (Rebranded as CashLabsIDE)
│   ├── code-editor.tsx   # Monaco editor wrapper
│   ├── ai-chat.tsx       # AI assistant
│   └── ...
├── lib/                  # Utility libraries
└── database/             # Database schema
```

---

## 🔧 API Endpoints

### Compilation API

All compilation requests go through the wrapper API at `/api/compile`:

```typescript
POST /api/compile
{
  "type": "cashscript" | "bitcoincash-js",
  "filename": "contract.cash",
  "code": "contract code" | "base64_encoded_code"
}
```

---

## 🎨 Features in Detail

### 1. **Code Editor**
- Syntax highlighting for CashScript and TypeScript
- IntelliSense and auto-completion
- Multi-file editing with tabs
- Unsaved changes indicator

### 2. **Build System**
- External compiler API integration
- Real-time compilation feedback
- Artifact management
- Error reporting and debugging

### 3. **Wallet Integration**
- Create new Bitcoin Cash wallets
- Import existing wallets via mnemonic
- View balance and transaction history
- TestNet faucet integration

### 4. **Deployment**
- One-click contract deployment
- Method argument input forms
- Transaction confirmation
- Deployed contract registry

### 5. **AI Assistant**
- Context-aware code suggestions
- Framework-specific documentation
- Code generation and debugging help
- Natural language queries

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Bitcoin Cash Community** - For the amazing blockchain platform
- **CashScript Team** - For the development tools and utilities

---

## 📞 Contact & Support

- **Website:** [cashlabs.dev](https://cashlabs.dev)
- **IDE:** [ide.cashlabs.dev](https://ide.cashlabs.dev)
- **Flow Builder:** [flow.cashlabs.dev](https://flow.cashlabs.dev)
- **Issues:** [GitHub Issues](https://github.com/cashlabs/cashlabs-ide/issues)

---

<div align="center">

**Built with ❤️ for the Bitcoin Cash Community**

⭐ Star us on GitHub if you find this project useful!

</div>
