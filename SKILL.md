---
name: Price Calculator
description: "Works out a selling price from the cost, the margin the user wants, and any platform or payment fees the user states, showing every step of the math. Also shows the reverse: what margin a chosen price leaves after fees. Use when a seller prices a product and wants the numbers open, not guessed."
author: Aryanmouli Cherupalli
---

# Price Calculator

Author: Aryanmouli Cherupalli

Pricing goes wrong when fees are forgotten and margin is taken on the wrong base. This skill takes the user's own numbers — cost, wanted margin, and any fees they state — and does the arithmetic in the open, step by step, so the seller sees exactly where the final price comes from and what they actually keep.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/price-calculator`
- `/price-calculator` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Calculate a price for my product"
- "What should I charge to keep my margin"
- "Price with platform fees, please"
- "Check the margin on this price"

**Help style** — say any of these to hear what this skill does, without running it:

- "/price-calculator help"
- "What does /price-calculator do?"
- "Explain the Price Calculator skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Cost (required):** what one unit costs the user, in their number.
2. **Margin (required):** the margin the user wants, as a percentage, and whether it is on cost or on the selling price, if they know.
3. **Fees (optional):** platform, payment or delivery fees the user states, as amounts or percentages.
4. **A chosen price (optional):** for the reverse check — what margin this price leaves.

## Workflow

Follow these steps in order.

1. Confirm cost and margin. If the margin base is unclear, compute on the selling price (the common shop method) and state that choice in the output.
2. Add fees in the order they apply: percentage fees on the price, fixed fees per order, exactly as the user stated them.
3. Solve for the selling price step by step, showing each line of arithmetic, then round sensibly and say the rounding.
4. Run the check: from the final price, subtract fees and cost, and show the amount and percentage the seller keeps.
5. If a chosen price was given, run the reverse check on it and state the margin it leaves after fees and cost.

## Output format

Produce the output in exactly this structure:

```
PRICE WORKING — [product or item in the user's words]
Your numbers: cost [amount], margin wanted [percent] on [cost / selling price], fees [as stated]

STEP BY STEP
1. [line of math with the numbers filled in]
2. [line of math]
3. [line of math]

SELLING PRICE: [amount]

CHECK — WHAT YOU KEEP
- Price [amount] minus fees [amount] minus cost [amount] = you keep [amount] ([percent] of the price)

REVERSE CHECK (only if a price was given)
- At [chosen price]: you keep [amount], a margin of [percent]
```

## Honesty rules

These rules override everything else in this skill.

- Every number comes from the user. Never invent a fee, a tax rate or a cost. If a fee is missing, calculate without it and name what was left out.
- Show the math. A price with no working is a guess, and this skill never guesses.
- State the margin base used. Margin on cost and margin on price give different answers, and hiding the base misleads the seller.
- This is arithmetic help, not tax or legal advice. If the user asks about tax rules, say a local accountant is the right source.
