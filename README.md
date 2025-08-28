# Plan and Execute Multi Agent

This directory contains a notebook that shows how to build a multi-agent with a supervisor capable of not only supervising and routing tasks, but planning how to execute them. This builds on the [deep researcher multi-agent](../deep_researcher_multi-agent) where the supervisor is only responsible for routing tasks between provided workers or sub-agents.

The core idea here is to first come up with a multi-step plan, and then go through that plan one item at a time. After accomplishing a particular task, you can then revisit the plan and modify as appropriate.

![alt text](./static/image.png)

## Multi-Agent Graph
The graph below illustrates how this works in practice, as seen in the [notebook](plan_execute_multi_agent.ipynb)

![alt text](./static/image-1.png)