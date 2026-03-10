# My Instruction-Tuning Dataset

--- Overview

---This dataset is a merged instruction-tuning dataset for training large language models (LLMs). It combines multiple high-quality sources, including:

CodeAlpaca – programming tasks and code explanations

GSM8K – math word problems

Dolly – instruction-following tasks

OASST – human-assistant conversation pairs

WebGLM – web instruction tasks

Science QA – science questions and answers

Hendrycks Math – algebra, geometry, number theory, precalculus, etc.

MMLU-Indic – multiple-choice questions in Indian languages

---The dataset is designed for instruction tuning and instruction-following LLMs.

---Dataset Structure

Split:

train – training examples

validation – evaluation examples

Columns:

Column	Description
instruction	The instruction or question to follow
input	Optional input or context (can be empty)
output	The expected response or solution

Example:

{
  "instruction": "Calculate the area of a circle with radius 5.",
  "input": "",
  "output": "To calculate the area of a circle, use the formula πr². The area is 3.1416 * 5² = 78.54."
}

---
license: apache-2.0
author:Atmanstr
year:2026
---
