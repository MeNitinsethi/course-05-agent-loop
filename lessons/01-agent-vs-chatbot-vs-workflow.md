# Lesson 1: Agent vs chatbot vs workflow: honest definitions

> Module 5 - The Agent Loop | Unwrapping AI
> Beginner promise: no prior clue is assumed. Read slowly, type the code, break it, fix it.
> Time: about 35 minutes. Code for this lesson: `src/course05/agent.py`, `src/course05/planner.py`

## 1. A story first

A shop owner asks three different systems the same question: "Clean this customer file." The chatbot replies with a polite list of cleaning tips and stops. The workflow runs a fixed script: trim spaces, fix dates, remove duplicates, in that exact order, every time. The agent profiles the file first, notices this file has email typos but no broken dates, proposes only the fixes this file needs, checks the result after each one, and stops when quality reaches the target.

The difference was not intelligence. It was who decides the next step, and whether the system checks its own result before choosing again.

## 2. The idea in plain English

Use these definitions and you will never be confused by marketing again. A **chatbot** turns one message into one reply; a human drives every turn. A **workflow** follows a path a programmer fixed in advance; the steps and their order are known before the run starts. An **agent** runs a loop: it observes the current situation, chooses the next action itself, acts, checks what happened, and repeats until a goal is met or a limit stops it.

The honest test is one question: *can the system change its plan based on what it just saw?* If no, it is a chatbot or a workflow, however impressive the demo looks. If yes, it is an agent, and it inherits every risk in this module: loops, drift, cost and confident mistakes. Agents therefore need limits, verification and approval gates.

| System | Who picks the next step? | Best for | Main risk |
|---|---|---|---|
| Chatbot | The human, each turn | Questions, drafting, advice | Fluent but wrong answers |
| Workflow | The programmer, in advance | Known, repeatable processes | Brittle when reality changes |
| Agent | The system, inside a loop | Open-ended tasks with checks | Loops, drift, runaway cost |

## 3. Real-world case

Support ticket triage shows the boundary well. Classifying a ticket into billing, technical or account is a workflow: the categories are known and a fixed pipeline does it cheaply. Investigating why one customer's invoices keep failing is agent-shaped: nobody knows in advance what to check, so the system must observe, decide and adapt. Mature teams reserve agents for the part that genuinely needs judgement, because every agent step costs money and can wander.

## 4. Build along

Type this yourself. Do not copy-paste the first time; typing builds memory.

```python
import sys
sys.path.insert(0, "src")
from course05 import DataCleaningAgent, messy_rows, policy_approver

agent = DataCleaningAgent(approver=policy_approver(approve_risky=True))
state = agent.run(messy_rows())
print(state.termination_reason)   # success_target_reached
print(state.applied)              # the fixes it chose, in order
print(len(state.trace), "trace events")
```

Run it from the module folder. The planner is a deterministic mock, not a live model. What makes this an agent is the loop around it: observe quality, choose one fix, verify it, decide whether to continue.

## 5. How professionals use this

- Name the system honestly: chatbot, workflow or agent. The name decides the safety machinery.
- Default to a workflow. Promote a step to an agent only when the next step genuinely depends on what the previous step found.
- Draw the loop on one page before coding: observe, think, act, check, stop. If you cannot draw the stop, you are not ready.
- Keep the decision-maker replaceable. In this module `MockPlanner` can be swapped for a model call without touching the loop.

## 6. Common beginner mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Calling every chatbot an agent | The team skips limits and verification because "it is just chat" | Apply the plan-changing test before naming the system |
| Using an agent for a fixed process | Slower, costlier and less predictable than a script | Write the workflow; add judgement only where needed |
| Letting the model decide everything | No step can be tested or priced in advance | Fix what you can, delegate only the open choices |
| No stop condition in the demo | The demo works, production loops at 3 a.m. | Define goal, step cap and budget before the first run |

## 7. Mini exercise (15 minutes)

1. List five tasks from your own work and label each chatbot, workflow or agent using the plan-changing test. Defend each label in one sentence.
2. Run the demo, then run it with `--deny-risky` and compare the applied fixes. Which system behaviour changed: the planner, or the permission around it?
3. Open `planner.py` and find where a real model call would replace `MockPlanner.propose`. Write down what shape its answer must have.

## 8. Interview angle

**Question:** What makes a system an agent rather than a chatbot with tools?

**Strong answer shape:** An agent runs a goal-directed loop: it observes state, selects the next action itself, executes it, checks the result against a success criterion, and repeats or stops under explicit limits. A chatbot produces replies turn by turn under human direction, and a workflow follows a path fixed in advance. Tools alone do not make an agent; autonomous next-step selection inside a verified loop does.

**Follow-up trap:** "So more autonomy is always better?" No. Autonomy is a cost: unpredictability, spend and risk. The professional answer is the least autonomy that solves the problem, with gates where actions become irreversible.

## 9. Checkpoint

- [ ] I can define chatbot, workflow and agent without reading.
- [ ] I ran the agent and read its applied-fix list and termination reason.
- [ ] I can point to the exact place a live model would replace the mock planner.
- [ ] I labelled five real tasks and defended each label.

## 10. Teach it back

Explain the three systems using the customer-file story: tips, fixed script, and profile-choose-check loop. End with the plan-changing test. Next lesson: the loop itself, phase by phase.
