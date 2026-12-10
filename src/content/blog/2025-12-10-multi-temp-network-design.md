---
layout: post
title: "Consolidating Three Cold-Chain Networks into One: A Supply Chain Network Design Case Study"
category: blog
description: "How we used GIS analysis and mixed-integer optimization at LF Logistics to consolidate 78 multi-temperature facilities across Indonesia into 37 shared sites, cutting logistics costs by 17%."
date: 2025-12-10
tags:
  - supply-chain
  - operations-research
  - optimization
  - gis
  - cold-chain
  - logistics
draft: false
---

During my time on the Supply Chain Analytics team at LF Logistics, I worked on a supply chain network design (SCND) study for one of Indonesia’s largest food producers. The company operated three distinct consumer food businesses—spanning dairy, frozen poultry and processed meats, and ambient ready-to-eat foods—that had grown independently over time.

Because each business unit maintained its own plants, warehouses, delivery routes, and carrier contracts, three separate supply chains were running side by side across the Indonesian archipelago. Leadership wanted to know: **could merging all three businesses into a single, shared multi-temperature network reduce total logistics costs without degrading customer delivery times?**

## The Baseline: Fragmented Flows Across an Archipelago

Using 2018 operational data as our baseline, we mapped out the scale and fragmentation of the existing distribution footprint:

* **Total Volume:** 267.7 million kg shipped across roughly 77,000 customer locations (Brand A dairy at 16%, Brand B frozen protein at 24%, and Brand C consumer foods at 60%).
* **Facility Footprint:** 78 flowthrough sites (distribution centers, hubs, depots, and agents) spread across 123 cities. Thirteen cities housed more than three company facilities—including one city in East Java with nine separate sites across the three brands.
* **Temperature Regimes:** Products moved across three distinct cold-chain tiers—ambient (~25 °C), chilled (~4 °C), and frozen (-18 °C)—each requiring specialized storage and refrigerated transport.
* **Cost Structure:** Total baseline distribution cost was **IDR 372.6 billion** (1,392 IDR/kg), split 64% in freight (IDR 238.7 billion) and 36% in warehousing and handling (IDR 133.8 billion). Cold-chain complexity drove steep unit-cost differences: ambient shipments averaged 1,054 IDR/kg, chilled 1,596 IDR/kg, and frozen 1,928 IDR/kg.

Order frequency data revealed why the fragmented network was so expensive to run. Roughly 75% of Brand C’s 69,300 customers and 60% of Brand B’s 4,400 customers received deliveries once a month or less, and 80% of Brand C shipments were smaller than 0.1 CBM. Serving small, infrequent drops from 78 overlapping depots left substantial consolidation value on the table.

## Methodology: Combining GIS with Network Optimization

Because evaluating site combinations and lane allocations across 77,000 customer locations and hundreds of candidate cities is combinatorially intractable by hand, we paired spatial analysis in a Geographic Information System (GIS) with a mathematical network optimization model.

### 1. Data Engineering and Spatial Geocoding
Before running any solver, we spent four months collecting, auditing, and reconciling seven core datasets (product, customer, supplier, and site masters alongside a full year of inbound, order, and outbound shipment logs). Over 80,000 customer addresses arrived as unstructured free text and had to be manually standardized and geocoded to city-level coordinates. To keep business units aligned, we hosted interactive validation dashboards and ran structured sign-off cycles with each brand team.

### 2. Estimating Unserved Lane Costs
An optimization model can only evaluate candidate routes if it knows what each lane costs. For existing lanes, we used actual historical unit freight rates (benchmarking against Brand C’s extensive distribution network). For candidate lanes with no shipment history, we calculated great-circle distances and built origin- and temperature-specific linear regression models relating freight cost per kilogram to distance. These regressions achieved R-squared values above 90% (reaching 95% on primary ambient lanes), giving the optimizer reliable cost estimates across every feasible origin–destination pair.

### 3. Center-of-Gravity Screening and MILP Scenarios
We first ran Center-of-Gravity (COG) analyses to establish distance-minimizing benchmarks independent of facility fixed costs. Even without optimizing costs, COG modeling indicated that consolidating depots could cut weighted average outbound distances by 47% to 62%.

We then formulated a multi-echelon, multi-temperature optimization model to test competing network architectures under identical service constraints:
* **Scenarios 3, 4, and 5 (Siloed Brand Optima):** Optimize each brand’s network independently.
* **Scenario 1A (Shared Network, Baseline Service):** Consolidate all three brands into shared multi-temperature sites while holding weighted average delivery lead time at the 2018 baseline of 1.81 days.
* **Scenario 1B (Shared Network, Faster Service):** Consolidate all three brands while cutting average delivery lead time by 25%.
* **Scenario 2 (Temperature-Segregated Networks):** Pool volume across brands, but maintain separate networks for ambient, chilled, and frozen goods.

## Key Findings

