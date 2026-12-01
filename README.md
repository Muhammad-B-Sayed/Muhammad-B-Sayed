# Muhammad Sayed

Software engineer at [Adrima](https://adrima.ai) and third-year computer science student at the University of Toronto, graduating in 2028.

At Adrima, I work on an assistant that answers an advisory firm's clients from the documents the firm approved for them. It cites the source for every answer and hands questions that need judgment to the advisor.

## Projects

### Termbook

[Live demo](https://termbook-demo.onrender.com) | [Code](https://github.com/Muhammad-B-Sayed/termbook)

A web portal that puts device plans, software licences and IT services in one place for a device maker, its dealers and their customers. I designed it around a global imaging company's real problem of staff piecing records together from separate legacy systems.

- AI-assisted import reads a file a dealer exported from another system and suggests which column fills which field. The dealer confirms every column before anything is saved.
- Agentic reporting turns a plain question, such as how many licences expire in October, into a report across every dealer. The model picks the report and its filters, and the database does the counting.
- The device maker sees totals for every dealer but never a customer's name or contact details.

The demo is on free hosting, so the first load can take up to a minute. Pick any sample account on the sign-in page.

![A dealer's view of one customer in Termbook, with three subscription cards and their renewal dates](https://raw.githubusercontent.com/Muhammad-B-Sayed/termbook/main/docs/screenshots/dealer-workspace.png)

### AMLOS Blueprint

I built AMLOS Blueprint for Canon's challenge at the AI Innovator Hackathon. It is an AI agent that designs camera setups for AMLOS, the camera and video platform Canon is bringing from research to market, where every customer needs a custom app that takes specialists about three months to build.

- A customer describes their room in plain language and the agent drafts a camera design for it.
- Deterministic code checks validate the design before any app is generated.
- A 3D simulation shows what each camera would see before anything is installed, in a 3D model and in real 360° views. Previewing a room this way was Canon's stretch goal.

The repo is private because it holds Canon's challenge materials.

### LockIn

[Live demo](https://lock-in-study-tool.vercel.app) | [Code](https://github.com/Muhammad-B-Sayed/lockIn-study-tool)

A study planner that turns a pasted course syllabus into a plan of topics and deadlines, so a student sees each day what to study and what is due. The demo runs in the browser with no account.

- A review queue brings a topic back after 1 day when it feels shaky and after 7 when it feels solid, and moves topics up as the next exam gets closer.
- A focus timer logs study time against a daily goal, and a grade calculator shows the score needed to reach a target.

## Skills

**Languages:** Python, TypeScript, JavaScript, Java, Go, SQL, C, C++

**Frameworks:** React, Next.js, FastAPI, Spring Boot

**Cloud and tools:** AWS (Lambda, Bedrock, DynamoDB, SQS, CloudWatch), PostgreSQL, Docker, Terraform, Supabase

## Contact

[LinkedIn](https://linkedin.com/in/Muhammad-Sayed)
