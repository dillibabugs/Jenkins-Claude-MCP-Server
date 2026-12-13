# Jenkins MCP Server Setup Guide for Claude Desktop

Follow these instructions to set up and configure the Jenkins MCP server with Claude Desktop.

# Download Claude Desktop

https://claude.com/download

# Download and Install Node.js LTS Version in your Local Machine

https://nodejs.org/en/download

# Check the Node.js Version

Go to terminal and execute the following command:

```bash
node --version
```

# Clone the Repository

```bash
git clone thisrepourl.git
```

# Install Dependencies and Build Code

Open VS Code terminal in the current folder where the MCP code exists, and execute the following command to npm install and build code:

```bash
npm install
```

<img width="1844" height="983" alt="image" src="https://github.com/user-attachments/assets/207417ee-9f31-4aaf-af29-8996e1dd3484" />

<img width="1495" height="944" alt="image" src="https://github.com/user-attachments/assets/3e33cc4e-23e2-40d7-96ee-56c809b1f131" />


# Open Claude Desktop Configuration

Go to Claude Desktop --> go to Files --> go to Settings --> scroll down to Extensions --> Click on Manage --> scroll down to Local MCP servers --> Click on Edit config button.

You will be taken to the file with name `claude_desktop_config` on your machine. Double-click and open the file.

# Add Jenkins MCP Server Configuration

Add this block with required details inside `"mcpServers": { }`:

```json
{
  "mcpServers": {
    "jenkins-server": {
      "command": "node",
      "args": [
        "C:/Users/sonal/Documents/DevOps/DevOpswithAI/jenkins-mcp-server-new/index.js"
      ],
      "env": {
        "JENKINS_URL": "<your jenkins URL>",
        "JENKINS_USER": "admin",
        "JENKINS_API_TOKEN": "<your jenkins api token>"
      }
    }
  }
}
```

Save the file.

# Restart Claude Desktop

After this, close Claude Desktop --> also stop it from Task Manager --> wait for a few seconds.

# Verify MCP Server in Claude Desktop

Now open Claude Desktop and go to the below path to check if the MCP server is added or not:

Go to Claude Desktop --> go to Files --> go to Settings --> scroll down to Extensions --> Click on Manage --> scroll down to Local MCP servers --> Check if the server is added successfully or not.

# Manage Jenkins via Chat

Now go to the chat options and send prompts to manage Jenkins.

<img width="1690" height="777" alt="image" src="https://github.com/user-attachments/assets/71085c16-007f-4e55-b859-1bb81c4311db" />
