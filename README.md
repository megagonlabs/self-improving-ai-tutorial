# From Agentic AI to Self-Improving AI: The Science of Learning After Deployment

**AAAI-27 · Tutorial TH07**  
**Wednesday, February 17, 2027 · Afternoon session (exact time TBD)**  
**Palais des congres de Montreal · Montreal, Canada**  
**Instructor:** [Estevam Hruschka](https://megagon.ai/), Megagon Labs

**[Official AAAI-27 tutorial listing](https://aaai.org/conference/aaai/aaai-27/tutorial-and-lab-forum/list/)** · **[Tutorial and Lab Forum schedule](https://aaai.org/conference/aaai/aaai-27/tutorial-and-lab-forum/)**

> **A system that changes is not necessarily a system that learns. A system that learns is not necessarily a system that improves.**

## Overview

AI agents increasingly reason over complex goals, retrieve information, use tools, maintain memory, and execute extended workflows. Yet an essential question remains: How can an AI system turn experience after deployment into persistent, reliable improvements in future competence?

An agent may produce a better answer after reflection, remember a correction, or modify a workflow,  even without having acquired a durable capability. Genuine self-improvement requires more than successful local adaptation or the accumulation of stored experiences. It requires mechanisms that acquire, preserve, and reuse competence, together with evidence that those mechanisms improve performance beyond the experiences that triggered them.

This tutorial connects foundations in never-ending learning, lifelong and continual learning, reinforcement learning, knowledge representation, and planning with modern work on foundation-model agents, memory, tool learning, verification, and evaluation. It treats self-improvement as a system-level scientific problem: learning can reside in knowledge, memory, skills, tools, policies, workflows, or model parameters, and changes in any of these do not automatically establish improvement.

The purpose of evaluation is to determine when a change leads to a genuine, transferable, and durable competence gain—and when it introduces regressions, drift, or merely the appearance of progress.

## Guiding questions

1. **What should an agent learn?** Knowledge, memories, skills, tools, strategies, workflows, policies, or model parameters.
2. **From what evidence?** Outcomes, feedback, corrections, environmental observations, tool traces, verification signals, and interactions with other agents.
3. **When should learning occur?** During a task, between tasks, after accumulated evidence, or through offline consolidation.
4. **Where should learned competence reside?** In persistent knowledge and memory, reusable procedures, external resources, policies, or parameters.
5. **How can we establish genuine improvement?** By evaluating transfer, retention, robustness, regressions, causal attribution, and future performance.
6. **How can an agent guide its own improvement?** By identifying learning opportunities, proposing updates, seeking evidence, and deciding when changes should be validated, accepted, or rolled back.

## Tutorial program

*Format:** Half-day tutorial; approximately **3.5 hours of instruction and discussion plus a 30-minute break**. The agenda below is provisional and may be refined before the conference.

| Relative time | Duration | Session |
| --- | ---: | --- |
| 2:00pm–2:20pm | 20 min | **1. From Agentic AI to Self-Improving AI**: The missing capability: turning experience into durable competence. |
| 2:20pm–2:45pm | 25 min | **2. Foundations of Learning Over a Lifetime**: Never-ending, lifelong and continual learning; stability, plasticity and knowledge revision. |
| 2:45pm–3:20pm | 35 min | **3. Anatomy of a Self-Improving AI System**:Persistent and competence state; induced competence; update operators; five core questions. Temporary adaptation vs. memorization vs. persistent learning vs. demonstrated improvement. |
| 3:20pm–3:30pm | 10 min | **4. Mechanisms and Architectures for Persistent Learning**: Memory consolidation; knowledge, skills and tools; policy/workflow updates; selective forgetting. |
| 3:30pm–4:00pm | 30 min | **Break** |
| 4:00pm–4:45pm | 45 min | **5.  Case Studies and Lessons Learned**: Evolving knowledge, tool-adaptive agents, and iterative code/reasoning optimization, including failure modes and learning plateaus. |
| 4:45pm–5:20pm | 35 min | **6. Lessons Learned: What Works, What Fails, and Why**: Cross-paper empirical synthesis: feedback, memory, reflection, search plateaus, knowledge incompleteness, verification. |
| 5:20pm–5:50pm | 30 min | **7. Proving Genuine Improvement**: Longitudinal evaluation, transfer, retention, regression testing, attribution, governance and rollback. |
| 5:50pm–6:00pm | 10 min | **Open problems, conclusions, and Q&A**. |

## Who should attend?

Researchers, graduate students, and practitioners in machine learning, natural language processing, knowledge representation and reasoning, multiagent systems, automated planning, continual learning, and AI evaluation. Familiarity with modern AI agents and LLMs is helpful but not required. **No programming or specialized software is needed.**

## Materials

This repository will host or link to tutorial resources as they are prepared and made available:

- **Program and outline**: detailed schedule and learning objectives.
- **Slides**: presentation materials, subject to release permissions.
- **Reading list**: foundational and recent research, with notes on the strength and limitations of the evidence.
- **Worked examples**: illustrative learning mechanisms, evaluations, and design exercises.
- **Companion material**: links to extended textbook-style treatment where available.

Materials and links will be added incrementally; the conference edition will be preserved as a tagged release when finalized.

## Related tutorial and intellectual background

This tutorial builds on, but is distinct from, the earlier **AACL-IJCNLP 2026 tutorial, _Post-Deployment Self-Improving Language Agents: Learning, Memory, and Adaptation_**. The AACL tutorial emphasized language agents; the AAAI tutorial takes a broader, system-level view of self-improving AI, with particular attention to **scientific evidence, persistent competence, and reliable evaluation**.

- [AACL-IJCNLP 2026 tutorial repository](https://github.com/megagonlabs/pdsi-tutorial)
- [AACL-IJCNLP 2026 tutorial publication](https://aclanthology.org/2026.aacl-tutorials.4/)

The discussion also draws on the **Never-Ending Language Learner (NELL)** research program and lessons from long-running AI systems that continually acquire and revise knowledge.

## About the instructor

**Estevam Hruschka** is Lab Director and Staff Research Scientist at **Megagon Labs**. His research spans never-ending learning, natural language understanding, knowledge acquisition, agentic AI, and the evaluation of reliable AI systems. He co-led the NELL research program with Tom Mitchell and collaborators at Carnegie Mellon University; their AAAI 2010 paper, *Toward an Architecture for Never-Ending Language Learning*, received the **AAAI 2025 Classic Paper Award**. His experience includes research and leadership roles at Megagon Labs, Amazon, Carnegie Mellon University, Tsinghua University, the Federal University of Sao Carlos and others.

## Citation and reuse

Please cite the **AAAI-27 tutorial** when referring to this presentation. Full citation metadata and an explicit reuse license will be added once the released materials and their distribution terms are finalized.
