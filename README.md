# Maaz Bin Mustaqeem

**Software engineer building AI products, backend systems, and the architecture that makes them reliable.**

I take on engineering problems from the first design decision through implementation and deployment. My work spans Python/FastAPI, agent infrastructure, RAG, evaluation, AWS, and multi-tenant SaaS, often with international teams.

**[Portfolio](https://maazbin.github.io/portfolio/)** · **[Work with me](mailto:maaz.mstqm@gmail.com?subject=Engineering%20project)** · [Upwork](https://www.upwork.com/freelancers/~01d356fcc8c8e07e51) · [LinkedIn](https://www.linkedin.com/in/maaz-bin-mustaqeem-34990b194/) · [Video introduction](https://youtu.be/WBjUWPSJlfQ)

## Production work

These products are a stronger representation of my engineering experience than public repositories alone. They were developed with teams; the source code for commercial systems is not public.

<table>
<tr>
<td width="43%" valign="top"><a href="https://xyova.com/"><img src="https://raw.githubusercontent.com/maazbin/portfolio/main/images/xyova-preview.png" alt="Actual screenshot of the Xyova website" width="520"></a></td>
<td valign="top"><h3><a href="https://xyova.com/">Xyova</a> | AI lesson evaluation</h3>
<strong>The challenge:</strong> A lesson score means little if its reasoning cannot be checked.<br><br>
<strong>My work:</strong> AI evaluation and backend architecture, recorded-lesson processing, multilingual workflows, and findings tied to quoted, timestamped evidence with statistical review.<br><br>
<a href="https://xyova.com/">Live product</a> · <a href="https://maazbin.github.io/portfolio/#work">Engineering case study</a>
</td>
</tr>
<tr>
<td width="43%" valign="top"><a href="https://mishkatvle.com/"><img src="https://raw.githubusercontent.com/maazbin/portfolio/main/images/mishkat-vle-preview.png" alt="Actual screenshot of the Mishkat VLE website" width="520"></a></td>
<td valign="top"><h3><a href="https://mishkatvle.com/">Mishkat VLE</a> | Multi-tenant education platform</h3>
<strong>The challenge:</strong> Students, teachers, parents, and administrators need distinct workflows on a shared system.<br><br>
<strong>My work:</strong> FastAPI/PostgreSQL architecture, AWS services, role-aware backend design, asynchronous workflows, and infrastructure supporting live classes and AI-powered learning.<br><br>
<a href="https://mishkatvle.com/">Live product</a> · <a href="https://maazbin.github.io/portfolio/#work">Engineering case study</a>
</td>
</tr>
</table>

**Also delivered**

- **Cerebra:** Multimodal document intelligence across PDFs, images, handwritten notes, audio, and video, with checkpointed LangGraph workflows and human review. [Product](https://jambits.io/cerebra/)
- **Legal AI Agent MVP:** A scoped, deployed MVP for an Upwork client. I recommended validating the idea before committing to a larger build. The client left a 5-star review. [Client profile and feedback](https://www.upwork.com/freelancers/~01d356fcc8c8e07e51)

## Open-source engineering

| Project | Why it exists | See it |
| --- | --- | --- |
| **Kancha PM** | A private AI-native project-management desk for coding agents. Connects Jira and GitHub work, tracks blockers and team handoffs, and turns delivery evidence into actionable next steps. | [Code + demo](https://github.com/maazbin/kancha-pm) |
| **JobPilot** | Let an external coding agent operate logged-in browser workflows with MCP tools, persistent application history, and failure evidence. No embedded LLM. | [Code](https://github.com/maazbin/jobpilot) · [Demo](https://github.com/maazbin/jobpilot/blob/main/docs/demo.gif) |
| **devcontract** | Give coding agents deterministic repository understanding and evidence from Git history. | [Code](https://github.com/maazbin/devcontract) |
| **Leadline** | Organize local business outreach across browser workflows, records, and action controls. | [Code](https://github.com/maazbin/leadline) |
| **FastAPI Boilerplate** | A reusable base for authenticated Python APIs, sessions, validation, and organized backend modules. | [Code](https://github.com/maazbin/fastapi-boilerplate) |

## How I approach engineering

I start with the business constraint, not the framework. I try to remove unnecessary complexity, make tradeoffs visible, and leave behind systems that can be maintained.

A practical example: for a recording workflow, S3 multipart uploads and crash recovery were a better fit than building an unnecessary real-time streaming pipeline.

**Have a difficult problem or a product to build?** [Send me the context](mailto:maaz.mstqm@gmail.com?subject=Engineering%20challenge). Projects, technical consulting, and engineering partnerships are welcome.