### 1. A 37-Site Shared Network Cuts Costs by 17%
Consolidating all three brands into a single multi-temperature network (Scenario 1A) reduced the optimal facility count by 53%—from **78 sites down to 37**—and lowered annual logistics costs by **IDR 61.9 billion (17%)**, bringing unit costs down from 1,392 IDR/kg to 1,161 IDR/kg.

| Metric | 2018 Baseline | Shared Network (Scenario 1A) | Change |
| :--- | :---: | :---: | :---: |
| **Flowthrough sites** | 78 | 37 | -53% |
| **Fixed site cost (IDR billion)** | 63.6 | 54.0 | -15% |
| **Variable site cost (IDR billion)** | 70.3 | 54.4 | -23% |
| **Primary freight: plant to site (IDR billion)** | 75.9 | 86.1 | +13% |
| **Secondary freight: site to customer (IDR billion)** | 162.8 | 116.0 | -29% |
| **Total annual cost (IDR billion)** | **372.6** | **310.6** | **-17%** |
| **Unit cost (IDR / kg)** | 1,392 | 1,161 | -17% |
| **Weighted average lead time (days)** | 1.81 | 1.81 | 0% |
| **Lead time standard deviation (days)** | 1.46 | 2.92 | +100% |

The cost mechanics followed classic network-design trade-offs: consolidating into fewer, larger regional hubs increased primary linehaul freight from plants to sites by 13%, but slashing secondary last-mile distances and pooling truckloads cut site-to-customer freight by 29% and total warehouse costs by 19%.

### 2. Joint Optimization Beats Siloed Optimization—Especially for Smaller Brands
When we optimized each brand independently (Scenarios 3–5), total savings summed to **IDR 59.9 billion** (IDR 3.8B for Brand A, IDR 11.5B for Brand B, and IDR 44.6B for Brand C). Joint optimization unlocked an additional **IDR 2.0 billion** in direct hard savings (IDR 61.9 billion total), alongside substantial operational synergies in shared cold-chain infrastructure, unified food safety standards, and a single order-to-cash back office.

Crucially, the smaller business units benefited the most from integration: Brand A’s allocated savings jumped from 6% alone to 17% in the shared network, and Brand B’s rose from 11% to 17%, as both gained access to Brand C’s dense nationwide distribution backbone. Furthermore, interim runs showed that multi-temperature facilities outperformed temperature-segregated networks (Scenario 2) by roughly 5 percentage points, while tightening average lead times by 25% (Scenario 1B) required 54 sites and traded away roughly two percentage points of cost savings.

### 3. Savings Were Highly Concentrated in Java
Breaking the results down across 11 geographic regions exposed a critical operational nuance: **East Java (IDR 29.6 billion) and Greater Jakarta (IDR 29.0 billion) generated 95% of the net savings.** Seven regions produced IDR 76.4 billion in gross savings, whereas four outer regions—Southern Sumatera, Central Sumatera, Bali & Nusa Tenggara, and Sulawesi—actually experienced IDR 14.5 billion in *higher* costs under a standardized consolidation model due to lower demand density and inter-island shipping economics.

## Five Lessons for Applied Supply Chain Modeling

Looking back, the technical optimization was only half the battle. Five practical lessons stood out from taking this study from raw data to an executive implementation roadmap:

1. **Align on cost accounting boundaries before optimizing.** In an early interim calibration, Brand B appeared to *lose* money in the shared network, holding total projected savings to 10%. Auditing the cost definitions revealed that Brand B’s plant expenses were being double-counted—once as manufacturing cost and again as in-plant DC cost—alongside non-distribution trading costs. Fixing the cost taxonomy brought projected savings to the true 17% figure.
2. **Data cleaning is the real critical path.** Spending months manually geocoding 80,000+ customer addresses and reconciling SKU case-pack weights wasn't glamorous, but without clean master data, linear freight regressions and MILP outputs would have been useless.
3. **Visual maps catch errors that tables miss.** When we presented scenario flow maps to the brand teams in January 2020, operational managers immediately spotted closed depots that were still listed as active in ERP extracts and missing regional distributors. Spatial visualization acted as our single best data-quality audit.
4. **Never report average service levels without dispersion.** Holding weighted average lead time constant at 1.81 days looked great on an executive summary slide, but the standard deviation of lead time doubled from 1.46 to 2.92 days. Consolidating depots inevitably lengthens tail transit times for remote customers—a risk that operations teams must manage explicitly through inventory positioning or scheduled delivery windows.
5. **Use sensitivity runs to de-risk change management.** Closing legacy facilities invites internal resistance. When an advisor flagged potential pushback from Brand A over closing its flagship DC in Bekasi (Greater Jakarta), we ran a constrained sensitivity test forcing that site to remain open. The penalty was just **IDR 14.3 million per year**—0.02% of total savings. Quantifying how cheap that concession was gave leadership an easy way to build consensus and launch a phased, Java-first rollout.