## What is Claude Code?


### What Separates Claude Code from Claude?

If you've used Claude.ai before, you might be wondering what makes Claude Code different. Unlike Claude.ai, Claude Code has direct access to your files,
your terminal, and your entire codebase. Instead of copying and pasting code back and forth, it goes in and does the work itself.

The key differentiator is that Claude Code works as an AI Agent.

### What is an Agent?

An AI Agent is software that can interact with its environment and perform actions to complete a defined goal. 
At its core, this works by having a large language model operating in a loop in real time. AI Agents can have access 
to tools, external services, or even other AI Agents to help reach their goals.


### What Can Claude Code Actually Do?

Here's what that looks like in practice:

 - Read and understand your codebase. You can ask Claude Code to explain a feature or trace a bug throughout your code.
 - Edit files across your project. Claude Code can refactor a function and update every file that references it.
 - Run terminal commands. It can execute your build script, run your tests, install packages, and use the output to decide what to do next.
 - Search the web. If it needs documentation or the latest API references, it can look that up for you.

### Using Claude Code Effectively

To use Claude Code effectively, keep these three concepts in mind:
 - The **context window**. Think of this as Claude's working memory. It can hold a lot, but not everything at once. This is where the "agentic" aspect comes in — Claude finds strategic ways to locate answers within your codebase without loading the entire thing into context.
 - You control its permissions. Claude Code's permission modes let you choose how hands-on to be: it can ask you before running commands or making changes, or run in auto mode, where a background safety check screens most actions instead. You're always in control, whether you prefer a hands-on or hands-off approach.
 - It can make mistakes. Just like any tool, Claude Code isn't perfect. It might misunderstand your intent, introduce a bug, or over-engineer a solution. Staying in the loop helps you catch these early.

## How Claude Code works

### The Agentic Loop

Claude Code is best explained through the agentic loop:
 - You enter a prompt into Claude Code.
 - Claude gathers the context it needs by interacting with the model, which returns text or a tool call that Claude Code can execute.
 - It takes action — for example, editing a file or running a command.
 - It verifies the results and determines whether they achieve what your prompt set out to do.
 - If they do, Claude finishes and waits for the next prompt. If they don't, it loops back and tries again until the results are complete and verifiable.

Throughout this loop, you can add context, interrupt, or steer the model to help guide it toward your goal.

### Context

Claude has a context window that determines how much of your conversation, file contents, command outputs, and more it can store and reference. Once you reach that limit, Claude Code compacts your conversation — automatically determining what it can remove or summarize to bring the context window back down to a usable size.

### Tools

Tools are the backbone of how agents work. Most AI assistants simply take text in and return text out. Tools let Claude Code determine when to execute code to get closer to completing a task. This could be a file-reading tool, a web search tool, or any number of other capabilities. Claude Code uses semantic understanding to determine when to call a tool and how to use the output.

### Permissions

Claude Code has several permission modes:

 - Manual: Claude asks for explicit permission before editing a file or running a shell command, apart from a built-in set of read-only commands like ls and git status.
 - Accept edits: Files are edited without asking, and common filesystem commands like `mkdir`, `mv`, and `rm` run without asking too. Other commands ask as they do in manual mode.
 - Plan mode: Claude reads files and runs shell commands to explore, without editing your source files, and compiles a plan of action before starting any work.
 - Auto mode: Claude works without routine permission prompts while a classifier checks most actions in the background, targeted at blocking actions that are irreversible, destructive, or aimed outside your environment. When something is blocked, Claude usually finds a safer approach or asks you for the go-ahead.

Which mode a new session starts in depends on your Claude Code version and settings.

You can configure all of this in your settings file. Be cautious when skipping permissions — giving Claude Code free rein to run commands means a mistake could be harder to catch before it happens.

### Choosing a Permission Mode

You can choose how much oversight to keep while Claude works. Press `Shift + Tab` to cycle between modes.

 - Manual mode: Claude asks permission before it edits a file or runs a command, apart from a built-in set of read-only commands like ls and git status.
 - Accept edits mode: File edits and common filesystem commands like mkdir, mv, and rm are automatically approved, but other commands ask as they do in manual mode.
 - Auto mode: Claude works without routine permission prompts while a background safety check screens most actions; when something is blocked, Claude usually finds a safer approach or asks you for the go-ahead.

