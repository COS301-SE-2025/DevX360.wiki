# MCP Integration Guide

## Overview

DevX360 integrates with Claude Desktop through the Model Context Protocol (MCP), providing AI-powered DevOps analytics directly within Claude's interface. This integration allows users to analyze repositories, get DORA metrics, and receive AI-generated insights through natural language conversations.

## What is MCP?

Model Context Protocol (MCP) is a standard for connecting AI assistants to external tools and data sources. It enables Claude Desktop to interact with our DevX360 analytics platform through specialized tools.

## MCP Server Architecture

```
Claude Desktop ←→ MCP Server ←→ DevX360 API ←→ GitHub API
     ↓              ↓              ↓            ↓
  User Query    Tool Handler    Business     Repository
                (JSON-RPC)      Logic        Data
```

## Available MCP Tools

### 1. analyze_repository
**Purpose**: Perform deep analysis of a GitHub repository including code structure, DORA indicators, and development patterns.

**Input**: 
- `repositoryUrl` (string): GitHub repository URL

**Output**: Comprehensive repository analysis including:
- Repository metadata (stars, forks, contributors, languages)
- DORA metrics (7d, 30d, 90d periods)
- Code structure analysis
- Development patterns and insights

**Example Usage**:
```
Analyze the React repository: https://github.com/facebook/react
```

### 2. analyze_dora_metrics
**Purpose**: Get comprehensive DORA metrics (Deployment Frequency, Lead Time, MTTR, Change Failure Rate) for any GitHub repository.

**Input**:
- `repositoryUrl` (string): GitHub repository URL

**Output**: Detailed DORA metrics including:
- Deployment frequency trends
- Lead time for changes
- Mean time to recovery (MTTR)
- Change failure rate analysis
- Confidence scores and data quality indicators

**Example Usage**:
```
Get DORA metrics for: https://github.com/facebook/react
```

### 3. get_repository_insights
**Purpose**: Get comprehensive repository information including contributors, languages, statistics, and activity metrics.

**Input**:
- `repositoryUrl` (string): GitHub repository URL

**Output**: Repository insights including:
- Contributor analysis with contribution counts
- Language breakdown and percentages
- Repository statistics (stars, forks, issues)
- Activity metrics and trends
- License and topic information

**Example Usage**:
```
Get insights for: https://github.com/facebook/react
```

### 4. get_ai_analysis
**Purpose**: Get AI-generated analysis and insights for a team's repository with recommendations.

**Input**:
- `teamId` (string): Team identifier for analysis

**Output**: AI-powered analysis including:
- Health score assessment
- Strengths and areas for improvement
- Actionable recommendations
- Next steps for team development
- DORA metrics interpretation

**Example Usage**:
```
Get AI analysis for team: demo-team
```

## MCP Server Configuration

### Claude Desktop Configuration
Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "devx360-dora-analytics": {
      "command": "node",
      "args": ["/path/to/DevX360/mcp-server.js"],
      "env": {
        "API_BASE_URL": "https://qii20qjkfi.execute-api.us-east-1.amazonaws.com/dev",
        "MCP_API_TOKEN": "your-mcp-token-here"
      }
    }
  }
}
```

### Environment Variables
- `API_BASE_URL`: Backend API endpoint
- `MCP_API_TOKEN`: Authentication token for MCP requests

## Installation and Setup

### Prerequisites
- Node.js 18+ installed
- Claude Desktop application
- Access to DevX360 API

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/COS301-SE-2025/DevX360.git
   cd DevX360
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Configure Claude Desktop**
   - Open Claude Desktop
   - Go to Settings → Developer
   - Add the MCP server configuration

4. **Test the Integration**
   - Restart Claude Desktop
   - Ask Claude to analyze a repository using the MCP tools

## Usage Examples

### Repository Analysis
```
User: "Analyze the performance of the React repository"
Claude: Uses analyze_repository tool to provide comprehensive analysis
```

### DORA Metrics
```
User: "What are the DORA metrics for this repository?"
Claude: Uses analyze_dora_metrics tool to show deployment frequency, lead time, etc.
```

### Team Insights
```
User: "Give me AI analysis for my development team"
Claude: Uses get_ai_analysis tool to provide team-specific recommendations
```

## Data Flow

### 1. User Query Processing
```
User Query → Claude Desktop → MCP Server → Tool Selection
```

### 2. API Communication
```
MCP Server → DevX360 API → GitHub API → Data Processing → Response
```

### 3. Response Formatting
```
Raw Data → MCP Server → JSON-RPC Response → Claude Desktop → User
```

## Error Handling

### Common Issues
- **API Unavailable**: Fallback to demo data
- **Invalid Repository**: Clear error messages
- **Rate Limiting**: Graceful degradation
- **Authentication**: Token validation

### Error Responses
```json
{
  "error": {
    "code": -32603,
    "message": "Tool execution failed",
    "data": "Repository not found or inaccessible"
  }
}
```

## Security Considerations

### Authentication
- MCP token required for all requests
- Token validation on each tool call
- Secure token storage in environment variables

### Data Privacy
- No user data stored in MCP server
- All data processing through secure API
- GitHub token rotation for security

### Rate Limiting
- Respects GitHub API rate limits
- Implements exponential backoff
- Graceful degradation when limits reached

## Performance Optimization

### Caching
- API response caching
- Repository data caching
- Reduced GitHub API calls

### Async Processing
- Non-blocking tool execution
- Parallel API calls where possible
- Timeout handling

### Resource Management
- Memory-efficient data processing
- Connection pooling
- Garbage collection optimization

## Troubleshooting

### Common Problems

1. **MCP Server Not Starting**
   - Check Node.js installation
   - Verify file paths in configuration
   - Check environment variables

2. **Tool Calls Failing**
   - Verify API endpoint accessibility
   - Check MCP token validity
   - Review network connectivity

3. **Data Not Loading**
   - Check GitHub API rate limits
   - Verify repository accessibility
   - Review API response logs

### Debug Mode
Enable debug logging by setting:
```bash
DEBUG=mcp:*
```

## Future Enhancements

### Planned Features
- Real-time repository monitoring
- Custom team configurations
- Advanced AI analysis models
- Integration with more AI assistants

### Roadmap
- Multi-repository analysis
- Historical trend analysis
- Custom metric definitions
- Team collaboration features
