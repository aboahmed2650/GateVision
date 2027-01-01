# GateVision

**In development** · Computer vision for gate fee review · Documentation only

## Project evolution

**Stage 1 — Experimental prototype**  
I started with a simulation to answer a practical question. Can a system distinguish a vehicle that may owe a fee from one that needs no charge? The [original walkthrough](#a-six-vehicle-walkthrough) and [early evaluation](#evaluation) are preserved below.

**Stage 2 — GateVision 2.5 · In development**  
I’m working on cases where a single image can be misleading. A truck may stop at the gate, a headlight can obscure the cargo bed, and a tarp can hide what’s inside.

| Challenge | Approach under development |
| --- | --- |
| A vehicle stops or appears in two cameras | Keep one crossing record and attach extra views as supporting evidence. |
| Glare hides the load | Compare several frames and locate the cargo bed separately from the cab. |
| A covered load needs a decision | Flag the estimate for a manager who can review the images and correct it. |

**Next step — Independent validation**  
I plan to check missed crossings, repeated counts and fee estimates against independent records before considering live use.

The source code, model weights and market footage remain private. This page documents the work in progress.

---

## Original experiment

**Computer vision for reviewing gate fees at a wholesale fruit market in Yemen**

Two pickups can look almost identical from the front. One brings fruit into the market and leaves empty. The other carries a purchase out. Counting both vehicles tells a manager very little about how much the gate should have collected.

I wanted to answer a more useful question: **which crossings should the manager look at again?**

This repository is a case study of an offline academic prototype. It contains documentation only. The application, training data, model weights and market records are not included.

## A six-vehicle walkthrough

In a simulated run at the entry gate, six vehicles crossed the line. The prototype estimated one fee, exempted three vehicles and flagged two cases for review.

| Crossing | Decision | Reason |
| --- | --- | --- |
| Empty pickup | Exempt | The selected bed region appeared empty |
| Loaded pickup | Fee estimated | Both models cleared the demo thresholds |
| Passenger car | Exempt | Excluded by the example fee rules |
| Motorcycle | Exempt | Excluded by the example fee rules |
| Articulated truck | Review | Body type alone cannot establish the fee or load |
| Possible pickup | Review | The vehicle score was 75.71%, below the 90% threshold |

The simulation uses real traffic images moving through a lane diagram. It does not show footage from the market.

## How it works

1. **Detect a crossing.** For a fixed camera, two narrow strips of the image are compared with an empty lane. After a crossing, the counter waits for a clear gap before it can count again. This helps avoid double-counting a stopped vehicle.
2. **Identify the vehicle.** A five-layer convolutional classifier reads a 32 × 32 grayscale crop and predicts one of five vehicle types.
3. **Check the visible load.** Three small CNNs read a selected 16 × 16 color region inside an open pickup bed. Their average score estimates whether items are visible. The system cannot see through tarps or identify the contents as fruit.
4. **Review exceptions.** The operator selects the entry or exit gate. The prototype applies example rates, saves a frame for review and keeps unresolved cases out of the expected total.

**Stack:** Python, PyTorch, NumPy, Pillow, JavaScript, Canvas and IndexedDB. The browser runs inference locally using exported weights.

## Evaluation

| Task | Test inputs | Correct | Accuracy |
| --- | ---: | ---: | ---: |
| Vehicle classification | 2,346 | 1,921 | 81.88% |
| Visible pickup load | 78 | 70 | 89.74% |

The two tests measure different decisions. Neither measures end-to-end fee accuracy. The load experiment used 69 training regions, 24 validation regions and 78 manually selected test regions. Five load-test images also appeared in the separate vehicle training set with vehicle-type labels only.

One important failure was that **75 of 525 pickups were classified as passenger cars**. A wrong exemption could reduce the expected total. In the load test, six empty beds were classified as loaded and two visible loads were missed. The 90% score threshold is a prototype setting, not a guarantee.

## What I would validate next

The first field test would compare crossings at both gates against independent counts and verified loads. I would measure missed crossings, duplicate counts, incorrect exemptions and how many cases a manager has to review per shift. I would keep different days separate and include night traffic, covered loads and closely spaced vehicles.

The prototype has not been validated at the market. An estimated fee is not proof of payment, and a discrepancy alone cannot establish misconduct.

## Data and contributions

The experiments used a custom subset of [MIO-TCD](https://tcd.miovision.com/challenge/dataset.html), traffic imagery from Canada and the United States licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Similar camera views or vehicles may occur across image splits. Commercial deployment would require appropriately licensed data and fresh validation.

I defined the market problem, described the separate gates and fee rules, set the review requirements and tested the simulation. OpenAI Codex prepared the data and annotations, implemented the prototype, trained the models, ran verification checks and assisted with documentation.
