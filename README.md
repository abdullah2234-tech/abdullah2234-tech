![Muhammad Abdullah Khan • Software engineering student working on computer networks and machine learning](https://raw.githubusercontent.com/abdullah2234-tech/abdullah2234-tech/main/profile.svg)

<p align="center">
  <a href="https://github.com/abdullah2234-tech/practical-ai-engineering"><b>Practical AI Engineering</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/abdullah2234-tech/NetSim-Pro"><b>NetSim Pro 3</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/abdullah2234-tech?tab=repositories"><b>All repositories</b></a>
</p>

I’m Abdullah, a software engineering student. I like taking a question from class and building a small experiment to see what actually happens.

## [Practical AI Engineering](https://github.com/abdullah2234-tech/practical-ai-engineering)

**The coding agent searches combinations of 24 reviewed Python operations. It uses no LLM.**

In Volume I, I show how to train a small Transformer from scratch. Volume II builds a separate local program that ranks short sequences of operations and checks them against examples. When a review fails, the program keeps that case for the rest of the search. Its model weights stay the same.

For example, summing `[-2, 3, 4]` gives 5. To meet the request “sum positive values,” the agent finds a two-step solution that filters first and returns 7.

| Volume | Read | Practice |
| --- | --- | --- |
| **I** · From Python to Language Models | [350 pages](https://github.com/abdullah2234-tech/practical-ai-engineering/blob/main/volume-1/Practical-AI-Engineering.pdf) | [73 workshops](https://github.com/abdullah2234-tech/practical-ai-engineering/tree/main/volume-1) |
| **II** · Building Autonomous Agents | [151 pages](https://github.com/abdullah2234-tech/practical-ai-engineering/blob/main/volume-2/Practical-AI-Engineering-Vol-II.pdf) | [30 workshops](https://github.com/abdullah2234-tech/practical-ai-engineering/tree/main/volume-2) |

[Try the five-minute lab](https://github.com/abdullah2234-tech/practical-ai-engineering#try-a-five-minute-experiment) · [Download the books and code](https://github.com/abdullah2234-tech/practical-ai-engineering/releases/tag/v1.0.0)

## [NetSim Pro 3](https://github.com/abdullah2234-tech/NetSim-Pro)

**If packet 3 goes missing, what happens to packet 4?**

My teammates and I built a desktop simulator to make that question visible. In our 12-packet example, Go-Back-N resends five packets. Selective Repeat keeps the later packets in a buffer and resends just one.

[![NetSim Pro showing packet 4 waiting in the receiver buffer](https://github.com/abdullah2234-tech/NetSim-Pro/raw/main/docs/images/buffer.png)](https://github.com/abdullah2234-tech/NetSim-Pro)

[Run the simulator](https://github.com/abdullah2234-tech/NetSim-Pro#run-the-desktop-lab) · [Explore the model](https://github.com/abdullah2234-tech/NetSim-Pro/blob/main/docs/model.md) · [Try the sample experiment](https://github.com/abdullah2234-tech/NetSim-Pro/blob/main/examples/lost-packet.json)

## What I’m learning

- **Networking** — how timing, packet loss and receiver capacity change throughput.
- **Machine learning** — how tokenization and training shape a small language model.
- **Software development** — writing repeatable tests in Python and building apps with Java and Flutter.

If you use NetSim in a lab, [share a scenario](https://github.com/abdullah2234-tech/NetSim-Pro/issues) you’d like to see explained.
