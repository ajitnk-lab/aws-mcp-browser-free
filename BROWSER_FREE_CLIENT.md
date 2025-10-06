# Browser-Free MCP Client

## 🚀 **No Browser Required Solution**

This repository now includes a **browser-free MCP client** that bypasses OAuth callback issues by using direct API authentication.

### ✅ **Key Improvements**
- **No Browser Required**: Direct username/password authentication with AWS Cognito
- **Command Line Parameters**: Pass state codes for weather alerts  
- **Real Weather Data**: Live National Weather Service integration
- **SSE Support**: Handles StreamableHTTP transport responses
- **Secure**: JWT token authentication

## 📁 **New Files Added**

- `working_mcp_client.py` - Browser-free MCP client (standalone)
- `cognitoupdates.md` - Cognito configuration changes for direct API auth
- `BROWSER_FREE_CLIENT.md` - This documentation

## 🎯 **Usage**

### **Setup Environment Variables:**
```bash
export MCP_SERVER_URL="https://your-cloudfront-endpoint/weather-nodejs/mcp"
export COGNITO_USER_POOL_ID="your-pool-id"
export OAUTH_CLIENT_ID="your-client-id"
export OAUTH_CLIENT_SECRET="your-client-secret"
export COGNITO_USERNAME="your-username"
export COGNITO_PASSWORD="your-password"
```

### **Run Client:**
```bash
# Default (WA state)
python working_mcp_client.py

# Specific state
python working_mcp_client.py CA
python working_mcp_client.py TX
python working_mcp_client.py FL
```

## 🔧 **How It Works**

1. **Direct Cognito Authentication** - No browser OAuth callback
2. **JWT Token Retrieval** - Uses boto3 admin_initiate_auth
3. **MCP Protocol Communication** - JSON-RPC 2.0 over HTTPS
4. **SSE Response Parsing** - Handles StreamableHTTP transport
5. **Weather Data Retrieval** - Real-time alerts and forecasts

## 🌟 **Benefits Over Original**

- ✅ **Bypasses browser OAuth callback issues**
- ✅ **Works in headless environments** 
- ✅ **Simple standalone Python script**
- ✅ **No complex dependencies or SDK required**
- ✅ **Direct API authentication**

See `cognitoupdates.md` for detailed Cognito configuration changes required.
