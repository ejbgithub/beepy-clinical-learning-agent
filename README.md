# Beepy's Clinical Cards — AI Learning Agent

### Physician-developed medical education meets the Open Agentic Web

**Beepy's Clinical Cards** is an interactive medical education website that allows students to use their own AI assistants to analyze actual learning performance, identify missed clinical facts, launch targeted reviews, and verify the results.

Developed for the **Cognizant Open Agentic Web Challenge 2026**.

## Live Demonstration

**[Launch Beepy's Clinical Cards](https://beepy-clinical-cards.pages.dev/)**

**[Watch the 1-minute-54-second YouTube demonstration](https://youtu.be/m8thX-if8L4)**

The demonstration shows ChatGPT interacting directly with the public Beepy website through the Model Context Protocol (MCP), with explicit student authorization.

## The Educational Application

Beepy's Clinical Cards currently includes:

- 24 hematologic diseases
- 392 physician-approved correct clinical facts
- Interactive clinical card classification
- Four clinical categories: Signs & Symptoms, Work-up, Pathology, and Management/Treatment
- Curated Compare & Contrast activities
- Targeted missed-card review
- Individual student profiles and first-attempt performance tracking
- Clinical collections, explanations, and PDF export

The original clinical learning application was extended during the hackathon with an open agentic architecture.

## The Agentic Learning Workflow

Beepy enables a complete personalized learning cycle:

1. **Analyze:** An AI assistant retrieves actual first-attempt student performance with permission.
2. **Identify:** The AI determines which recorded mistakes still require review.
3. **Act:** The AI requests an appropriate targeted learning activity directly inside Beepy.
4. **Verify:** After the student completes the activity, the AI checks the recorded review results.

The agent works with Beepy's existing clinical facts and learning records rather than inventing performance information.

### Verified Demonstration

In the recorded G6PD Deficiency demonstration:

| Measurement | Result |
|---|---|
| Original first-attempt accuracy | 24/27 (88.9%) |
| Historical missed cards | 3 |
| Cards initially pending Method 1 review | 3 |
| Review requirements mastered afterward | 3 |
| Remaining pending cards | 0 |
| Historical misses preserved | 3 |

These results demonstrate successful immediate review mastery. They do not, by themselves, establish long-term knowledge retention.

## Technical Architecture

The application uses:

- HTML, CSS, and JavaScript
- Cloudflare Pages for website hosting
- Cloudflare Workers for the MCP service
- Cloudflare Durable Objects for temporary pairing sessions
- Browser-local IndexedDB for student records
- Model Context Protocol (MCP) for direct external AI integration
- Cognizant Open Agentic Web browser runtime and public discovery metadata

The website exposes agent-network discovery information and a browser action bridge to support interoperability with external agentic websites.

The Open Agentic Web integration complements the direct MCP interface.

## MCP Integration

The Production MCP endpoint is:

`https://beepy-clinical-mcp.beepysbots.workers.dev/mcp`

It exposes 12 tools:

| MCP tool | Purpose |
|---|---|
| `list_diseases` | List approved diseases |
| `list_topics` | List clinical topics |
| `list_comparisons` | List approved disease comparisons |
| `get_cards` | Retrieve approved clinical facts |
| `request_quiz` | Launch a quiz in Beepy |
| `request_comparison` | Launch a disease comparison |
| `request_display_collection` | Display filtered clinical collections |
| `request_export_collection_pdf` | Request PDF export |
| `request_student_performance` | Retrieve approved performance summaries |
| `request_student_missed_cards` | Retrieve recorded missed-card information |
| `request_targeted_review` | Launch targeted Method 1 review |
| `check_browser_request` | Check approval status and retrieve completed results |

The MCP endpoint is intended for compatible AI clients, not ordinary browser navigation.

## How Students Use It

Students can use Beepy's normal clinical learning activities without connecting an AI assistant.

For direct AI interaction:

1. Open the public Beepy website.
2. Open **Ask Beepy → Direct ChatGPT Control**.
3. Enable a temporary pairing session.
4. Copy the generated pairing token into a compatible ChatGPT conversation connected to Beepy's MCP service.
5. Ask ChatGPT to perform a supported activity.
6. Approve the requested action inside Beepy.

The student does not need to obtain a token from the developer.

## Privacy and Student Authorization

The integration includes:

- Temporary pairing tokens valid for approximately 15 minutes
- Revocable pairing sessions
- Explicit browser approval for paired actions
- Separate study-history sharing permission
- Bounded performance summaries without student names or raw game histories
- Browser-local student data storage

Private performance information is shared with an external AI assistant only following the required student permissions and approval.

## Hackathon Development

The Open Agentic Web Challenge work focused on extending an existing physician-developed teaching application with:

- Public agent discovery and browser interoperability
- Direct MCP integration with real website actions
- Secure pairing and approval workflows
- Performance analysis grounded in actual student records
- AI-requested personalized review
- Post-review verification of recorded outcomes

The live demonstration shows this functionality operating on the public Production website.

## Project Status

**Hackathon submission completed — December 2026.**

The submitted Production website is maintained as the hackathon demonstration. The educational application may continue to evolve separately.

## Repository Scope

This is a **public documentation repository** for the Beepy's Clinical Cards AI Learning Agent hackathon project.

It does not contain the complete application source code, proprietary physician-authored clinical database, distractor content, student records, private credentials, or deployment secrets.

The working application and its agentic capabilities are accessible through the public website and documented interfaces.

No open-source license is granted for the underlying application or clinical content through this repository.
