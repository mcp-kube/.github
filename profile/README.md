# mcp-kube

Kubernetes-native [Model Context Protocol](https://modelcontextprotocol.io) (MCP) infrastructure and sample implementations.

This organization contains experimental implementations and research for running MCP servers on Kubernetes.

## Repositories

**Sample MCP Servers**
- **[sample-mcp-server-sse](sample-mcp-server-sse/)** - Server-Sent Events transport with calculation and utility tools
- **[sample-mcp-server-streamable-http](sample-mcp-server-streamable-http/)** - Streamable HTTP transport with encoding and validation tools
- **[sample-mcp-server-stdio](sample-mcp-server-stdio/)** - Stdio transport with text processing and conversion tools

**Experiments & Research**
- **[agent-sandbox-experiments-01](agent-sandbox-experiments-01/)** - Agent sandbox experimentation and isolation patterns
- **[agentic-networking-experiments-01](agentic-networking-experiments-01/)** - Agentic networking infrastructure and Kubernetes integration
- **[mcp-gateway-experiments-01](mcp-gateway-experiments-01/)** - Gateway experiments for MCP service mesh
- **[toolhive-kube-experiments-01](toolhive-kube-experiments-01/)** - Deploy and manage MCP servers on Kubernetes using the Toolhive operator
- **[mcp-operator-research](mcp-operator-research/)** - Research and prototyping for Kubernetes operator patterns
