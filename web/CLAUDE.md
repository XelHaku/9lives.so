# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Core Development
- `pnpm dev` - Start development server
- `pnpm build` - Build for production  
- `pnpm start` - Start production server

### Testing
- `pnpm test:unit` - Run Jest unit tests
- `pnpm test:e2e` - Run Playwright E2E tests
- `pnpm test:command` - Start test server with coverage

### Code Quality
- `pnpm lint:next` - Lint Next.js code
- `pnpm lint:tests` - Lint test files  
- `pnpm format:check` - Check code formatting
- `pnpm format:fix` - Fix code formatting

### Code Generation
- `pnpm codegen` - Generate GraphQL types
- `pnpm gen:9lives` - Generate main GraphQL schema
- `pnpm gen:points` - Generate points system schema

## Architecture Overview

This is **9Lives.so**, a Next.js 15 prediction market platform built for the Superposition blockchain ecosystem. The application enables users to create and participate in decentralized prediction markets with real-time trading capabilities.

### Core Technologies
- **Next.js 15** with App Router
- **React 19** with TypeScript
- **Tailwind CSS** with custom retro design system
- **Thirdweb SDK** for Web3 integration
- **GraphQL** with Graffle for type-safe operations
- **TanStack Query** for server state management
- **Zustand** for client state management

### Key Directories
- `/src/app/` - Next.js App Router pages with dynamic routes for campaigns
- `/src/components/` - Modular UI components organized by feature (campaign, portfolio, degenMode)
- `/src/config/` - Blockchain contracts, ABIs, and environment configuration
- `/src/hooks/` - Custom React hooks for Web3 and data fetching
- `/src/stores/` - Zustand state stores
- `/src/graffle/` - Generated GraphQL client code

### Web3 Integration
The application integrates with multiple smart contracts on Superposition Network:
- **AMM contracts** for automated market making
- **Trading contracts** for prediction market operations  
- **Settlement contracts** for resolving markets
- **FUSDC token** for stablecoin operations

Contract configurations are centralized in `/src/config/contracts.ts` with ABIs in `/src/config/abi/`.

### Design System
Custom retro-styled design system using:
- **Custom fonts**: Chicago, Geneva, Arial for retro aesthetics
- **Color palette**: 9green, 9red, 9purple themed colors
- **Specialized shadows** and button styles in `/src/components/themed/`

### Real-time Features
- **"Degen Mode"** - Live trading interface with WebSocket connections
- **Activity feeds** with real-time updates
- **Live market data** refresh

### Testing Strategy
- **Unit tests** with Jest for utilities and hooks
- **E2E tests** with Playwright covering full user flows
- **Coverage reporting** enabled for both test suites

### Data Flow
1. **GraphQL schemas** define API contracts
2. **Graffle** generates type-safe clients
3. **TanStack Query** manages server state with caching
4. **Zustand stores** handle client-side state
5. **Web3 hooks** abstract blockchain interactions

### Environment Setup
Requires environment variables for:
- Blockchain network configurations
- Contract addresses
- API endpoints for GraphQL services
- Analytics and monitoring services (Sentry, PostHog)