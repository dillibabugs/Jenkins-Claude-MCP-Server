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

### Code and Terminal Output

<img width="1844" height="983" alt="Code and Terminal Output" src="https://github.com/user-attachments/assets/207417ee-9f31-4aaf-af29-8996e1dd3484" />

### Installed Dependencies Preview

<img width="1495" height="944" alt="Installed Dependencies Preview" src="https://github.com/user-attachments/assets/3e33cc4e-23e2-40d7-96ee-56c809b1f131" />

---

Now we are going to integrate Claude Desktop with our MCP server code. Follow the settings below:

# Open Claude Desktop Configuration

1. Open **Claude Desktop**.
2. Go to **Files**.
3. Go to **Settings**.
4. Scroll down to **Extensions**.
5. Click on **Manage**.
6. Scroll down to **Local MCP servers**.
7. Click on the **Edit config** button.
8. You will be taken to the file with name `claude_desktop_config` on your machine. Double-click and open the file.

#Claude Desktop App Extensions - Manage Settings

<img width="1454" height="949" alt="image" src="https://github.com/user-attachments/assets/d0a4f7fe-8216-40a0-b553-599c9af4fbf6" />

#Calude MCP Settings

<img width="1457" height="953" alt="image" src="https://github.com/user-attachments/assets/c1ad7be5-c759-49fa-9522-d7615d3d14b1" />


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
### Claude Desktop Chat Interface

<img width="1690" height="777" alt="Claude Desktop Chat Interface" src="https://github.com/user-attachments/assets/71085c16-007f-4e55-b859-1bb81c4311db" />



Save the file.

# Restart Claude Desktop

1. Close **Claude Desktop**.
2. Also stop it from **Task Manager**.
3. Wait for a few seconds.

# Verify MCP Server in Claude Desktop

Now open Claude Desktop and follow the steps below to check if the MCP server is added or not:

1. Open **Claude Desktop**.
2. Go to **Files**.
3. Go to **Settings**.
4. Scroll down to **Extensions**.
5. Click on **Manage**.
6. Scroll down to **Local MCP servers**.
7. Check if the server is added successfully or not.

# Manage Jenkins via Chat

Now go to the chat options and send prompts to manage Jenkins.

