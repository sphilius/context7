# CLAUDE.md - Context7 MCP Server

## Project Overview

**Context7 MCP** is a Model Context Protocol server that provides up-to-date library documentation to LLMs during coding sessions. When users add "use context7" to their prompts in supported editors (Cursor, VS Code, Windsurf, Claude Code, etc.), the LLM can fetch current documentation instead of relying on outdated training data.

### Core Problem Solved
- LLMs generate code based on training data that may be 6-12+ months old
- Developers get hallucinated APIs, deprecated patterns, and outdated examples
- Context7 MCP fetches version-specific, current documentation from Context7's API in real-time

## Architecture

### Technology Stack
- **Language:** TypeScript (strict mode, ES2022 target)
- **Runtime:** Node.js v18+ (also compatible with Bun and Deno)
- **MCP SDK:** `@modelcontextprotocol/sdk` v1.12.0
- **Validation:** Zod v3.24.2
- **Build:** TypeScript compiler → dist/
- **Package Manager:** Bun (dev), npm (production)

### Directory Structure
```
context7/
├── src/
│   ├── index.ts           # Main MCP server, transport setup, tool registration
│   └── lib/
│       ├── api.ts         # Context7 API client (search/fetch)
│       ├── utils.ts       # Result formatting utilities
│       └── types.ts       # TypeScript type definitions
├── docs/                  # 11 internationalized README translations
├── dist/                  # Compiled JavaScript (gitignored)
├── Dockerfile             # Multi-stage Docker build for HTTP mode
├── smithery.yaml          # Smithery registry configuration
└── .github/workflows/
    └── release.yml        # Automated npm publishing on GitHub releases
```

### Key Files
- **src/index.ts (291 lines):**
  - Creates MCP server instances
  - Registers two MCP tools (resolve-library-id, get-library-docs)
  - Handles three transport types: stdio, HTTP, SSE
  - Implements port fallback mechanism for HTTP mode
  - Manages SSE session lifecycle

- **src/lib/api.ts (67 lines):**
  - `searchLibraries(query)`: Calls Context7 search API
  - `fetchLibraryDocumentation(libraryId, options)`: Fetches docs with topic/token filters
  - Base URL: https://context7.com/api/v1

- **src/lib/utils.ts (52 lines):**
  - `formatSearchResult()`: Formats individual search result
  - `formatSearchResults()`: Formats entire search response for LLM consumption

- **src/lib/types.ts (22 lines):**
  - `SearchResult`: Library metadata (id, title, description, snippets, trust score, versions)
  - `SearchResponse`: Array of search results
  - `DocumentState`: Document processing state type

## MCP Tools Exposed to LLMs

### 1. resolve-library-id
**Purpose:** Converts a natural library name (e.g., "React", "PostgreSQL") into a Context7-compatible library ID (e.g., "/facebook/react").

**Parameters:**
- `libraryName` (string, required): Library name to search for

**Response:** Formatted text with:
- Library ID (Context7-compatible identifier)
- Name and description
- Code snippet count
- Trust score (1-10, higher is more authoritative)
- Available versions (if applicable)

**Usage Pattern:** LLMs must call this first unless user provides explicit library ID in `/org/project` format.

### 2. get-library-docs
**Purpose:** Fetches actual documentation content for a library.

**Parameters:**
- `context7CompatibleLibraryID` (string, required): Exact ID from resolve-library-id (e.g., "/mongodb/docs", "/vercel/next.js/v14.3.0")
- `topic` (string, optional): Focus on specific topic (e.g., "hooks", "routing", "authentication")
- `tokens` (number, optional, default: 10000): Max tokens to retrieve (auto-increased to DEFAULT_MINIMUM_TOKENS if below threshold)

**Response:** Plain text documentation content optimized for LLM consumption.

## Transport Modes

### stdio (default)
- Used for local MCP client connections
- Command: `npx -y @upstash/context7-mcp`
- Each invocation is stateless
- Ideal for: Cursor, VS Code, Claude Desktop, Zed

### HTTP
- Used for remote server deployments (e.g., via Smithery)
- Endpoint: `/mcp` (StreamableHTTPServerTransport)
- Environment: `MCP_TRANSPORT=http`
- Port: Configurable via `PORT` env var (default: 3000)
- Auto-fallback: Tries up to 10 sequential ports if port is in use
- CORS enabled for all origins
- Ideal for: Cloud deployments, Smithery integration

