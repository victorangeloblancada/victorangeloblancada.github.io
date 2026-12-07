---
layout: post
title: "Beyond the Lowest Quote: Turning Garment Sourcing into a Constrained Optimization Product"
category: blog
tags:
  - procurement
  - sourcing
  - analytics
  - data
description: Turning garment sourcing and procurement into an optimization product.
date: 2026-12-01
dropcap: false
---

Ask anyone outside apparel sourcing how a global brand decides which factory makes a shirt, and they will probably say: *"You pick the cheapest quote."*

Ask an experienced merchandiser, and they will laugh. In global sourcing, the lowest unit price on a spreadsheet is often a mirage. One factory quotes ten cents less per garment but lacks the capacity to deliver before the seasonal launch window. Another meets the price target but has a history of quality claims that will wipe out your margin in returns and rework. A third offers great unit economics only if you meet a Minimum Order Quantity (MOQ) that leaves you sitting on unsold inventory.

For years, navigating these trade-offs meant living inside a labyrinth of disconnected spreadsheets—juggling vendor scorecards in one file, factory cost breakdowns in another, and intuition-driven volume splits in a third. When we partnered with **LF Sourcing’s Costing Centre of Excellence**, our goal wasn't to build another passive reporting dashboard. It was to turn sourcing from a fragmented spreadsheet exercise into an interactive, optimization-driven decision product.

## Separating the Vendor from the Factory

The first architectural decision had nothing to do with algorithms and everything to do with data modeling. Many sourcing systems treat a vendor as a single monolithic entity. In reality, a single vendor often operates multiple factories across different regions, each with distinct production capacities, labor efficiencies, quality track records, and cost structures.

We deliberately separated vendor-level governance ratings from factory-level operational and cost data. That structural distinction allowed merchandisers to evaluate decisions across three progressive layers:

* **Vendor Screening:** Applying weighted business scorecards and hard qualification filters to eliminate non-compliant suppliers before pricing even enters the conversation.
* **Granular Cost Component Benchmarking:** Refusing to flatten everything into a single Free-on-Board (FOB) or Estimated Landed Cost (ELC) number. Instead, we decomposed garment costs into yarn cost per kilogram, fabric cost per meter, trim and pocketing components, original currency, standardized units, and year-over-year variance—answering not just *what* a garment costs, but *why* it costs what it does.
* **Constrained Order Allocation:** Embedding a **Mixed-Integer Linear Programming (MILP)** model directly inside a Python web application so merchandisers could optimize order splits across eligible factories.

## Why Optimization Beats Ranking

A sorted table can tell you which factory is cheapest; it cannot tell you how to allocate 250,000 units across six factories when each site has hard capacity ceilings, MOQ floors, and quality thresholds.

By formulating order allocation as a MILP problem, the application let users encode real commercial rules—for example, *"minimize total landed cost, allocate zero volume to any factory scoring below 90 on Quality Claim, and respect every site's capacity and MOQ bounds."* Instead of manually negotiating trade-offs cell by cell, merchants could adjust constraints interactively and immediately inspect the mathematically optimal allocation.

## Resisting "Analytics Theater"

Alongside factory optimization, we explored a forward-looking macro-factor cost guidance model—testing whether external drivers such as labor rates, total-factor productivity, electricity costs, commodity prices, and foreign exchange movements across major sourcing hubs (China, India, Vietnam, and Bangladesh) could explain and forecast movements in garment costs.

This is where statistical discipline mattered more than technical ambition. Early on, only three years of annual historical costing data were available ($n = 3$). Fitting a multi-factor predictive regression on three annual observations wouldn't have been data science; it would have been analytics theater. We pushed back, insisting on gathering four seasonal observations per year across those three years ($n = 12$) before trusting a statistical model to guide commercial negotiations.

## From Prototype to Enterprise Benchmark

Built as an interactive Python application and refined through live testing sessions with merchandising teams, the platform demonstrated what happens when analytics is designed around actual decision workflows rather than static slide decks. It was presented to executive leadership and went on to serve as the baseline benchmark when next-generation enterprise costing tools were later developed.

The broader lesson applies well beyond apparel: business intelligence reaches its highest leverage when it stops merely summarizing past costs and starts helping operators compute better future decisions.

*Victor Blancada is a data scientist with a background as a management consultant specializing in procurement. Visit his LinkedIn page [here](https://www.linkedin.com/in/geloblancada/).*
