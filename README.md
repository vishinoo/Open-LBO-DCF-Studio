# LBO Generator

A free, interactive Leveraged Buyout (LBO) modeling tool built as a way to learn private equity modeling through code.

## Why I Built This

I wanted to learn how to build professional LBO models from scratch, understand the mechanics behind private equity transactions, and improve my financial modeling skills.

Instead of only studying existing templates, I decided to build my own LBO modeling engine.

This project represents my process of learning LBOs: every section of the model is built with explanations, reminders, and embedded guidance to help users understand **why** each calculation exists and **how** the model works.

The goal was to make LBO modeling more accessible by combining financial modeling education with software.

## Features

### Interactive LBO Model Builder
- Build a complete LBO model from transaction assumptions to investor returns
- Model:
  - Entry valuation
  - Sources & uses
  - Debt financing
  - Operating projections
  - Cash flow generation
  - Debt paydown
  - Exit assumptions
  - IRR & MOIC calculations

### Learning-Oriented Design
Built with learning in mind:
- Hover over individual model components to see formulas and explanations
- Embedded reminders on how to construct each part of an LBO
- Designed to teach the logic behind the model, not just output numbers

Example:
> "Debt Paydown = Beginning Debt - Mandatory Amortization - Optional Cash Sweep"

Instead of blindly filling cells, users can understand the mechanics behind each calculation.

## Free to Use

This project is completely free.

I built the platform with an API key system, meaning users can insert their own API keys and use the underlying infrastructure as much as they want.

You control your own usage and API costs.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/lbo-generator.git
cd lbo-generator
