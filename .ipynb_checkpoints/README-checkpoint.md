**Build AI Apps with MCP servers: Working with Box files**

You’ll begin with an AI application that processes files manually downloaded from a Box folder and locally stored. You’ll then refactor the application to make it MCP-compliant and connect it to the Box MCP server. The server will provide the application with the required tools to process the files directly in Box. You’ll finally evolve your solution into a multi-agent system that coordinates via the A2A protocol. 

MCP or Model Context Protocol standardizes how context, in terms of tools and resources, is provided to LLMs. Instead of writing custom code inside your application for file search, file downloads, and text extraction, you can offload these tasks to an MCP server. An MCP client within your application can communicate with the MCP server to discover the tools and send requests to execute a certain tool. In this, you’ll use the Box MCP server and learn how to connect it to your application to process files from a Box folder. You’ll also build a multi-agent system using Google’s Agent Development Kit. The agents will use A2A to communicate with each other, and the Box MCP server to access file and text extraction tools.

In detail, you’ll:

-   Build an LLM-powered invoice app that processes local PDF invoices to extract fields such as client name, total amount, and purchased product, and generates per-client reports.
-   Transform your application into an MCP-compliant app and use the tools of the Box MCP server to list the invoices within a Box folder and extract texts from each invoice, without manually downloading the files.
-   Move from a single agent to a multi-agent design: use an orchestrator to coordinate the tasks among sub-agents that use the Box MCP server and are specialized in files listing, text extraction, and reporting.
-   Design the orchestrator and subagents as A2A servers, and use an A2A client to send the user’s request to the orchestrator.

By the end, you’ll know how to build an AI application and AI agents that use the MCP server to process Box content securely, without manual downloads, and that support several file types and scale better with the number of files.

