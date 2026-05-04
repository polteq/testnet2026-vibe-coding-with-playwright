## End‑to‑End Testing
 
All E2E tests in this project must be created and maintained using the Playwright MCP server.  
When generating tests, debugging flows, or interacting with the UI, always use the Playwright MCP tools instead of writing standalone Playwright code.
Indicate what Playwright MCP commands you are using.
 
The expected workflow is:
1. Use the Playwright MCP browser to navigate through the application.
2. Inspect elements via the accessibility tree.
3. Generate or update Playwright tests based on real interactions.
4. Validate selectors and flows using the MCP tools.
 
Any automated test generation should rely on Playwright MCP by default.
 
The base url for a test is: https://testshop.polteq-testing.com
Place test files in the tests folder
 
Remember playwright uses the strict mode, so you have to be specific about the locator.
