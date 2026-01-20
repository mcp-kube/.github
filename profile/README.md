# Welcome to MCP-Kube 🚀

**Model Context Protocol meets Kubernetes**

MCP-Kube is an organization focused on building and demonstrating **Model Context Protocol (MCP)** server implementations with various transport mechanisms, optimized for deployment in Kubernetes environments.

## 🎯 Mission

We provide reference implementations and examples of MCP servers using different transport protocols (stdio, SSE, HTTP), all built with Go and designed to run seamlessly in containerized and Kubernetes environments.

## 📦 Our Repositories

### MCP Server Implementations

We maintain three production-ready MCP server implementations, each showcasing a different transport mechanism:

#### 🔌 [sample-mcp-server-stdio](https://github.com/mcp-kube/sample-mcp-server-stdio)
**Transport:** Standard Input/Output (stdio)

A Model Context Protocol server using stdio transport, ideal for:
- Local command-line tools
- Desktop applications
- IDE integrations
- Process-to-process communication

**Features:**
- 5 utility tools: word_count, format_currency, slugify, roman_numeral, temperature_convert
- Built with the official [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- Docker and Kubernetes deployment ready
- Compatible with Claude Desktop and other MCP clients

#### 📡 [sample-mcp-server-sse](https://github.com/mcp-kube/sample-mcp-server-sse)
**Transport:** Server-Sent Events (SSE)

A Model Context Protocol server using SSE transport, perfect for:
- Real-time streaming applications
- Web-based MCP clients
- Browser integrations
- Push notifications

**Features:**
- 3 tools: calculate, generate_uuid, reverse_string
- Built with the official [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- Comprehensive logging and debugging
- Production-ready Kubernetes manifests with health checks
- CORS support for browser-based clients

#### 🌐 [sample-mcp-server-streamable-http](https://github.com/mcp-kube/sample-mcp-server-streamable-http)
**Transport:** Streamable HTTP

A Model Context Protocol server using Streamable HTTP transport, best for:
- Traditional REST-like APIs
- Stateless server architectures
- Load-balanced deployments
- Microservices environments

**Features:**
- 5 utility tools: base64_encode, sha256_hash, get_timestamp, json_validate, url_encode
- Built with the official [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- Automatic JSON-RPC 2.0 protocol handling
- Horizontal scalability in Kubernetes
- Health check endpoints

### Experimental Projects

#### 🧪 [mcp-gateway-experiments](https://github.com/mcp-kube/mcp-gateway-experiments)
Experimental repository for exploring MCP gateway patterns and advanced deployment scenarios.

## 🛠️ Technology Stack

- **Language:** Go
- **Protocol:** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- **SDK:** [Official MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- **Container Runtime:** Docker
- **Orchestration:** Kubernetes
- **Transports:** stdio, SSE, Streamable HTTP

## 🚀 Quick Start

Each repository includes comprehensive documentation for:
- Local development and testing
- Docker containerization
- Kubernetes deployment
- Testing with [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- Integration with MCP clients

### Testing with MCP Inspector

All our servers can be tested using the official MCP Inspector:

```bash
# Install the inspector
npm install -g @modelcontextprotocol/inspector

# Test stdio server
npx @modelcontextprotocol/inspector go run main.go

# Test SSE server (after starting it)
npx @modelcontextprotocol/inspector http://localhost:8080/sse

# Test HTTP server (after starting it)
npx @modelcontextprotocol/inspector http://localhost:8081/mcp
```

### Kubernetes Deployment

All our MCP servers include production-ready Kubernetes manifests:

```bash
# Clone any repository
git clone https://github.com/mcp-kube/sample-mcp-server-sse.git
cd sample-mcp-server-sse

# Build Docker image
docker build -t mcp-server-sse:latest .

# Deploy to Kubernetes
kubectl apply -k k8s/

# Verify deployment
kubectl get pods -l app=mcp-server-sse
```

## 🎓 Learning Resources

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)

## 🤝 Transport Comparison

| Transport | Use Case | Best For | Example |
|-----------|----------|----------|---------|
| **stdio** | Local tools | CLI apps, desktop integrations, IDE plugins | sample-mcp-server-stdio |
| **SSE** | Real-time streaming | Web apps, live updates, browser clients | sample-mcp-server-sse |
| **Streamable HTTP** | Request/response | REST APIs, microservices, load-balanced systems | sample-mcp-server-streamable-http |

## 📊 Architecture Patterns

All our implementations follow cloud-native best practices:
- ✅ **Containerized**: Docker images for consistent deployments
- ✅ **Observable**: Comprehensive logging and health checks
- ✅ **Scalable**: Kubernetes-ready with horizontal pod autoscaling
- ✅ **Resilient**: Liveness and readiness probes configured
- ✅ **Secure**: Security best practices and vulnerability scanning

## 🌟 Getting Started

1. **Explore** our repositories to find the transport that fits your use case
2. **Clone** the repository and follow the README for local development
3. **Test** using the MCP Inspector or your favorite MCP client
4. **Deploy** to Kubernetes using our provided manifests
5. **Customize** the tools and capabilities for your specific needs

## 📝 License

All repositories are provided as reference implementations for educational and commercial use. Check individual repository licenses for details.

## 🔗 Connect

- Organization: [github.com/mcp-kube](https://github.com/mcp-kube)
- MCP Community: [modelcontextprotocol.io](https://modelcontextprotocol.io/)

---

*Building the future of AI-enhanced applications with the Model Context Protocol* ⚡
