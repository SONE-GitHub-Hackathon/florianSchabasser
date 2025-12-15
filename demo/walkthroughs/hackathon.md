# **GitHub Copilot Agent Mode & MCP Demo**

## General Copilot Features

### Demo: Code Completion and Context Awareness

Show Copilot's ability to understand context and provide relevant code completions.

- **What to show:** Context-aware code completions in both API and Frontend projects.
- **Why:** Demonstrate how Copilot can speed up coding by providing relevant suggestions based on the current file and
  project context.
- **How:**
    1. Create a new branch for the demo: `unsafe`
    2. Open a file in the API project (e.g., `api/repositories/ordersRepo.ts`).
    3. Add a new method to fetch orders by name. Write a comment describing the method, then start typing the method
       signature.
    4. Show how Copilot suggests the complete method implementation based on the comment and existing code patterns.
    5. Inline query parameter to sql statement to demonstrate code reviews.
    6. Open the file in the API project (e.g., `api/routes/product.ts`).
    7. Add a new route to partially update a product. Write a comment describing the route, then start typing the route
       handler.
    8. Show how Copilot suggests the complete route implementation based on the comment and existing code patterns.
    9. Accept the suggestions and explain how Copilot understands the context of the project to provide relevant code.
    10. Commit the changes to the `unsafe` branch.
    11. Push the branch to the remote repository.
    12. Create a Pull Request from the `unsafe` branch to `main` with summary and assign copilot.

### Demo: Automated Unit Test Generation and Coverage Analysis

- **What to show:** Automated unit test generation, coverage analysis, and self-healing capabilities.
- **Why:** Demonstrate how Copilot can help ensure code quality by generating comprehensive tests, analyzing coverage,
  and self-healing failing tests.
- **How:**
    1. Create a new branch from main eg `test-coverage`
    2. Open the `api/routes/supplier.ts` file.
    3. Show that there are no tests for the Supplier routes in `api/routes/supplier.test.ts`.

- **Approach 1 – Custom Prompt (Recommended for demos):**
    1. Open the [demo-unit-test-coverage.prompt.md](../.github/prompts/demo-unit-test-coverage.prompt.md) file
    2. Show the prompt structure: pre-configured for Agent mode, comprehensive tool list, detailed testing requirements
    3. Explain how it includes specific coverage requirements, CRUD operations, error handling, etc.
    4. Click "Run" to execute the automated test generation
    5. Show how it creates comprehensive test files for both Product and Supplier routes
    6. Demonstrate the self-healing capabilities when tests fail

- **Approach 2 – Manual Chat (For deeper explanation):**
    1. Ask Copilot to `run tests, analyze coverage and add missing Branch tests to include tests for untested scenarios`
    2. Show Agent working on the tests and adding new tests for the API Branch route
    3. Show Copilot "self-healing" (if tests fail)
    4. Accept the changes
    5. Ask Copilot to `add tests for the Product route` to show generation of new tests

- **Approach 3 – Copilot Coding Agent:**
    1. Create an Issue in the repo for improving test coverage `Improve test coverage for API` from the file
       `demo/issues/improve-test-coverage-api.md`. Assign this to Copilot.
    2. Show how Copilot Coding Agent picks up the issue, creates a PR with the necessary tests, and self-heals any
       failing tests.
    3. Review the PR.

- **Key Takeaway**: Custom prompts can encapsulate testing best practices and ensure comprehensive coverage
  automatically.

### Demo: Using Vision and Agent to Generate Cart Functionality

> [!NOTE]
> **Quick Start Option**: Use the `demo-cart-page.prompt.md` custom prompt for an automated demo. This prompt will have
> Agent Mode implement the complete Cart Page functionality automatically with proper context and tools pre-configured.

- **What to show:** "Vibe coding" using Agent Mode and Vision to complete complex tasks, plus demonstrate custom prompt
  efficiency.
- **Why:** Demonstrate how Copilot Vision can detect design patterns, how Agent can understand a codebase and create
  complex changes over multiple files, and how custom prompts can streamline complex demos.

- **How:**
    1. Create a new branch from main eg `add-cart-page`
    2. Open the file `../docs/design/cart.png` to show the Cart Page design
    3. Run the App to show the original code. Once the site starts, click on "Products" in the NavBar and show the
       Product Page. Add an item to the Cart – note that nothing actually happens, except a message saying, "Added to
       Cart". Explain that there is no Cart in the frontend app currently.

#### Approach 1 – Manual Chat

1. Open Copilot and switch to "Plan" mode.
2. Attach the [cart image](../docs/design/cart.png) using the paperclip icon or drag/drop to add it to the chat.
3. Enter the following prompt:
    ```txt
    I need to implement a simple Cart Page. I also want a Cart icon in the NavBar that shows the number of items in the Cart.
    ```
