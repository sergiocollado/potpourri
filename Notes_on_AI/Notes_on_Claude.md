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
 - Manage your MCP servers. By default, a connected MCP server loads only its tool names and instructions into context, and Claude loads a tool's full details when it needs that tool. Each server still takes some space, so if you have servers configured for things unrelated to the current project, consider turning them off.

### Tips for Saving Context Space

**Be specific**. A vague prompt might seem smaller, but it actually costs more context in the long run. Without clear instructions, Claude is forced to explore your codebase more and do its own reasoning — which takes up far more context space than a detailed prompt would.

**Manage your MCP servers**. By default, a connected MCP server loads only its tool names and instructions into context, and Claude loads a tool's full details when it needs that tool. Each server still takes some space, so if you have servers configured for things unrelated to the current project, consider turning them off.

**Use subagents**. Subagents run in parallel with your main agent but have a completely separate context window. For tasks where you only need the answer — like "where are the authentication endpoints located?" — a subagent does the work and returns just a summary to your main agent, keeping your primary context clean.

## Code review

Claude's summary of a task can be true and still leave out changes you'd want to know about. The session that wrote the code isn't the best judge of it either. So check a change twice before you keep it. Read the diff yourself, then have Claude review it from a clean context, without this session's history.

### Read the diff

Start with the diff, which shows the lines removed and added, file by file. Run `/diff` to see your uncommitted changes. It can also show what each of Claude's turns changed.

If it opens above the prompt, use the up and down arrows to move between files and Enter to open one. If it opens as a panel beside the conversation, click a file to jump to it. The panel hides test files and generated files until you click their count line.

A new file that isn't added to git yet shows as untracked, without its lines. To read it, open it in your editor.

As you read, look for three things every time:

 - Changes you didn't ask for, such as an edited config value or a rewritten helper.
 - Tests that got weaker because they were skipped, deleted, or loosened until they passed.
 - New packages and hard-coded values, such as a dependency added for one function or a key written into the code.

Try it on a small signup-form task, where three of the eight files deserve a second look. You don't need to follow every line. Start with the file names, then compare the removed and added lines.

### Undo a wrong change

If the whole change is wrong, run `/rewind`. You can also press `Esc` twice on an empty prompt. Pick the prompt that produced the change, then choose `Restore code and conversation.`

Rewind rolls back the files Claude edited with its file editing tools in your conversation. It also undoes changes that shell commands made to those files afterward. It doesn't roll back files changed only by shell commands, such as a package install.


### Ask for a second opinion

Your own read is the first check. The second is the reviewer that the `Explore → Plan → Code → Commit` lesson asked for. A long session carries everything it has read and decided, which is history you don't want in a reviewer. `/code-review` starts from a clean context, with none of that history. It reports what it finds and edits nothing unless you ask.

The review runs in the background for seconds to a few minutes, then its findings arrive in your conversation. It counts against your usage like any other task, so save it for changes that deserve it.

You can also ask in plain words. If Claude answers inline and doesn't start a review, run the command yourself.

### Decide what to do with each finding

Not every finding needs a fix, so sort each one into one of three piles:

 - Fix now. The problem is real and it matters.
 - Ask why. You can't confirm the finding, or it seems off. A reviewer reading the change cold can miss things too.
 - Leave it. The problem is real but small, so batch it with others for a later session.

## The CLAUDE.md file

### The Problem It Solves

When you open Claude Code in a project with no written instructions, it starts each session knowing little about the project. It has to re-explore your codebase, figure out what dependencies are needed, and understand what features are already implemented. Sometimes it makes assumptions, which makes it harder to steer Claude in the right direction.

`CLAUDE.md` solves this. It's a Markdown file you add to the root of your project, and Claude Code reads it automatically every time you start a session. Think of it as an onboarding script for your codebase. The contents of the `CLAUDE.md` file are appended to your prompt. If your project has an `AGENTS.md` file and there is no `CLAUDE.md` or `CLAUDE.local.md` in your working directory or above it, Claude Code reads `AGENTS.md` instead by default.

### `CLAUDE.md` is for Teams

You can (and should) commit your `CLAUDE.md` to version control so your team benefits from it. There's actually a hierarchy of memory files depending on who they're for:
 - Project-level CLAUDE.md lives in the root directory of your project. Shared with the team.
 - User-level CLAUDE.md lives in your configuration folder. This one is just for you and applies across all your projects. Put your personal preferences here.

### Tips

Save corrections to `CLAUDE.md`. If you keep correcting Claude, like telling it to always use server actions instead of API routes, ask it to add that rule to `CLAUDE.md`. Next time you open the project, it'll know.

Reference project docs. If you have documentation in your project that you want Claude to reference, use the `@` symbol with the file path.

### Try it now

Pick a project with no CLAUDE.md and run `/init`. Read what Claude wrote and cut any line you wouldn't bother telling a new teammate. Add one correction you find yourself repeating, then start a new session and ask for something that correction covers. Did Claude follow it?