### Plan Mode

Within the `Shift + Tab` menu is Plan Mode. Plan mode takes your prompt, then reads files and runs shell commands to analyze your codebase and research your suggested implementation, without editing your source files. It will ask clarifying questions along the way, then return a detailed plan it can execute.

Plan mode is great for planning complex changes or doing a safe code review. Many times you'll be asking Claude to handle multi-step implementations toward a feature, and this is exactly where Plan Mode excels.

## The explore → plan → code → commit workflow

### Explore and Plan

The fastest way to handle these first two steps is with Plan Mode. In plan mode, Claude can't edit files. It reads files and runs shell commands to explore, gathering information about how it will tackle the implementation.

To enter plan mode, press `Shift + Tab` until the status bar shows `plan mode on`. Then write a prompt.

Claude will read relevant files, run some web searches, and give you a plan of action. Review it and decide if it meets your criteria. If not, ask it to revise specific areas.

### Code

Once the plan looks good, select one of the `Yes` options to accept it and let Claude work through the list items. The option you pick sets your permission mode. One has Claude ask you before each edit. The other runs in auto mode with a background safety check screening most actions, or auto-accepts file edits if auto mode isn't available to you.

Claude will do its best to troubleshoot before considering the plan "finished," but at times you'll need to step in. This is the benefit of working with Plan Mode — after execution, you also have the context of how you got to the results, which helps guide Claude's next decisions.

A few tips to make the coding phase smoother:

 - Define success criteria. For Claude to be confident in its results, it needs to be clear on what "correct" looks like. Make this explicit when writing your plan.
 - Add tools. Tools that help Claude complete its goals remove a lot of back and forth. For example, if you're building web UIs, install the Claude in Chrome extension so Claude Code can control a browser tab and test the UI directly.
 - Include a test suite. Give Claude a test suite it can continuously validate against. Claude can even write tests for you. Before handing this off, make sure the tests are a reliable source of truth to avoid false positives.

### Commit

Once you've tested the changes yourself and are happy with the results, it's time to push your code. Before you commit, run a subagent code reviewer to look at your work. A subagent gets a fresh pair of eyes on the codebase — it doesn't carry the bias the main agent might have from the session.

## Context management

### What is the Context Window?

Think of the context window as the amount of space Claude can hold in its memory. Whenever you enter a prompt, Claude reads a file, runs a tool call, or receives a tool call result, it's all adding to the context window. Since there's a finite amount of space, it becomes important to optimize how you use it.

### What Happens When Context Fills Up

When you approach the limit, the context window is automatically compacted. Compaction summarizes important details and removes unnecessary tool call results to free up space. Note that this process can potentially lose details.

### Commands

You can run compaction manually with the `/compact` command. This compacts everything up to that point. It's handy when you want to free up context space while keeping a memory of what you previously worked on.

If you want to completely start from scratch with no memory of the previous session, run `/clear`. This removes everything.

To check the state of your context, run the `/context` command. You'll get a high-level overview of your context size, the categories taking up the most space, and a visual graphic showing the breakdown.

## When to Use Which

A general rule of thumb:
 - Use `/compact` when you're working on a specific feature and running up against the context limit but need to continue. Keeping the context relevant to your current feature is important.
 - Use `/clear` when you want to start a new feature. You don't want the previous conversation to introduce bias into something new. For things you want Claude to remember across sessions, put them in your CLAUDE.md file so it doesn't have to rediscover things from scratch.


### Tips for Saving Context Space

Be specific. A vague prompt might seem smaller, but it actually costs more context in the long run. Without clear instructions, Claude is forced to explore your codebase more and do its own reasoning — which takes up far more context space than a detailed prompt would.

Manage your MCP servers. By default, a connected MCP server loads only its tool names and instructions into context, and Claude loads a tool's full details when it needs that tool. Each server still takes some space, so if you have servers configured for things unrelated to the current project, consider turning them off.

Use subagents. Subagents run in parallel with your main agent but have a completely separate context window. For tasks where you only need the answer — like "where are the authentication endpoints located?" — a subagent does the work and returns just a summary to your main agent, keeping your primary context clean.
