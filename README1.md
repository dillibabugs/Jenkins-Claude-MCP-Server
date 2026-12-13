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

# Generate Jenkins API Token (Admin User)

Since we are going to manage all Jenkins operations via Claude, you must generate an API token from an **admin user** or a user with **administrator privileges**.

1. Log in to your **Jenkins Dashboard** using your **admin** user account.
2. Click on your **Username** in the top-right corner of the page.
3. Click on **Security** (or **Configure** on older Jenkins versions) from the left-hand menu.
4. Scroll down to the **API Token** section.
5. Click on the **Add new Token** button.
6. Enter a descriptive name for your token (e.g., `claude-mcp-token`).
7. Click **Generate**.
8. **Copy and save the generated token immediately** — Jenkins will not display it again once you leave or refresh the page. You will use this value for `JENKINS_API_TOKEN` in the configuration file below.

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

### Claude Desktop App Extensions - Manage Settings

<img width="1454" height="949" alt="Claude Desktop App Extensions - Manage Settings" src="https://github.com/user-attachments/assets/d0a4f7fe-8216-40a0-b553-599c9af4fbf6" />

### Claude MCP Settings

<img width="1457" height="953" alt="Claude MCP Settings" src="https://github.com/user-attachments/assets/c1ad7be5-c759-49fa-9522-d7615d3d14b1" />

# Add Jenkins MCP Server Configuration (For Mac)

> **Note:** The configuration below is for **macOS**. (Windows MCP configuration will be added later.)

That JSON is Claude Desktop's local config file (`~/Library/Application Support/Claude/claude_desktop_config.json` on Mac), not VS Code's config. If your `claude_desktop_config.json` already contains keys like `"coworkUserFilesPath"` and `"preferences"`, add `"mcpServers"` directly as a top-level key alongside them:

```json
{
  "coworkUserFilesPath": "/Users/babugs/Claude",
  "mcpServers": {
    "jenkins-server": {
      "command": "node",
      "args": [
        "/Users/babugs/path/to/jenkins-mcp-server-new/index.js"
      ],
      "env": {
        "JENKINS_URL": "<your jenkins URL>",
        "JENKINS_USER": "admin",
        "JENKINS_API_TOKEN": "<your jenkins api token>"
      }
    }
  },
  "preferences": {
    "coworkBrowserToolsEnabled": false
  }
}
```

> **Note:** Keep your full existing `"preferences"` block intact right below `"mcpServers"` (only the top-level structure is shown above for clarity). After saving, fully quit and reopen Claude Desktop so it loads the server.

### Claude Config Mac - Before Change

<img width="829" height="1040" alt="Config Before on Mac" src="https://github.com/user-attachments/assets/4de7aeb5-494a-41d3-9e27-1d9f0fea9585" />

### Claude Config Windows

<img width="1690" height="777" alt="Claude Config Windows" src="https://github.com/user-attachments/assets/71085c16-007f-4e55-b859-1bb81c4311db" />

Save the file.

# Restart Claude Desktop

1. Close **Claude Desktop**.
2. Quit the app completely (`Cmd + Q` / Activity Monitor on Mac, or Task Manager on Windows).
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

### Example Prompts to Get Started

Here are some basic prompts you can try in Claude Desktop to manage your Jenkins server:

* **Check Jenkins Connection & System Info:**
  > "Check the Jenkins server status and show me the system information."
* **List All Jobs / Pipelines:**
  > "List all Jenkins jobs and their current build status."
* **Trigger a Build:**
  > "Trigger a build for the `<job-name>` job."
* **Trigger a Parameterized Build:**
  > "Run `<job-name>` with parameter `BRANCH=main` and `ENV=staging`."
* **Check Build Status & Logs:**
  > "Get the console output for the latest build of `<job-name>` and tell me why it failed."
* **View Build History:**
  > "Show me the last 5 builds for `<job-name>` along with their duration and status."
* **Manage Queue & Nodes:**
  > "Show the current Jenkins build queue and check if all agents/nodes are online."
* **Enable or Disable a Job:**
  > "Disable the `<job-name>` job in Jenkins."
