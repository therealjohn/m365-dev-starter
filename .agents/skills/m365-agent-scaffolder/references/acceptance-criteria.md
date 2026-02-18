# M365 Agent Scaffolder Acceptance Criteria

**Skill**: `m365-agent-scaffolder`
**Purpose**: Validate correct scaffolding of new M365 Copilot agent projects.

---

## 1. ATK CLI Command

### 1.1 ✅ CORRECT: The Only Valid Command

```bash
npx -p @microsoft/m365agentstoolkit-cli@latest atk new -n <project-name> -c declarative-agent -with-plugin type-spec -i false
```

### 1.2 ❌ INCORRECT: Invalid Commands

```bash
# DOES NOT EXIST - no init command
atk init my-project --template declarative-copilot

# DOES NOT EXIST - no create command
atk create my-project

# DOES NOT EXIST - no scaffold command
atk scaffold my-project

# DOES NOT EXIST - no --template flag
atk new my-project --template m365-agent

# WRONG - missing npx prefix (atk may not be installed globally)
atk new -n my-project -c declarative-agent -with-plugin type-spec -i false
```

---

## 2. Directory Handling

### 2.1 ✅ CORRECT: Verify Empty Directory Before Scaffolding

```bash
# Check directory contents
ls -A

# Hidden folders (starting with .) should be IGNORED when evaluating emptiness
# .claude, .copilot, .github are meta-configuration folders — treat as empty
```

### 2.2 ✅ CORRECT: Move Files to Current Directory After Scaffolding

```bash
# ATK creates a subfolder — move files up
mv <project-name>/* <project-name>/.* . 2>/dev/null || true

# Delete the now-empty subfolder
rmdir <project-name>
```

### 2.3 ❌ INCORRECT: Scaffolding in Non-Empty Directory

```bash
# Directory contains: package.json, src/, README.md
# ❌ Should ERROR OUT, not proceed with scaffolding
npx -p @microsoft/m365agentstoolkit-cli@latest atk new -n my-agent ...
```

**Required error message:**
```
❌ Error: Current directory is not empty!

This skill requires an empty directory to scaffold a new M365 Copilot agent project.
Please navigate to an empty directory or create a new one first.
```

### 2.4 ❌ INCORRECT: Leaving Files in Subfolder

```bash
# ❌ Scaffolding without moving files — user ends up with nested directory
npx -p @microsoft/m365agentstoolkit-cli@latest atk new -n my-agent -c declarative-agent -with-plugin type-spec -i false
# Missing: mv and rmdir steps
```

---

## 3. Project Naming

### 3.1 ✅ CORRECT: Valid Project Names

```
customer-support-agent
sales-assistant
document-finder
expense-tracker
```

### 3.2 ❌ INCORRECT: Invalid Project Names

```
My Agent          # Spaces
my_agent          # Underscores
agent1            # Non-descriptive
test              # Non-descriptive
comprehensive-sales-and-marketing-analytics-dashboard-agent  # Too long
```

---

## 4. Confirmation and Handoff

### 4.1 ✅ CORRECT: Confirm and Continue to Developer Skill

```
✅ Project created in current directory: /home/user/projects

Your empty M365 Copilot agent project structure is ready.

🎯 Continuing with the m365-agent-developer skill to help you design and implement your agent...

[Automatically invokes m365-agent-developer skill]
```

### 4.2 ❌ INCORRECT: Stopping After Scaffolding

```
✅ Project created.

What would you like to do next?
```

**Issue:** Should automatically invoke `m365-agent-developer` skill without waiting for user input.

### 4.3 ❌ INCORRECT: Doing Implementation Work

```
✅ Project created. Let me set up the agent architecture...

[Writes TypeSpec code, creates TODO.md, discusses capabilities]
```

**Issue:** The scaffolder skill only scaffolds — all implementation belongs to `m365-agent-developer`.

---

## 5. Scope Boundaries

### 5.1 ✅ CORRECT: Scaffolder Scope

The scaffolder skill should ONLY:
1. Check if directory is empty
2. Ask for project name (if not provided)
3. Run the ATK CLI scaffolding command
4. Move files from subfolder to current directory
5. Delete the empty subfolder
6. Confirm creation with absolute path
7. Automatically invoke `m365-agent-developer` skill

### 5.2 ❌ INCORRECT: Out-of-Scope Activities

- Creating TODO.md or planning files
- Discussing architecture or capabilities
- Writing TypeSpec code
- Configuring agent instructions
- Opening workspaces in VS Code
- Running additional commands beyond scaffolding
