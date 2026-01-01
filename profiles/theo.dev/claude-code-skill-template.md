---
name: {{standard_name_humanized_capitalized}}
# DESCRIPTION WRITING TIPS:
# - First sentence: Clearly describe WHAT this skill is (e.g., "Design and implement RESTful API endpoints...")
# - Following sentences: Provide MULTIPLE specific examples of WHEN to use this skill
# - Include file types, scenarios, tools, or situations where this skill applies
# - Use concrete examples: "when creating API controllers", "when implementing pagination", etc.
# - NO maximum length - be as descriptive as needed for discoverability
# - Focus on WHEN TO USE (not when NOT to use)
description: Your approach to handling {{standard_name_humanized}}. Use this skill when working on files where {{standard_name_humanized}} comes into play. [EXPAND THIS: Add 5-10 specific examples of when to use this skill, such as "when creating X files", "when implementing Y feature", "when working with Z tools", etc.]
---

# {{standard_name_humanized_capitalized}}

This Skill provides Claude Code with specific guidance on how to adhere to coding standards as they relate to how it should handle {{standard_name_humanized}}.

## When to use this skill

<!--
INSTRUCTIONS FOR THIS SECTION:
List 10-15 concrete, specific examples of when Claude Code should use this skill.
Each bullet should be actionable and describe a real scenario.

Good examples:
- When creating new API controllers or endpoints
- When implementing pagination with skip/take parameters
- When adding query parameters for filtering or sorting
- When documenting APIs with Swagger/OpenAPI

Bad examples:
- When working with APIs (too vague)
- When needed (not specific)
- Various API scenarios (not concrete)

Use file types, component types, feature names, tool names, library names, etc.
-->

- When [specific scenario 1 - be concrete]
- When [specific scenario 2 - include file types or component names]
- When [specific scenario 3 - mention tools or libraries]
- When [specific scenario 4 - describe a feature or pattern]
- When [specific scenario 5 - reference a use case]
- When [specific scenario 6]
- When [specific scenario 7]
- When [specific scenario 8]
- When [specific scenario 9]
- When [specific scenario 10]
- [Add more as needed - aim for 10-15 examples]

## Instructions

For details, refer to the information provided in this file:
[{{standard_name_humanized}}](../../../{{standard_file_path}})

<!--
ADDITIONAL TIPS FOR IMPROVING THIS SKILL:

1. DESCRIPTION FRONTMATTER:
   - This is the MOST IMPORTANT part for skill discoverability
   - Claude Code uses this to decide when to trigger the skill
   - Include as many relevant "when" scenarios as possible
   - Use specific terminology from your codebase

2. "WHEN TO USE THIS SKILL" SECTION:
   - Expand on the description with even more examples
   - Can repeat examples from description and add more detail
   - Help Claude Code understand the full scope of when to use this

3. LINK TO STANDARDS:
   - Always link to your detailed standards file
   - Keep the heavy documentation in the standards file
   - The skill file is for discoverability, not full documentation

4. CONSOLIDATION:
   - Consider combining related skills if they're often used together
   - Example: Combine "API Authentication" and "API Authorization" into one skill
   - Makes it easier for Claude Code to find and apply all related guidance

5. TESTING YOUR SKILL:
   - After creating, test by working on code that should trigger it
   - If Claude Code doesn't use it, add more "when" scenarios to the description
   - Ask yourself: "What files, features, or tools would need this skill?"

For more guidance, see: https://docs.claude.com/en/docs/claude-code/skills
-->
