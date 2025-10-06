# AWS MCP Browser-Free Client

## 🚀 **No Browser Required MCP Client**

A complete solution for connecting to AWS-deployed MCP servers without browser OAuth callbacks.

### ✅ **Key Features**
- **No Browser Required**: Direct username/password authentication with AWS Cognito
- **Command Line Parameters**: Pass state codes for weather alerts
- **Real Weather Data**: Live National Weather Service integration  
- **SSE Support**: Handles StreamableHTTP transport responses
- **Secure**: JWT token authentication

## 🎯 **Quick Start**

### **1. Setup Environment:**
```bash
export MCP_SERVER_URL="https://your-endpoint/weather-nodejs/mcp"
export COGNITO_USER_POOL_ID="your-pool-id"
export OAUTH_CLIENT_ID="your-client-id"
export OAUTH_CLIENT_SECRET="your-client-secret"
export COGNITO_USERNAME="your-username"
export COGNITO_PASSWORD="your-password"
```

### **2. Run Client:**
```bash
# Default (WA state)
python working_mcp_client.py

# Specific state
python working_mcp_client.py CA
python working_mcp_client.py TX
python working_mcp_client.py FL
```

## 📁 **Files**

- `working_mcp_client.py` - Browser-free MCP client (main file)
- `BROWSER_FREE_CLIENT.md` - Detailed documentation
- `cognitoupdates.md` - Cognito configuration guide

## 🔧 **Based On**

This solution is based on the AWS Guidance for Deploying Model Context Protocol Servers:
https://github.com/aws-solutions-library-samples/guidance-for-deploying-model-context-protocol-servers-on-aws

## 🌟 **Benefits**

- ✅ Bypasses browser OAuth callback issues
- ✅ Works in headless environments
- ✅ Simple standalone Python script
- ✅ No complex dependencies required
- ✅ Direct API authentication