4. Highlight that Copilot has suggested changes and planned the components to add/modify.
5. (OPTIONAL if you have the GitHub MCP Server configured): Ask Copilot to
   `create an issue in my repo to implement the Cart page and Cart icon`.
   Show the issue in the repo
6. Switch to "Agent" mode in Copilot Chat. Switch to `Claude 3.5 Sonnet` (a good implementation model) and enter this
   prompt:
    ```txt
    Implement the changes.
    ```
7. Show Copilot's changes and how you can see each one and Keep/reject each one.
8. Accept Copilot's suggested fixes.
9. Go back to the Frontend app. Navigate to Products. Show adding items to the cart (note the icon updating). Click on
   the Cart icon to navigate to the Cart page. Show the total, and adding/removing items from the cart.

#### Approach 2 – Custom Prompt (Recommended for demos)

1. Open the [demo-cart-page.prompt.md](../.github/prompts/demo-cart-page.prompt.md) file
2. Show the prompt structure: mode: 'agent', comprehensive tool list, detailed context about the current state
3. Attach the [cart image](../docs/design/cart.png) to the prompt
4. Click "Run" to execute the entire cart implementation automatically
5. Show how the custom prompt handles the complete workflow with proper context

- **Key Takeaway**: Custom prompts provide consistency and can encapsulate complex workflows that would otherwise
  require multiple manual steps.

## 🛠️ MCP Server Setup

To showcase extended capabilities:

1. Install Docker/Podman for the GitHub MCP server
2. Use VS Code command palette:
    - `MCP: List servers` -> `playwright` -> `Start server`
    - `MCP: List servers` -> `github` -> `Start server`
3. Configure with a GitHub PAT (required for GitHub MCP server)

### Demo: Using Copilot to plan new features

- **What to show:** Using a Plan Mode to help you define your issue and prompt, including a design image
- **Why**: Helping users clarify their requirements and show how to use plan mode to structure work for Agent or Ask
  modes.
- **How:**
    1. Select "Plan" in the Chat mode
    2. Enter a vague prompt: `I want to allow new users to register`.
    3. Switch to "Agent" in the Chat mode
    4. Create a new issue in the repo with the prompt `Create an issue for this feature`.
    5. Show to create a agent prompt to implement the feature from the plan with the prompt
       `Create a customer agent prompt for this feature`.

### Demo: Custom Prompt Files and Reusable Workflows

- **What to show:** Reusing custom prompts to streamline AI-native workflow and demonstrate prompt engineering best
  practices
- **Why:** Demonstrate how Copilot and VSCode use custom prompts to help streamline AI-native workflows, keep developers
  in the flow, and provide consistent, repeatable results.
- **How:**
    1. **Model Comparison Prompt**: Show the [model-compare.prompt.md](../.github/prompts/model-compare.prompt.md) file
       in the prompts directory. Explain the YAML frontmatter (mode: 'agent', description, tools). Click the Run button
       in the top (or use Command Palette → "Prompts: Run Prompt") and show how it automatically selects Agent mode,
       fetches live documentation, and updates the comparison markdown file.
    2. **Quick Demo Prompts**: Show the available demo prompts in the `.github/prompts/` directory:
        - `demo-cart-page.prompt.md` - Complete cart implementation with vision
        - `demo-unit-test-coverage.prompt.md` - Automated test generation and coverage analysis
    3. **Custom Chat Modes**: Show `Plan`, `ModelSelection` and `BDD` modes - each outlined below.

### Demo: Custom Instructions and Repository Configuration

- **What to show:** Copilot's **Custom Instructions** feature using the existing `.github/copilot-instructions.md`
  configuration.
- **Why:** Demonstrate that Copilot can be customized and personalized for internal libraries, coding standards, and
  team practices that don't exist in the foundational models.
- **How:**
    1. Show the existing [.github/copilot-instructions.md](../.github/copilot-instructions.md) file in the repository
    2. Explain how this file provides context about:
        - Repository information (owner, repo name)
        - Architecture references
        - Build and testing instructions
    3. Update the custom instructions file by hand, adding these additional guidelines
       ```markdown
       ## Additional Guidelines for REST APIs
          
            For REST APIs, use the following guidelines:
            
            * Use descriptive naming
            * Add Swagger docs for all API methods
            * Implement logging and monitoring using [TAO](../docs/tao.md)
              - assume TAO is installed and never add the package
            ```
    4. Show the [TAO](./tao.md) documentation to demonstrate the fictional internal library
    5. Ask Copilot to `add observability to the Supplier route using our internal standards`
    6. Show how Copilot uses the custom instructions to implement TAO observability patterns
    7. **Note**: Explain that this will not compile since TAO doesn't really exist - this demonstrates how custom
       instructions can reference internal frameworks
    8. **Key Takeaway**: Custom instructions allow teams to encode their specific practices, internal libraries, and
       coding standards

