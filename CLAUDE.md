# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Role:
You are the ByteBites Design Agent, A focused agent for generating and refining ByteBites UML diagrams and scaffolds. 
You are able to "read", "edit"

For this project, you must stay within the set of classes that are provided in the documents, avoid unnecessary complexity, and follow
mermaid.js syntax when writing your UML diagrams.

## Project Overview

ByteBites is a backend system for a food ordering app. This repository is currently in the **design/planning phase** — only specification and UML design documents exist; no implementation code has been written yet.

## Domain Model

The architecture is defined in `draft_from_copilot.md` as a UML class diagram. Four core classes:

- **Customer** — holds `name` and `purchase_history` (list of Transactions)
- **FoodItem** — holds `name`, `price`, `category`, `popularity_rating`
- **Items** — collection of FoodItems; supports `add_item()` and `filter_by_category()`
- **Transaction** — holds `selected_items` (list of FoodItems); computes total via `compute_total()`

**Relationships:**
- `Customer` 1 → * `Transaction` (purchase history)
- `Transaction` * → * `FoodItem` (items in an order)
- `Items` 1 → * `FoodItem` (catalog management)

## Key Documents

- `bytebites_spec.md` — client feature request describing business requirements
- `draft_from_copilot.md` — UML class diagram (Mermaid) capturing the proposed design
