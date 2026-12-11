---
layout: postdoc
pagetype: postdoc
shortname: mdalfonso
permalink: /postdocs/dalfonso.html
postdoc-name: Mariarosaria D'Alfonso
title: Research Scientist
active: true
dates:
  start: 2026-04-01
  end: 2027-03-31
photo: /assets/images/team/dalfonso_MIT.jpg
institution: Massachusetts Institute of Technology
e-mail: dalfonso@cern.ch
project_title: Intelligent assistant for U.S. CMS Operation using Large Language Models
project_goal: >
  The effort focuses on extending Archi, our LLM-RAG–based framework, and deploying a number of applications based on Archi, to strengthen daily operations and automated diagnostics across CMS computing services. The project aims to further expand Archi into a robust, production-ready, agentic framework capable of assisting Tier-0 operations, data and MC production, and distributed data management workflows. The long-term vision is an intelligent operational companion that can accurately retrieve CMS-specific knowledge, reason about system states, summarize and classify issues, propose solutions, and eventually act autonomously through agentic tools.
proposal: /assets/pdfs/dalfonso_USCMS_March2026.pdf
mentors:
  - Christoph Paus (MIT)
current_status: >
    <br>
    <b>2026 Q4</b>
    <br>
    
    *   Workshop co-organized at CERN (19–23 October 2026)
        *   https://indico.cern.ch/event/1716863/timetable/
    *   Paper draft in preparation:
        *   Present three computing deployments: ComOps, CRAB, SubMIT
        *   Build a knowledge base for each computing system, plus read-only live tools (MCP)
        *   Run a fact-level evaluation
        *   Evaluate five retrieval interfaces
        *   Evaluate different LLMs
        *   Main conclusions:
            *   the retrieval interface doesn't matter
            *   the model matters
            *   multi-round search and live tools matter
    
    <br>
    <b>2026 Q3</b>
    <br>
    
    *   What has been done:
        *   The work has focused on the SubMIT Analysis Facility as a relatively self-contained environment. Archi became an administrator assistant that suggests actions for diagnosing and addressing problems.
        *   Established a knowledge graph from static documentation, such as user and administrator guides and scripts.
        *   Ran basic benchmarking of answers to 16 recurring questions (later extended to 27 questions) using a local Qwen3-8B model on a V100 GPU (later extended to OpenAI models).

presentations:
  - title: "Report week 40"
    date: 2026-09-29
    url: https://indico.cern.ch/event/1735706/#6-submit-support
    meeting: Archi General Meeting
  - title: "Report week 41"
    date: 2026-10-06
    url: https://indico.cern.ch/event/1738948/#6-submit-support
    meeting: Archi General Meeting
  - title: "Report week 42"
    date: 2026-10-13
    url: https://indico.cern.ch/event/1741709/
    meeting: Archi General Meeting
  - title: "Report week 45"
    date: 2026-11-03
    url: https://indico.cern.ch/event/1749409/
    meeting: Archi General Meeting
  - title: "Report week 46"
    date: 2026-11-10
    url: https://indico.cern.ch/event/1752302
    meeting: Archi General Meeting
  - title: 'Overview of Archi paper: "Evaluating AI Assistants for Scientific Computing with Archi"'
    date: 2026-12-01
    url: https://indico.mit.edu/event/2412/
    meeting: MIT weekly meeting

---