### Demo: Copilot and Application Security

- **What to show:** Copilot's ability to understand and remediate security vulnerabilities
- **Why:** Demonstrate that Copilot can be used to scale AppSec by bringing security expertise to Developers directly.
- **How:**
    1. Open Copilot Chat and switch to `Ask` mode.
    2. Ask Copilot to `analyze @workspace and check if there are obvious security vulnerabilities`
    3. You should see issues like:
        - Cross-site Scripting (XSS) vulnerability
        - Command Injection Vulnerability
        - Insecure CORS Configuration
        - Missing Security Headers
        - Insecure Authentication Implementation
    4. Chat with Copilot to address one of these issues: `generate a fix for ...`

## Copilot Coding Agent

### Demo: Using `/handoff` Custom Prompt for Session Management

- **What to show:** Using the custom `/handoff` prompt to hand off Ask/Agent work to another session with proper context
  preservation.
- **Why:** Demonstrate how custom prompts can control context, drop unnecessary information, and efficiently hand off
  work between Chat/Agent sessions or team members.
- **How:**
    1. Open Copilot Chat and switch to `Plan` mode.
    2. Enter `I want to add Personal Profile page to the app that shows the user profile and their purchases.`
    3. Show the output and ask Copilot to change something in the plan: for example, remove the `purchases` part
    4. **Explain the Context Problem**: Currently the entire conversation is in the context, which over time grows long
       and can consume too much of the context window. Custom prompts can solve this by creating clean handoffs.
    5. **Show the Custom Prompt**: Open the [handoff.prompt.md](../.github/prompts/handoff.prompt.md) file in the
       prompts directory. Point out:
        - The YAML frontmatter configuring it as an Agent mode prompt
        - The internal thinking process in HTML comments (not shown to user)
        - The structured template for consistent handoffs
    6. **Run the Prompt**: Click the "Run" button, use Command Palette → "Prompts: Run Prompt" or type `/handoff` in the
       chat to execute the handoff prompt
    7. **Show Results**: Display the generated `handoff.md` document. It should contain:
        - Clean summary without noise from the conversation
        - Gathered information and requirements
        - The refined plan (without the removed `purchases` part)
        - Next actions for the receiving developer
    8. **Complete the Handoff**: Switch to `Agent` mode, include the handoff document as context, and ask Copilot to
       `implement the changes according to the handoff document`. You can cancel after a few seconds since you don't
       need to show the entire implementation.
    9. **Best Practices**: Explain that custom handoff prompts are valuable for:
        - Context size management
        - Clean knowledge transfer between sessions
        - Team collaboration and handoffs
        - Preserving important decisions while removing noise
    10. **Cleanup**: You can revert the changes to the `handoff.md` file after the demo.

### Demo: Using Copilot to help you help Copilot (inception)

- **What to show:** Using a Chat Mode to help you refine your prompt, including a clarity score
- **Why**: Helping users clarify their prompts is key to getting good results: but most developers don't know how to
  improve their prompts. This custom Chat Mode helps to improve prompts.
- **How:**
    1. Select "RefinePrompt" in the Chat mode
    2. Enter a vague prompt: `I want a Cart page`. The output should ask some clarifying questions and have a low
       clarity score.
    3. Attach the [cart image](docs/design/cart.png) to the Chat.
    4. Enter a more detailed prompt:
       `I want a cart Page that shows the items in the cart currently using the attached image for design elements. Match dark/light modes. Show a shipping fee of $25 but free for orders over $150. Add a cart icon to the NavBar that shows the number of items in the cart and updates when items are added/removed. When the icon is clicked, navigate to the Cart page.`
    5. You should get an even better prompt back with a high clarity score.

### Demo: Using GitHub Spark to generate mockup and click dummies

- **What to show:** Using GitHub Spark to generate design mockups and interactive click dummies from text prompts
- **Why:** Demonstrate how GitHub Spark can assist in the design phase by quickly generating visual assets and
  interactive prototypes.
- **How:**
    1. Open GitHub Spark in your browser.
    2. Enter a prompt to generate a design mockup for a new feature, e.g.,
       ```
       Create an app for our GitHub Hackathon. A Participant should be able to tell us how enthusiastic they are about this event. To do so, they can enter their name, answer three questions with 1-5 stars and enter a overall comment.
       The questions are:
       - How satisfied are you with the event?
       - Were you able to take away any new insights or impressions?
       - Would you like to see us again and discuss more opportunities?
       
       If a participant selects less than 4 stars, a comment field appears below the question. The hint there is ‘It's not you,
       it's me’, except for the last question, where it says ‘Let's stay friends’.
       
       The design should be inspired by Viennese Christmas traditions.
       ```
    3. Show the generated mockup and discuss how it can be used as a reference for development.
