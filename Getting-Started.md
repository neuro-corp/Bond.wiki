Welcome to the Bond wiki!
# Getting Started with Bond

Bond is an agentic coding IDE for Windows that helps you build and modify software using AI.

Bond can understand your project, read and modify files, create new code, and execute commands when needed.

## Requirements

- Windows 10 64-bit or Windows 11
- x64 processor
- At least 4 GB RAM
- At least 2 GB free storage
- An API key from a supported AI provider

## 1. Download Bond

Download the latest version of Bond from the official website:

https://neuro-corp.com/products

You can also find releases and source code on GitHub:

https://github.com/neuro-corp/Bond-Agentic-Coding

Download the latest Windows release and install or launch Bond.

## 2. Choose an AI Provider

Bond uses your own AI API key, so you control which provider and model you use.

Bond supports compatible AI providers such as:

- OpenRouter
- NVIDIA
- OpenAI-compatible API providers

Your API key is used to communicate with the AI model you select.

> **Important:** Never share your API key with anyone or commit it to your project repository.

## 3. Configure Your API Key

Open Bond and go to the AI/provider settings.

1. Select your AI provider.
2. Enter your API key.
3. Select a supported model.
4. Save the configuration.
5. Test the connection.

Once the connection is working, Bond is ready to use.

## 4. Open a Project

Open an existing project folder or select a folder where you want to create a new project.

Bond works directly with the files inside the selected project.

It can work with files such as:

- JavaScript
- TypeScript
- Python
- Dart
- HTML
- CSS
- JSON
- Markdown
- And other text-based source files

## 5. Give Bond a Task

Describe what you want to build or change in natural language.

For example:

> Create a login page with email and password fields. Add validation and display an error message when the credentials are invalid.

Bond analyzes the project and determines which files and actions are required.

Depending on the task, Bond can:

- Read existing files
- Create new files
- Edit existing code
- Search the project
- Run commands
- Inspect command output
- Fix errors
- Continue working based on the results

## 6. Review the Changes

Always review AI-generated changes before using them in production.

Check:

- Modified files
- New files
- Removed code
- Dependencies
- Configuration changes
- Command output
- Application behavior

For important projects, use Git so you can easily review or revert changes.

## Project Intelligence

Bond can maintain project-specific context to reduce repetitive analysis and unnecessary AI requests.

Project information can be stored in Bond's project configuration and updated as the project changes.

This helps Bond understand the structure and purpose of your project during future tasks.

## Commands and Tools

Bond can use tools to perform actions inside your project.

Common actions include:

- File reading
- File creation
- File editing
- Project search
- Command execution
- Command output inspection

Bond displays its activity so you can understand what it is doing while working on your project.

## Using Free AI Models

Bond supports using free or low-cost AI models through compatible providers.

For example, you can use available NVIDIA models through a supported API provider without requiring a paid Bond subscription.

Availability, limits, and pricing depend on the AI provider.

## Troubleshooting

### Bond cannot connect to the AI provider

Check:

1. Your API key is correct.
2. The selected provider is correct.
3. The selected model is available.
4. Your internet connection is working.
5. The provider has not reached its rate limit.

### Bond is not modifying my files

Make sure:

- You opened the correct project folder.
- Bond has permission to access the folder.
- Your request clearly describes the required change.
- The AI provider is responding correctly.

### Commands are failing

Read the command output shown by Bond.

The failure may be caused by:

- Missing dependencies
- Incorrect project configuration
- Missing environment variables
- Invalid commands
- Runtime or compiler errors

You can ask Bond to analyze the error and fix the issue.

## Privacy

Bond is designed around a bring-your-own-key model.

Your AI provider processes requests according to that provider's policies. Review the privacy and data-handling policies of the provider and model you use.

Do not place passwords, private API keys, or other sensitive credentials inside prompts or project files unnecessarily.

## Feedback and Bug Reports

Bond is currently under active development.

If you find a bug or have a feature request, open an issue on the Bond GitHub repository:

https://github.com/neuro-corp/Bond-Agentic-Coding/issues

When reporting a bug, include:

- Bond version
- Windows version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Relevant error messages
- Screenshots or logs when useful

---

**Bond — Agentic Coding IDE for Windows**

Build faster. Let your AI work with your code, not just talk about it.