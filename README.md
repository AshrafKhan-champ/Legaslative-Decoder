🏛️ The Legislative Decoder

A local-first, AI-powered civic tech workspace designed to help journalists, local activists, and citizens decode dense municipal bills, state laws, and policy documents.

By combining local browser-based document parsing with advanced Agentic LLM workflows, The Legislative Decoder transforms static, confusing PDFs into interactive timelines, stakeholder maps, and plain-English summaries.

✨ Core Features

100% Local Document Parsing: Upload up to 5 PDFs at once. Documents are parsed directly in your browser using pdf.js. No files are ever saved to a backend server, ensuring your data remains private.

ELI5 (Explain Like I'm 5) Mode: A prominent toggle that alters the AI's system prompt, forcing it to drop all legal jargon and explain complex legislation using 8th-grade vocabulary and analogies.

Agentic Actions (UI-Driven AI Workflows):

🔍 Find Loopholes: Scans the active bill for intentionally vague legal phrasing and ambiguities.

🗺️ Stakeholder Map: The AI identifies "winners," "losers," and "neutral" parties, returning structured JSON that automatically renders into an interactive network map.

📅 Implementation Timeline: Automatically extracts enactment dates and deadlines, building a chronological visual timeline UI.

📝 Amendment Redlining: Compares an "Old Law" with a "New Amendment" and summarizes exactly what was added, removed, or altered.

Multi-Provider Support: Built to utilize Google's Gemini API for its massive context window, but includes built-in routing for OpenAI and Anthropic to bypass free-tier rate limits.

🧠 How We Use Gemini (Under the Hood)

This application uses Gemini not just as a chatbot, but as an Agentic Logic Engine.

Massive Context Injection: When PDFs are uploaded, pdf.js extracts the raw text. Because Gemini 2.5 Flash boasts a massive context window, we dynamically inject the full text of up to 5 legislative documents directly into the prompt payload invisibly.

Strict JSON Generation: When users click tools like "Stakeholder Map" or "Timeline", the app doesn't ask Gemini for an essay. It passes a strict responseSchema (JSON Schema) to the Gemini API, commanding it to return structural data.

UI Data Binding: The JavaScript frontend catches Gemini's JSON response, parses it, and uses it to actively draw the vis-network canvas and populate the DOM.

🚀 Getting Started

Because this application relies on a modern Single-File Architecture, installation is instantaneous. No npm install, no backend servers, no complex environments.

Clone or Download this repository.

Open index.html directly in any modern web browser (Chrome, Edge, Firefox, Safari).

(Optional but Recommended) Host it for free instantly using GitHub Pages.

How to Use

Get an API Key from Google AI Studio (or OpenAI/Anthropic).

Paste the key into the top right input box (it will glow green when active).

Upload a PDF (e.g., a city council zoning bill or privacy act).

Start chatting, or click the Agentic Actions on the left sidebar to generate visual insights!

🛠️ Tech Stack

Architecture: Single-File HTML5 (No Backend)

Styling: Tailwind CSS (via CDN)

Document Processing: PDF.js (Mozilla)

Graph Rendering: Vis-Network

Icons: Lucide Icons

AI Providers: Google Gemini (Primary), OpenAI, Anthropic Claude
