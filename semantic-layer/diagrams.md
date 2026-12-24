# Diagrams

**15 diagrams, in order** · [Contents](README.md) · [Next: the prompt for your AI agent](ai-agent-prompt.md)

Each picture fits one screen. Where a picture says “page 7”, it means diagram 7 on this page. All sample data is invented.

### Diagram 1 of 15: How the whole thing fits together

<img src="pictures/diagram-01-whole-picture.png" width="860" alt="One layer tells the AI what the data means. The other gives it the number. Together they remove most guessing. Remember: Explaining is the context layer’s job. Calculating is the semantic layer’s job.">

### Diagram 2 of 15: Where an IDE, Claude Code and MCP fit

<img src="pictures/diagram-02-ide-claude-code-mcp.png" width="860" alt="The IDE is the workshop, Claude Code is the skilled worker, and MCP is the plug to everything outside. Remember: An IDE is a place, Claude Code is a worker, and MCP is a way to connect.">

### Diagram 3 of 15: API or MCP: a hundred links, or twenty

<img src="pictures/diagram-03-api-or-mcp.png" width="860" alt="Ten AI apps and ten tools, drawn both ways. Every line is a piece of connection work someone has to build. Remember: MCP usually sits on top of a tool’s API. It is a universal adapter, not a replacement.">

### Diagram 4 of 15: What an MCP server does

<img src="pictures/diagram-04-mcp-server.png" width="860" alt="Think of a shop built to a shared building code. An AI that knows the code can read any shop’s menu once let in. Remember: MCP gives the AI access. It does not make the answer correct.">

### Diagram 5 of 15: One server or five?

<img src="pictures/diagram-05-one-server-or-five.png" width="860" alt="Five businesses can each have a server, or share one where “which business” is part of every request. Remember: In both designs, the person’s sign-in should decide which business they can see.">

### Diagram 6 of 15: Why an AI guesses when it only sees raw tables

<img src="pictures/diagram-06-why-ai-guesses.png" width="860" alt="One question, one table, three believable answers. Nothing in the table says which one is right. Remember: All three queries run without an error, so a wrong answer looks just as finished as the right one.">

### Diagram 7 of 15: Same word, two meanings: what a data dictionary fixes

<img src="pictures/diagram-07-data-dictionary.png" width="860" alt="Both businesses use the code P, but it means different things. The dictionary writes that down for the AI. Remember: Two businesses can ask the same question, get different numbers, and both be right.">

### Diagram 8 of 15: Lineage: following the data like a map

<img src="pictures/diagram-08-lineage.png" width="860" alt="A graph stores things and the links between them. That lets the AI walk backward to a source or forward to a report. Remember: The graph points to the metric’s official definition. It does not keep a second copy of the formula.">

### Diagram 9 of 15: Inside the semantic layer: a recipe, a cook and a pantry

<img src="pictures/diagram-09-inside-semantic-layer.png" width="860" alt="The file holds the rule. The engine does the work. The database holds the figures. Remember: The YAML file does not calculate anything. The engine reads it, and the numbers stay in the database.">

### Diagram 10 of 15: Two doors, one AI

<img src="pictures/diagram-10-two-doors.png" width="860" alt="The AI reads the sign on each door and picks the one that fits the question. Clear signs matter. Remember: Keep the two jobs separate: one door explains, the other gives official numbers.">

### Diagram 11 of 15: One question, start to finish

<img src="pictures/diagram-11-one-question.png" width="860" alt="“How did business A’s revenue do in Q3, and where does that number come from?” Read from top to bottom. Remember: The answer names the metric, business, period, rule and source, so a mix-up is easy to spot.">

### Diagram 12 of 15: What has to stay the same for the number to repeat

<img src="pictures/diagram-12-same-number.png" width="860" alt="Ask a million times and the number holds, as long as all three of these are unchanged. Remember: The engine is exact. The AI in front of it can still ask for the wrong thing.">

### Diagram 13 of 15: Truthful, faithful, deterministic: three different checks

<img src="pictures/diagram-13-three-checks.png" width="860" alt="A setup can pass one check and fail another. Each check compares two different things. Remember: Repeating the same wrong number 20 times is deterministic. It is not truthful.">

### Diagram 14 of 15: Moving a calculation out of a spreadsheet

<img src="pictures/diagram-14-out-of-a-spreadsheet.png" width="860" alt="Logic hidden in a spreadsheet is hard for an AI, or a new colleague, to find and trust. Six steps move it safely. Remember: When the two versions disagree, the spreadsheet often holds an exception nobody wrote down.">

### Diagram 15 of 15: What a proper setup looks like

<img src="pictures/diagram-15-proper-setup.png" width="860" alt="The picture from page 1, simplified, with guardrails where an answer could go wrong. Remember: Start small: one business, one metric and about ten real questions with approved answers.">
