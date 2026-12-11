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
  The effort focuses on extending Archi, our LLM-RAG–based framework, and deploy a number of applications based on Archi, to strengthen daily operations and automated diagnostics across CMS computing services.
  The project aims to further expand Archi into a robust, production-ready, agentic framework capable of assisting Tier-0 operations, data and MC production, and distributed data management workflows.
  The long-term vision is an intelligent operational companion that can accurately retrieve CMS-specific knowledge, reason about system states, summarize and classify issues, propose solutions, and eventually act autonomously through agentic tools.

proposal: /assets/pdfs/dalfonso_USCMS_March2026.pdf

mentors:
  - Christoph Paus (MIT)

current_status: >
    <br>
    <b>2026 Q4 </b>
    <br>
    *   workshop co-organized at CERN (19–23 October 2026)
        * https://indico.cern.ch/event/1716863/timetable/
    *   paper draft in preparation:
    	* Present 3 computing deployments: ComOps, Crab, SubMIT
	* Build Knowledge base for each computing system +  read-only live tools (MCP)
	* Run a fact-level evaluation
	* Evaluate 5 retrieval interfaces 
	* valuate different LLM models
        * Main conclusions:
           * retrieval interface doesn't matter
	   * model matter
	   * multi-round search and live tools matter
    <br>
    <b>2026 Q3 </b>
    <br>
    *   What's has been done:
        *   the work has focused on the Submit Analysis Facility as a relatively self-contained environment. Archi became an administrator assistant to suggeste actions for diagnosing and addressing problems.
        *   established an Knowledge graph with Static documentation, such as user and administrator guides and scripts
        *   runned basic benchmarking of answers to 16 recurring questions (later extended to 27 questions) using local Qwen3.8 model on a V100 GPU (later extended to OpenAI models)


presentations:
  - title: "Report week 40"
    date: "29-sept"
    url: https://indico.cern.ch/event/1735706/#6-submit-support
    meeting: Archi General Meeting

presentations:
  - title: "Report week 41"
    date: "6-oct"
    url: https://indico.cern.ch/event/1738948/#6-submit-support
    meeting: Archi General Meeting

presentations:
  - title: "Report week 42"
    date: "13-oct"
    url: https://indico.cern.ch/event/1741709/
    meeting: Archi General Meeting

presentations:
  - title: "Report week 45"
    date: "3-nov"
    url: https://indico.cern.ch/event/1749409/
    meeting: Archi General Meeting


presentations:
  - title: "Report week 47"
    date: "10-nov"
    url: https://indico.cern.ch/event/1752302
    meeting: Archi General Meeting

presentations:
  - title: "Overview of Archi paper: "Evaluating AI Assistants for Scientific Computing with Archi""
    date: "1-dec"
    url: https://indico.mit.edu/event/2412/
    meeting: MIT weekly meeting

---
