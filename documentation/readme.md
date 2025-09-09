# Spec-Driven WordPress Plugin Development Guide

## Phase 1: Preparation and Environment Setup
Before you start, ensure your development environment is properly configured. This includes a local WordPress installation and the necessary tools.

- **Set up your local WordPress environment:** Use a tool like WordPress Studio to set up a local, isolated instance of WordPress. This provides a safe place to build and test your plugin without affecting a live site.
- **Install Visual Studio Code extensions:** To work efficiently, install the relevant extensions for WordPress and PHP development, such as "WordPress Snippets" and "PHP Intelephense".
- **Install GitHub Copilot:** Ensure GitHub Copilot is installed and configured in Visual Studio Code.
- **Install Spec Kit:** The first step in the Spec Kit workflow is to install the specify command-line tool. You can find the installation instructions in the official Spec Kit repository on GitHub.

## Phase 2: The Spec-Driven Development Workflow
The core of this process is the four-phase workflow: Specify, Plan, Tasks, and Implement. You will use GitHub Copilot as your AI agent and guide it with the Spec Kit steering commands.

### Specify Phase: Define the plugin's purpose and features
- In your VS Code terminal, use the Spec Kit command to initiate the specification.
- **Prompt:** Use the `/specify` command followed by a high-level description of what you want to build. Focus on the "what" and "why," not the technical "how". For example:
  ```
  /specify Build a simple WordPress plugin that provides a shortcode, [my_city], to display the user's city and country.
  ```
- **Output:** Copilot will generate a detailed specification outlining the user story, behavior, and data flow of the plugin.

### Plan Phase: Create a technical blueprint
- After validating the specification, use the `/plan` command. This is a critical step for WordPress development, as you need to provide domain-specific context.
- **Prompt:** Guide Copilot to create a technical plan that adheres to WordPress best practices. Explicitly mention the use of a boilerplate and WordPress functions. For example:
  ```
  /plan Based on the spec, create a technical plan for a WordPress plugin. The plan must use WordPress best practices, including a boilerplate structure with /admin and /public directories, and it must use the add_shortcode() and wp_enqueue_style() functions.
  ```
- **Output:** Copilot will produce a technical plan detailing the required file structure and the specific WordPress functions needed for the implementation.

### Tasks Phase: Break down the plan into actionable steps
- Use the `/tasks` command to generate a granular task list from the technical plan.
- **Prompt:**
  ```
  /tasks
  ```
- **Output:** Copilot will provide a list of concrete, actionable steps, such as "Create the main plugin file with the correct header," "Register the shortcode with add_shortcode," and "Enqueue the CSS file with wp_enqueue_style".

### Implement Phase: Generate and deploy the code
- This is a hybrid phase where the AI generates the code, but you, as the developer, are responsible for executing the manual steps.
- **Prompt:** Begin with the first task from the list, e.g.,
  ```
  /implement "Create the main plugin file with the correct header."
  ```
- **Action:** Based on the generated code, manually create the main plugin folder and PHP file in your local WordPress installation's wp-content/plugins/ directory.
- **Repeat:** Continue prompting Copilot to generate the code for each task, such as creating the shortcode function, the CSS file, and the enqueue hook. As Copilot generates each code block, manually add it to the correct file within your plugin's directory structure.

## Phase 3: Activation and Testing
Once all the code has been generated and placed in the correct files, it's time to test the plugin.

- **Activate the plugin:** Navigate to the WordPress Dashboard, go to the "Plugins" view, find your newly created plugin, and click "Activate".
- **Test the functionality:** Add the shortcode to a post or page on your local site to ensure it works as expected.
- **Debug if needed:** Use a debugging tool like Query Monitor to check for any PHP errors, slow queries, or other issues.

---

For more details and related content, see: [Gemini SDD Guide](https://g.co/gemini/share/ac4bc679ff6b)
