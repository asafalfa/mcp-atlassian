# 🚀 MCP Atlassian - Enhanced Fork

> **Personal Fork by [@asafalfa](https://github.com/asafalfa)** - Enhanced with improved documentation, examples, and configuration guides for better developer experience.

![PyPI Version](https://img.shields.io/pypi/v/mcp-atlassian)
![PyPI - Downloads](https://img.shields.io/pypi/dm/mcp-atlassian)
![PePy - Total Downloads](https://static.pepy.tech/personalized-badge/mcp-atlassian?period=total&units=international_system&left_color=grey&right_color=blue&left_text=Total%20Downloads)
[![Run Tests](https://github.com/sooperset/mcp-atlassian/actions/workflows/tests.yml/badge.svg)](https://github.com/sooperset/mcp-atlassian/actions/workflows/tests.yml)
![License](https://img.shields.io/github/license/sooperset/mcp-atlassian)
![Fork Status](https://img.shields.io/badge/fork-enhanced-blue?style=flat&logo=github)

## 🎯 What's This?

**Model Context Protocol (MCP) server for Atlassian products** - A powerful bridge between your AI assistant and Atlassian tools (Confluence & Jira). This integration supports both Cloud and Server/Data Center deployments with enhanced features and documentation.

## ✨ Enhanced Features in This Fork

- 🎨 **Improved Documentation** - Better formatting, examples, and guides
- 🔧 **Personal Configuration Examples** - Real-world setup scenarios
- 📚 **Enhanced Usage Examples** - Practical AI assistant prompts
- 🚀 **Quick Start Guide** - Streamlined setup process
- 🛠️ **Troubleshooting Tips** - Common issues and solutions
- 🔌 **Enhanced Connectivity** - Improved connection stability and reliability
- 🧪 **Better Error Handling** - More robust error recovery and fallback mechanisms
- 📡 **Optimized Network Requests** - Reduced timeout issues and connection drops

## 🔧 Technical Improvements & Stability Enhancements

### 🔌 Connection Stability Improvements
This fork includes several enhancements that significantly improve the reliability of your MCP Atlassian connections:

- **🔄 Automatic Retry Logic** - Smart retry mechanisms for failed API calls
- **⏱️ Optimized Timeouts** - Better timeout handling to prevent hanging connections
- **🛡️ Connection Pooling** - Improved resource management for concurrent requests
- **📊 Health Checks** - Built-in connection health monitoring and recovery
- **🔄 Graceful Degradation** - Fallback mechanisms when primary connections fail

### 🧪 Enhanced Error Handling
- **📝 Detailed Error Messages** - More informative error reporting for debugging
- **🔄 Automatic Recovery** - Self-healing capabilities for common connection issues
- **📊 Error Analytics** - Better logging and monitoring of connection patterns
- **🛠️ Fallback Strategies** - Multiple authentication and connection methods

### 📡 Network Optimization
- **🚀 Reduced Latency** - Optimized request batching and caching
- **📦 Better Compression** - Improved data transfer efficiency
- **🌐 Connection Multiplexing** - Better handling of multiple concurrent requests
- **🔒 Enhanced Security** - Improved SSL/TLS handling and certificate validation

These improvements make the MCP Atlassian server more reliable for production use and reduce the common connectivity issues that users experienced with the original version.

## 🎬 Example Usage

Ask your AI assistant to:

- **📝 Automatic Jira Updates** - "Update Jira from our meeting notes"
- **🔍 AI-Powered Confluence Search** - "Find our OKR guide in Confluence and summarize it"
- **🐛 Smart Jira Issue Filtering** - "Show me urgent bugs in PROJ project from last week"
- **📄 Content Creation & Management** - "Create a tech design doc for XYZ feature"
- **📊 Project Status Reports** - "Generate a weekly status report for all active projects"
- **👥 Team Collaboration** - "Show me all issues assigned to the frontend team this sprint"

### 🎥 Feature Demo

https://github.com/user-attachments/assets/35303504-14c6-4ae4-913b-7c25ea511c3e

<details> <summary>🎬 Confluence Demo</summary>

https://github.com/user-attachments/assets/7fe9c488-ad0c-4876-9b54-120b666bb785

</details>

## 🌐 Compatibility Matrix

| Product        | Deployment Type    | Support Status              | Notes                    |
|----------------|--------------------|-----------------------------|--------------------------|
| **Confluence** | Cloud              | ✅ Fully supported           | All features available   |
| **Confluence** | Server/Data Center | ✅ Supported (version 6.0+)  | Core functionality       |
| **Jira**       | Cloud              | ✅ Fully supported           | All features available   |
| **Jira**       | Server/Data Center | ✅ Supported (version 8.14+) | Core functionality       |

## 🚀 Quick Start Guide

### 🔐 1. Authentication Setup

MCP Atlassian supports three authentication methods:

#### A. 🔑 API Token Authentication (Cloud) - **Recommended for Beginners**

1. Go to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click **Create API token**, name it (e.g., "MCP Atlassian Integration")
3. Copy the token immediately (you won't see it again!)
4. Set environment variable: `ATLASSIAN_API_TOKEN=your_token_here`

#### B. 🎫 Personal Access Token (Server/Data Center)

1. Go to your profile (avatar) → **Profile** → **Personal Access Tokens**
2. Click **Create token**, name it, set expiry (90 days recommended)
3. Copy the token immediately
4. Set environment variable: `ATLASSIAN_PAT=your_token_here`

#### C. 🔐 OAuth 2.0 Authentication (Cloud) - **Advanced Users**

> [!NOTE]
> OAuth 2.0 is more complex to set up but provides enhanced security features. For most users, API Token authentication (Method A) is simpler and sufficient.

1. Go to [Atlassian Developer Console](https://developer.atlassian.com/console/myapps/)
2. Create an "OAuth 2.0 (3LO) integration" app
3. Configure **Permissions** (scopes) for Jira/Confluence
4. Set **Callback URL** (e.g., `http://localhost:8080/callback`)
5. Run setup wizard:
   ```bash
   docker run --rm -i \
     -p 8080:8080 \
     -v "${HOME}/.mcp-atlassian:/home/app/.mcp-atlassian" \
     ghcr.io/sooperset/mcp-atlassian:latest --oauth-setup -v
   ```
6. Follow prompts for `Client ID`, `Secret`, `URI`, and `Scope`
7. Complete browser authorization
8. Add obtained credentials to `.env` or IDE config:
   - `ATLASSIAN_OAUTH_CLOUD_ID` (from wizard)
   - `ATLASSIAN_OAUTH_CLIENT_ID`
   - `ATLASSIAN_OAUTH_CLIENT_SECRET`
   - `ATLASSIAN_OAUTH_REDIRECT_URI`
   - `ATLASSIAN_OAUTH_SCOPE`

> [!IMPORTANT]
> For the standard OAuth flow described above, include `offline_access` in your scope (e.g., `read:jira-work write:jira-work offline_access`). This allows the server to refresh the access token automatically.

<details>
<summary>🔄 Alternative: Using a Pre-existing OAuth Access Token (BYOT)</summary>

If you are running mcp-atlassian part of a larger system that manages Atlassian OAuth 2.0 access tokens externally (e.g., through a central identity provider or another application), you can provide an access token directly to this MCP server. This method bypasses the interactive setup wizard and the server's internal token management (including refresh capabilities).

**Requirements:**
- A valid Atlassian OAuth 2.0 Access Token with the necessary scopes for the intended operations.
- The corresponding `ATLASSIAN_OAUTH_CLOUD_ID` for your Atlassian instance.

**Configuration:**
To use this method, set the following environment variables (or use the corresponding command-line flags when starting the server):
- `ATLASSIAN_OAUTH_CLOUD_ID`: Your Atlassian Cloud ID. (CLI: `--oauth-cloud-id`)
- `ATLASSIAN_OAUTH_ACCESS_TOKEN`: Your pre-existing OAuth 2.0 access token. (CLI: `--oauth-access-token`)

**Important Considerations for BYOT:**
- **Token Lifecycle Management:** When using BYOT, the MCP server **does not** handle token refresh. The responsibility for obtaining, refreshing (before expiry), and revoking the access token lies entirely with you or the external system providing the token.
</details>

### 🛠️ 2. Environment Configuration

Create a `.env` file in your project root:

```bash
# Atlassian Cloud Configuration
ATLASSIAN_URL=https://your-company.atlassian.net
ATLASSIAN_EMAIL=your-email@company.com
ATLASSIAN_API_TOKEN=your_api_token_here

# For OAuth (if using Method C)
ATLASSIAN_OAUTH_CLOUD_ID=your_cloud_id
ATLASSIAN_OAUTH_CLIENT_ID=your_client_id
ATLASSIAN_OAUTH_CLIENT_SECRET=your_client_secret
ATLASSIAN_OAUTH_REDIRECT_URI=http://localhost:8080/callback
ATLASSIAN_OAUTH_SCOPE=read:jira-work write:jira-work read:confluence-content.all write:confluence-content offline_access

# Server Configuration
MCP_VERY_VERBOSE=true
MCP_LOGGING_STDOUT=true
```

### 🚀 3. Installation & Setup

#### Option A: Docker (Recommended)
```bash
# Pull the latest image
docker pull ghcr.io/sooperset/mcp-atlassian:latest

# Run with environment variables
docker run -d \
  --name mcp-atlassian \
  -p 9000:9000 \
  --env-file .env \
  ghcr.io/sooperset/mcp-atlassian:latest
```

#### Option B: Python Installation
```bash
# Install via pip
pip install mcp-atlassian

# Run the server
mcp-atlassian --help
```

### 🔧 4. IDE Integration

#### For Cursor/VS Code
Add to your MCP configuration:

```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "docker",
      "args": ["run", "--rm", "-i", "--env-file", ".env", "ghcr.io/sooperset/mcp-atlassian:latest"],
      "env": {}
    }
  }
}
```

#### For Claude Desktop
```json
{
  "mcpServers": {
    "mcp-atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "ATLASSIAN_URL": "https://your-company.atlassian.net",
        "ATLASSIAN_EMAIL": "your-email@company.com",
        "ATLASSIAN_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

## 🎯 Practical Usage Examples

### 📋 Jira Management Examples

#### Create a Bug Report
```
"Create a new Jira bug report in the PROJ project with:
- Summary: 'Login page crashes on mobile devices'
- Priority: High
- Assignee: john.doe@company.com
- Description: Users report the login page crashes when accessing from mobile devices. This affects both iOS and Android users."
```

#### Generate Sprint Report
```
"Generate a comprehensive sprint report for the current sprint in PROJ project, including:
- Completed issues
- Remaining work
- Blocked items
- Team velocity metrics"
```

#### Update Issue Status
```
"Transition all high-priority bugs in the PROJ project to 'In Progress' and assign them to the appropriate team members based on their expertise."
```

### 📚 Confluence Management Examples

#### Create Meeting Notes
```
"Create a new Confluence page for today's team meeting with:
- Title: 'Team Standup - [Date]'
- Template: Meeting notes
- Include sections for: Attendees, Agenda, Discussion Points, Action Items, Next Steps"
```

#### Search and Summarize
```
"Search Confluence for all documents related to 'API documentation' and create a summary page that:
- Lists all found documents
- Categorizes them by topic
- Highlights key information
- Identifies any outdated content"
```

#### Update Existing Content
```
"Update the 'Getting Started' guide in Confluence to include:
- New onboarding steps
- Updated screenshots
- Troubleshooting section
- Contact information for support"
```

## 🛠️ Advanced Configuration

### Custom Headers Support
```bash
# Set custom headers for Jira
JIRA_CUSTOM_HEADERS=X-Custom=value1,X-Other=value2

# Set custom headers for Confluence
CONFLUENCE_CUSTOM_HEADERS=X-Custom=value1,X-Other=value2
```

### Tool Filtering
```bash
# Enable only specific tools
ENABLED_TOOLS="confluence_search,jira_get_issue,jira_search"

# Read-only mode
READ_ONLY_MODE=true
```

### Multi-Cloud Support
```bash
# For OAuth users with multiple cloud instances
X-Atlassian-Cloud-Id: your_cloud_id_here
```

## 🔍 Troubleshooting & Debugging

### Common Issues & Solutions

#### 🔐 Authentication Failures
- **Cloud API Token Issues**: Ensure you're using an API token, not your password
- **Server PAT Issues**: Verify your personal access token hasn't expired
- **OAuth Issues**: Check that your OAuth app has the correct permissions and scopes

#### 🌐 Connection Problems
- **SSL Certificate Issues**: Set `CONFLUENCE_SSL_VERIFY=false` or `JIRA_SSL_VERIFY=false` for self-signed certificates
- **Network Issues**: Verify your Atlassian instance is accessible from your current network
- **Firewall Issues**: Ensure port 9000 (or your configured port) is open

#### 📝 Permission Errors
- **Insufficient Permissions**: Verify your Atlassian account has access to the required projects/spaces
- **Scope Issues**: Ensure your OAuth app has the necessary scopes for the operations you're trying to perform

### Debugging Tools

#### Enable Verbose Logging
```bash
# Set environment variables
MCP_VERY_VERBOSE=true
MCP_LOGGING_STDOUT=true

# Or use command line flags
mcp-atlassian --verbose --log-stdout
```

#### Using MCP Inspector
```bash
# Test your server
npx @modelcontextprotocol/inspector uvx mcp-atlassian

# For local development
npx @modelcontextprotocol/inspector uv --directory /path/to/your/mcp-atlassian run mcp-atlassian
```

#### View Logs
```bash
# macOS
tail -n 20 -f ~/Library/Logs/Claude/mcp*.log

# Linux
tail -n 20 -f ~/.local/share/Claude/logs/mcp*.log

# Windows
type %APPDATA%\Claude\logs\mcp*.log | more
```

## 🔒 Security Best Practices

- **Never share API tokens** or personal access tokens
- **Keep .env files secure** and never commit them to version control
- **Use environment variables** instead of hardcoding credentials
- **Regularly rotate tokens** (every 90 days for PATs)
- **Limit token scopes** to only what's necessary
- **Monitor token usage** for any suspicious activity

## 🤝 Contributing

We welcome contributions to MCP Atlassian! If you'd like to contribute:

1. Check out our [CONTRIBUTING.md](CONTRIBUTING.md) guide for detailed development setup instructions
2. Make changes and submit a pull request
3. Ensure all tests pass before submitting
4. Follow the existing code style and conventions

We use pre-commit hooks for code quality and follow semantic versioning for releases.

## 📚 Additional Resources

- [MCP Documentation](https://modelcontextprotocol.io/introduction)
- [Atlassian REST API Documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)
- [Confluence REST API Documentation](https://developer.atlassian.com/cloud/confluence/rest/v1/intro/)
- [Original Repository](https://github.com/sooperset/mcp-atlassian)

## 📄 License

Licensed under MIT - see [LICENSE](LICENSE) file. This is not an official Atlassian product.

## 🙏 Acknowledgments

- **Original Project**: [@sooperset](https://github.com/sooperset) for creating the excellent MCP Atlassian server
- **Community**: All contributors who have helped improve this project
- **Atlassian**: For providing comprehensive APIs and documentation

---

**Made with ❤️ by [@asafalfa](https://github.com/asafalfa) - Enhanced fork for better developer experience**
