# M365 Agent Developer Acceptance Criteria

**Skill**: `m365-agent-developer`
**Purpose**: Validate M365 Copilot agent TypeSpec implementations, capability configurations, instructions, and deployments.

---

## 1. Agent Declaration

### 1.1 ✅ CORRECT: Complete Agent Declaration

```typespec
@agent("HR Assistant", "Answers HR policy questions using company documents")
@instructions(Prompts.INSTRUCTIONS)
@conversationStarter(#{ title: "Remote Work", text: "What is the remote work policy?" })
@conversationStarter(#{ title: "PTO Balance", text: "How many PTO days do I have left?" })
@conversationStarter(#{ title: "Expense Reports", text: "How do I submit an expense report?" })
namespace HRAgent {
  op oneDriveAndSharePoint is AgentCapabilities.OneDriveAndSharePoint<
    ItemsByUrl = [
      { url: "https://contoso.sharepoint.com/sites/hr" }
    ]
  >;
}
```

### 1.2 ❌ INCORRECT: Missing Instructions or Starters

```typespec
@agent("HR Assistant", "HR assistant")
namespace HRAgent {
  op oneDriveAndSharePoint is AgentCapabilities.OneDriveAndSharePoint;
}
```

**Issues:** No `@instructions`, no `@conversationStarter`, vague description, unscoped capability.

---

## 2. Capability Scoping

### 2.1 ✅ CORRECT: Scoped Capabilities for Focused Agents

```typespec
op oneDriveAndSharePoint is AgentCapabilities.OneDriveAndSharePoint<
  ItemsByUrl = [
    { url: "https://contoso.sharepoint.com/sites/project-phoenix" }
  ]
>;

op email is AgentCapabilities.Email<
  SharedMailbox = "support@contoso.com"
>;

op teamsMessages is AgentCapabilities.TeamsMessages<Urls = [
  { url: "https://teams.microsoft.com/l/channel/19%3a..." }
]>;
```

### 2.2 ❌ INCORRECT: Unscoped Capabilities for a Focused Agent

```typespec
// Agent is "Project Phoenix Tracker" but has access to everything
op oneDriveAndSharePoint is AgentCapabilities.OneDriveAndSharePoint;
op email is AgentCapabilities.Email;
op teamsMessages is AgentCapabilities.TeamsMessages;
```

**Issue:** Violates principle of least privilege — a project-specific agent should not have tenant-wide access.

### 2.3 ❌ INCORRECT: Scoping Done in Instructions Instead of Capabilities

```typespec
// Scoping belongs in capability definition, NOT instructions
@instructions("""
  Only search documents in the HR SharePoint site.
""")
namespace HRAgent {
  op oneDriveAndSharePoint is AgentCapabilities.OneDriveAndSharePoint; // Unscoped!
}
```

**Issue:** Scoping MUST be done in capability definitions, not instructions.

---

## 3. Instructions

### 3.1 ✅ CORRECT: Specific, Structured Instructions

```typespec
namespace Prompts {
  const INSTRUCTIONS = """
    # Role and Purpose
    You are an HR Policy Assistant for Contoso. Your role is to answer
    questions about company policies using documents from the HR SharePoint site.

    ## WHEN TO USE CAPABILITIES
    **OneDrive:** Search for policies, handbooks, FAQ documents
    **HR API:** Look up personal employee data (PTO, pay stubs)

    ## RESPONSE FORMAT
    - Always cite the source document and section
    - Use bullet points for policy lists
    - If answer isn't found, direct to hr@contoso.com

    ## CONSTRAINTS
    - Do not provide legal or medical advice
    - Do not modify employee records
    - Always confirm before creating tickets

    ## ERROR HANDLING
    - If document not found: "I searched the knowledge base but didn't find that information."
    - If API error: "I'm having trouble accessing the system right now."
  """;
}
```

### 3.2 ❌ INCORRECT: Vague or Missing Instructions

```typespec
@instructions("""
  You are a helpful assistant. Help users with their questions.
  Be friendly and professional.
""")
```

**Issues:** No role definition, no capability usage guidance, no error handling, no constraints.

### 3.3 ❌ INCORRECT: Instructions Exceeding 8000 Characters

Instructions have a strict 8000 character limit. Exceeding this causes compilation failures.

---

## 4. Conversation Starters

### 4.1 ✅ CORRECT: Specific, Actionable Starters (3-6)

```typespec
@conversationStarter(#{ title: "Remote Work", text: "What is the remote work policy?" })
@conversationStarter(#{ title: "PTO Balance", text: "How many PTO days do I have left?" })
@conversationStarter(#{ title: "Expense Reports", text: "How do I submit an expense report?" })
@conversationStarter(#{ title: "Benefits Contact", text: "Who do I contact about benefits?" })
```

### 4.2 ❌ INCORRECT: Generic or Too Many Starters

```typespec
@conversationStarter(#{ title: "Greeting", text: "Hello" })
@conversationStarter(#{ title: "Help", text: "Help me" })
@conversationStarter(#{ title: "Capabilities", text: "What can you do?" })
```

**Issues:** Too generic, doesn't showcase capabilities, doesn't guide users.

---

## 5. API Plugin Actions

### 5.1 ✅ CORRECT: Well-Documented Action with Confirmation