### SSE (Server-Sent Events)
- Used for remote connections with persistent sessions
- GET `/sse` - Establishes SSE connection and returns session ID
- POST `/messages?sessionId=<id>` - Sends messages to specific session
- Sessions cleaned up on connection close
- Ideal for: Windsurf remote, Claude Code remote

## Configuration

### Environment Variables
- `DEFAULT_MINIMUM_TOKENS` (default: 10000): Minimum documentation tokens to retrieve
- `MCP_TRANSPORT` (default: "stdio"): Transport type (stdio/http/sse)
- `PORT` (default: 3000): HTTP server port (HTTP/SSE modes only)

### Example Configurations
See README.md for client-specific configurations for:
- Cursor (local/remote)
- Windsurf (local/remote)
- VS Code (local/remote)
- Claude Code (local/remote)
- Claude Desktop
- Zed
- BoltAI
- Docker

## Development Workflow

### Build & Run
```bash
# Install dependencies
bun install

# Build TypeScript to dist/
bun run build

# Run locally (stdio mode)
node dist/index.js

# Run in HTTP mode
MCP_TRANSPORT=http PORT=3000 node dist/index.js

# Format code
bun run format

# Lint code
bun run lint
```

### Testing with MCP Inspector
```bash
npx -y @modelcontextprotocol/inspector npx @upstash/context7-mcp
```

### Release Process
1. Create GitHub release with version tag (e.g., `v1.0.14`)
2. GitHub Actions workflow automatically:
   - Updates package.json version
   - Updates version string in src/index.ts
   - Builds the project
   - Publishes to npm with `@upstash/context7-mcp` package name
3. Regular releases go to `latest` tag, prereleases go to `canary` tag

## Recent Changes & Evolution

### What's Been Added (Past 6 Months)
- **SSE/HTTP support:** Remote server connections for Windsurf, VS Code, Claude Code
- **Port fallback:** Automatically tries next port if current port is in use
- **Version support:** Search results now include available library versions
- **Trust scores:** Helps LLMs select most authoritative documentation sources
- **Privacy improvements:** Removed user query logging
- **Documentation:** Added remote connection instructions for major IDEs

### What's Been Removed/Reverted
- **Port default change:** Reverted to maintain compatibility
- **User query parameter:** Initially added for analytics, removed for privacy
- **Folders parameter:** Simplified API by removing unused feature

## Known Limitations & Technical Debt

### Testing
- **No test suite:** package.json has placeholder test script
- **No CI testing:** Release workflow doesn't run tests (because there aren't any)
- **Needs:** Unit tests for utilities, integration tests for MCP tools, E2E tests for transport modes

### Performance & Reliability
- **No caching:** Popular libraries (React, Next.js) fetched on every request
- **No retry logic:** Network failures immediately return errors
- **No rate limiting:** HTTP mode has no request throttling
- **No timeout configuration:** Uses default fetch timeouts

### Error Handling
- **Generic error messages:** Could be more actionable
- **No validation of Context7 API responses:** Assumes API always returns expected format
- **No graceful degradation:** If Context7 API is down, all requests fail

### Observability
- **Basic console.error logging:** No structured logging
- **No metrics:** Can't track usage patterns, error rates, latency
- **No health checks:** `/ping` endpoint exists but doesn't check dependencies

## Next Steps & Recommendations

### High Priority (Foundation)
1. **Add test coverage**
   - Unit tests for formatSearchResult, formatSearchResults
   - Mock Context7 API responses for integration tests
   - Test all three transport modes
   - Add to CI/CD pipeline

2. **Implement caching**
   - In-memory cache with TTL for search results and docs
   - Consider Redis for distributed deployments
   - Cache key: libraryId + topic + tokens

3. **Add retry logic**
   - Exponential backoff for Context7 API calls
   - Configurable max retries (default: 3)
   - Preserve original error if all retries fail

### Medium Priority (Robustness)
4. **Rate limiting for HTTP mode**
   - Per-IP request limits
   - Token bucket algorithm
   - Configurable via environment variables

