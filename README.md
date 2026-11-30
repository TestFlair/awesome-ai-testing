# Awesome AI Testing

> A curated list of tools, MCP servers, research and communities for testing software with AI.

Testing is changing fast: agents that drive browsers, models that write test cases from requirements, MCP servers that let your editor run a test suite. This list collects the useful parts in one place, for QA engineers, SDETs and developers who want to know what exists and what it is good for.

**Disclosure:** this list is maintained by the [TestFlair](https://testflair.ai) team. TestFlair is listed in its category alongside its competitors, in alphabetical order, with the same treatment as everyone else. Corrections and additions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [AI test automation platforms](#ai-test-automation-platforms)
- [Browser agents and AI testing frameworks](#browser-agents-and-ai-testing-frameworks)
- [MCP servers for testing](#mcp-servers-for-testing)
- [Test generation](#test-generation)
- [Self-healing and maintenance](#self-healing-and-maintenance)
- [Research](#research)
- [Learning and communities](#learning-and-communities)
- [Related lists](#related-lists)

## AI test automation platforms

Commercial platforms that use AI to create, run or maintain tests.

- [ACCELQ](https://www.accelq.com) - Codeless test automation run by AI agents, covering web, API, mobile and packaged apps such as Salesforce and Oracle.
- [Applitools](https://applitools.com) - AI testing platform built around Visual AI, combined with generative AI and no-code test authoring.
- [Autify](https://autify.com) - AI platform for creating, running and managing software tests.
- [Checksum](https://checksum.ai) - Generates, runs and maintains end-to-end tests automatically, with Playwright and API tests.
- [Functionize](https://www.functionize.com) - Reviews code changes, explores the live app and builds regression tests for each release.
- [KaneAI](https://www.testmuai.com/kane-ai/) - End-to-end testing agent from TestMu AI (formerly LambdaTest) for web and mobile, where tests are written in natural language.
- [Katalon](https://katalon.com) - AI testing platform where QA teams manage and run manual, automated and AI-generated tests across web, mobile, API and desktop.
- [mabl](https://www.mabl.com) - Agentic testing platform.
- [Meticulous](https://www.meticulous.ai) - Generates and maintains visual frontend browser tests automatically.
- [Momentic](https://momentic.ai) - AI QA platform that explores web, iOS and Android apps for bugs, then writes, runs and repairs the tests.
- [QA Wolf](https://www.qawolf.com) - Maps, writes and runs end-to-end tests for web and mobile apps on its own, with tests run in parallel.
- [Rainforest QA](https://www.rainforestqa.com) - AI test automation for growing SaaS companies, with self-healing tests.
- [TestFlair](https://testflair.ai) - Turns requirements documents and Jira issues into user stories, test cases and Selenium or Playwright scripts, runs them in the cloud and drafts bug reports.
- [Testim](https://www.testim.io) - AI-assisted automated UI and functional testing, focused on stable tests.
- [testRigor](https://testrigor.com) - End-to-end test automation where test cases are written in plain English.
- [Testsigma](https://testsigma.com) - Agentic test automation that generates, runs, heals and diagnoses tests, and scores how ready a release is.
- [TestSprite](https://www.testsprite.com) - Agentic testing tool that writes end-to-end tests and reruns them after each change, from a CLI, an IDE over MCP, CI or the browser.
- [Virtuoso QA](https://www.virtuosoqa.com) - Test automation for web apps and APIs, where AI agents draft tests and the team approves them.

## Browser agents and AI testing frameworks

Projects published on GitHub for driving a browser with AI or writing tests in natural language.

- [auto-playwright](https://github.com/lucgagan/auto-playwright) - Drives Playwright steps with ChatGPT.
- [Browser Use](https://github.com/browser-use/browser-use) - Open-source infrastructure for AI agents that work in a browser.
- [Midscene.js](https://github.com/web-infra-dev/midscene) - End-to-end testing written in natural language, with an AI that reads the interface the way a person sees it.
- [Shortest](https://github.com/antiwork/shortest) - QA tests written in natural language and run by AI.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - Uses AI to automate workflows that happen in a browser.
- [Stagehand](https://github.com/browserbase/stagehand) - SDK for reading data from websites and interacting with them.

## MCP servers for testing

[Model Context Protocol](https://modelcontextprotocol.io) servers that let AI assistants in Claude Code, Cursor, VS Code and other clients run tests or control browsers and devices.

- [Appium MCP](https://github.com/appium/appium-mcp) - MCP server for Appium mobile automation.
- [BrowserStack MCP](https://github.com/browserstack/mcp-server) - BrowserStack's official MCP server.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Lets coding agents use Chrome DevTools.
- [mabl MCP](https://github.com/mablhq/mabl-mcp-server) - Listing and documentation for mabl's MCP server.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) - Microsoft's MCP server for Playwright.
- [Playwright MCP (ExecuteAutomation)](https://github.com/executeautomation/mcp-playwright) - Community MCP server that automates browsers and APIs with Playwright from Claude Desktop, Cline, Cursor and other clients.
- [TestFlair MCP](https://github.com/TestFlair/testflair-mcp) - Hosted server for generating user stories, test cases and scripts from requirements, running them and filing bugs.

## Test generation

Tools that generate unit, integration or API tests.

- [Keploy](https://github.com/keploy/keploy) - Open-source platform that sets up isolated sandboxes for API, integration and end-to-end testing.
- [Pynguin](https://github.com/se2p/pynguin) - Generates unit tests for Python code.
- [Qodo Cover](https://github.com/qodo-ai/qodo-cover) - Uses AI to generate tests that raise code coverage.
- [TestPilot](https://github.com/githubnext/testpilot) - GitHub Next's experiment in generating tests with large language models. Archived.

## Self-healing and maintenance

- [Healenium](https://github.com/healenium/healenium) - Library that self-heals Selenium web tests.

## Research

Papers on arXiv, oldest first.

- [An Empirical Evaluation of Using Large Language Models for Automated Unit Test Generation](https://arxiv.org/abs/2302.06527) (2023) - Measures how well LLMs generate unit tests automatically.
- [Software Testing with Large Language Models: Survey, Landscape, and Vision](https://arxiv.org/abs/2307.07221) (2023) - A survey of how LLMs are used across software testing.
- [Make LLM a Testing Expert: Bringing Human-like Interaction to Mobile GUI Testing via Functionality-aware Decisions](https://arxiv.org/abs/2310.15780) (2023) - LLM-driven testing of mobile app interfaces.
- [Automated Unit Test Improvement using Large Language Models at Meta](https://arxiv.org/abs/2402.09171) (2024) - How Meta used LLMs to improve existing unit tests.
- [CoverUp: Effective High Coverage Test Generation for Python](https://arxiv.org/abs/2403.16218) (2024) - Test generation for Python aimed at high coverage.
- [SWT-Bench: Testing and Validating Real-World Bug-Fixes with Code Agents](https://arxiv.org/abs/2406.12952) (2024) - A benchmark for code agents that test and validate real bug fixes.

## Learning and communities

- [Ministry of Testing](https://www.ministryoftesting.com) - Community, courses, certifications and events for quality engineers.
- [Test Automation University](https://testautomationu.applitools.com) - Test automation courses from Applitools.
- [r/QualityAssurance](https://www.reddit.com/r/QualityAssurance/) - Reddit community for QA professionals.
- [r/softwaretesting](https://www.reddit.com/r/softwaretesting/) - Reddit community about software testing.
- [Model Context Protocol docs](https://modelcontextprotocol.io) - Official introduction to MCP, useful for building or evaluating testing servers.

## Related lists

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - A large collection of MCP servers.
- [awesome-test-automation](https://github.com/atinfo/awesome-test-automation) - Curated test automation frameworks, tools, libraries and software.
- [awesome-testing](https://github.com/TheJambo/awesome-testing) - Curated testing resources.