```typespec
@service
@server(Environment.API_ENDPOINT, "Ticket System")
@actions(#{
  nameForHuman: "Support Tickets",
  descriptionForHuman: "Manage support tickets.",
  descriptionForModel: "Use when user asks about support tickets.",
  legalInfoUrl: "https://contoso.com/legal",
  privacyPolicyUrl: "https://contoso.com/privacy"
})
namespace TicketAPI {
  @doc("Create a new support ticket")
  @route("/api/tickets")
  @post
  @capabilities(#{
    confirmation: #{
      type: "modal",
      title: "Create Support Ticket",
      body: """
        Creating a ticket:
          * **Title**: {{ function.parameters.title }}
          * **Priority**: {{ function.parameters.priority }}
        """
    }
  })
  op createTicket(@body request: CreateTicketRequest): Ticket | ErrorResponse;
}
```

### 5.2 ❌ INCORRECT: Missing Documentation and No Confirmation for Write Operations

```typespec
@service
@server("https://api.example.com", "API")
namespace TicketAPI {
  @route("/tickets")
  @post
  op createTicket(@body request: CreateTicketRequest): Ticket;
}
```

**Issues:** Missing `@actions` metadata, missing `@doc`, no confirmation for POST operation, hardcoded server URL.

---

## 6. Model Design

### 6.1 ✅ CORRECT: Documented Models with Proper Typing

```typespec
@doc("Represents a support ticket")
model Ticket {
  @doc("Unique ticket identifier")
  id: string;

  @doc("Current ticket status")
  status: TicketStatus;

  @doc("Ticket priority level")
  priority: Priority;

  @doc("Optional assignee email")
  assignee?: string;
}

@doc("Ticket status values")
enum TicketStatus {
  @doc("Ticket is open") Open: "open",
  @doc("Work in progress") InProgress: "in-progress",
  @doc("Ticket is resolved") Resolved: "resolved",
  @doc("Ticket is closed") Closed: "closed",
}
```

### 6.2 ❌ INCORRECT: Undocumented Models with Weak Typing

```typespec
model Ticket {
  id: string;
  status: string;    // Should be an enum
  priority: string;  // Should be an enum
}
```

**Issues:** No `@doc` decorators, string instead of enum for constrained values.

---

## 7. Triple-Quoted String Indentation

### 7.1 ✅ CORRECT: All Lines Aligned with Closing Quotes

```typespec
namespace Prompts {
  const INSTRUCTIONS = """
    You are a helpful assistant.

    ## Core Capabilities
    - Search documents
    - Answer questions
    """;
}
```

### 7.2 ❌ INCORRECT: Inconsistent Indentation

```typespec
namespace Prompts {
  const INSTRUCTIONS = """
You are a helpful assistant.

## Core Capabilities
- Search documents
  """;
}
```

**Issue:** TypeSpec requires all lines in triple-quoted strings to have the same indentation as the closing quotes.

---

## 8. Deployment Workflow

### 8.1 ✅ CORRECT: Always Deploy After Edits

```bash
# 1. Compile TypeSpec
npm run compile

# 2. Provision/deploy
npx -p @microsoft/m365agentstoolkit-cli@latest atk provision --env local

# 3. Provide test URL to user
# https://m365.cloud.microsoft/chat/?titleId=U_{M365_TITLE_ID}
```

### 8.2 ❌ INCORRECT: Returning Without Deploying

```bash
# Making changes to TypeSpec and stopping here
npm run compile
# ❌ Missing: atk provision
# User cannot test changes!
```

**Issue:** Changes are not reflected in M365 Copilot until deployed. Always provision after edits.

### 8.3 ✅ CORRECT: Version Bump for Shared Agent Re-Provisioning

```bash
# 1. Bump version in env file
# APP_VERSION=1.0.1

# 2. Compile
npm run compile

# 3. Re-provision
npx -p @microsoft/m365agentstoolkit-cli@latest atk provision --env dev
```

### 8.4 ❌ INCORRECT: Re-Provisioning Shared Agent Without Version Bump

```bash
# Shared agent already has M365_TITLE_ID
# ❌ Missing version bump — will cause "version conflict" error
npx -p @microsoft/m365agentstoolkit-cli@latest atk provision --env dev
```

---

## 9. Environment Configuration

### 9.1 ✅ CORRECT: Using Environment Constants

```typespec
@server(Environment.API_ENDPOINT, "My API")
```

### 9.2 ❌ INCORRECT: Hardcoded Values or Editing env.tsp

```typespec
// ❌ Hardcoded URL
@server("https://api.example.com", "My API")

// ❌ Never manually edit env.tsp — it's auto-generated
// Edit .env files in env/ directory and run npm run generate:env
```

---

## 10. Naming Conventions

### 10.1 ✅ CORRECT: Consistent Naming

```typespec
model CreateTicketRequest { ... }  // PascalCase for models
enum TicketStatus { ... }          // PascalCase for enums
op searchTickets(...): ...;        // camelCase for operations
ticketId: string;                  // camelCase for properties
```

### 10.2 ❌ INCORRECT: Inconsistent Naming

```typespec
model create_ticket_request { ... }  // snake_case
model ticket { ... }                 // lowercase
op SearchTickets(...): ...;          // PascalCase for operation
TicketID: string;                    // PascalCase for property
```