5. **Enhanced error handling**
   - Validate API responses with Zod schemas
   - Return actionable error messages to LLMs
   - Log errors with context (libraryId, query, timestamp)

6. **Structured logging**
   - Use pino or winston for JSON logs
   - Log levels: debug, info, warn, error
   - Include request IDs for tracing

### Low Priority (Enhancement)
7. **Additional MCP tools**
   - `list-library-versions`: Get all versions for a library
   - `get-library-changelog`: Fetch release notes
   - `search-code-snippets`: Find specific examples by functionality

8. **Configuration improvements**
   - YAML/JSON config file support
   - Per-library token limits
   - Customizable cache TTLs

9. **Monitoring & observability**
   - Prometheus metrics endpoint
   - Request duration histograms
   - Error rate counters

10. **Documentation**
    - Architecture decision records (ADRs)
    - Contributing guidelines
    - Self-hosting guide for Context7-compatible backends

## Common Development Tasks

### Adding a New MCP Tool
1. Define Zod schema for parameters in src/index.ts
2. Register tool with `server.tool(name, description, schema, handler)`
3. Implement handler function (can call api.ts functions)
4. Update this CLAUDE.md with tool documentation
5. Add tests for the new tool

### Adding a New Transport Mode
1. Import transport class from `@modelcontextprotocol/sdk`
2. Add case in main() function for new transport type
3. Create server instance and connect transport
4. Update environment variable documentation
5. Add example configuration to README.md

### Modifying API Client
1. Update functions in src/lib/api.ts
2. Update types in src/lib/types.ts if response format changes
3. Update formatting in src/lib/utils.ts if display changes
4. Rebuild and test with MCP Inspector
5. Update version in package.json and src/index.ts

## Troubleshooting

### Common Issues
- **Module not found errors:** Try `bunx` instead of `npx`
- **ESM resolution issues:** Use `--experimental-vm-modules` flag
- **TLS/certificate errors:** Use `--experimental-fetch` flag
- **Port already in use:** Server auto-retries next 10 ports in HTTP mode

### Debug Mode
- Check console.error output (logs go to stderr)
- Use MCP Inspector to test tools manually
- Set `NODE_ENV=development` for more verbose logging
- Test API calls directly: `curl https://context7.com/api/v1/search?query=react`

## External Dependencies

### Runtime Dependencies
- `@modelcontextprotocol/sdk@^1.12.0` - MCP protocol implementation
- `dotenv@^16.5.0` - Environment variable loading
- `zod@^3.24.2` - Runtime type validation

### Dev Dependencies
- TypeScript, ESLint, Prettier for code quality
- `@types/node` for Node.js type definitions
- `typescript-eslint` for TypeScript linting rules

### External Services
- **Context7 API** (https://context7.com/api/v1)
  - No authentication required
  - Rate limits unknown (should add contact with maintainers to clarify)
  - Used for: `/search` and `/{libraryId}` endpoints

## Project Metadata

- **Repository:** https://github.com/upstash/context7
- **Package:** @upstash/context7-mcp on npm
- **License:** MIT
- **Maintainer:** Upstash (abdush as primary author)
- **Community:** Discord at upstash.com/discord
- **Website:** https://context7.com
- **Current Version:** 1.0.13 (as of latest build)

## AI Assistant Guidelines

When working on this codebase:

1. **Always update version number** in both package.json AND src/index.ts when releasing
2. **Use Zod for all new input validation** - it's the pattern throughout
3. **Log errors to stderr** using console.error (stdout is for MCP protocol)
4. **Test with MCP Inspector** before committing transport changes
5. **Update README.md** if adding new client configurations
6. **Add i18n translations** for significant README changes (or note what needs translation)
7. **Follow existing code style** - Prettier config is in prettier.config.mjs
8. **Don't break stdio mode** - it's the most common use case
9. **Consider backward compatibility** - many users have hardcoded configs
10. **Document environment variables** in both code comments and README

## Questions & Contact

- **GitHub Issues:** https://github.com/upstash/context7/issues
- **Discord:** https://upstash.com/discord
- **Twitter/X:** @contextai

---

*Last Updated: 2025-11-16*
*For: Claude and other AI assistants working on Context7 MCP*
