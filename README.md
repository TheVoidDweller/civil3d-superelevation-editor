# Superelevation Editor for Civil 3D

**A table and an editable diagram in one window, where every lane has its own line.**

A Dynamo tool for Autodesk Civil 3D that edits the superelevation of an alignment lane by lane. Developed by **Filipe Berbert**, a civil engineer working on road design and engineering automation.

> **Status: prototype (v0.1.0).** Tested with simulated Civil 3D objects. Validation in a live drawing is the next step.

[Connect on LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [See my road design toolkit](https://github.com/TheVoidDweller/road-geometric-design-tool)

![Editor window: critical station table above, superelevation diagram below, with spirals in yellow and circular curves in blue](assets/editor.png)

The interface is in **Portuguese** and keeps the Civil 3D names for critical stations. The alignment shown here is fictional.

This repository presents the project, its method and a worked verification example. The source code and the Dynamo graph are not included.

## Why I built this

Civil 3D already has a tabular editor and grips in the superelevation view. In my own work, two things kept slowing me down. When lines overlap, such as a lane and its shoulder at full superelevation, it is hard to move one without the other. And I wanted to see tangents, spirals and curves behind the diagram while shaping it.

So I designed an editor around a simple idea: each lane is its own line, with its own vertices, and the geometry is always visible behind it.

## Current features

| Feature | What it does |
| --- | --- |
| Table and diagram together | A change in one appears in the other at once. |
| Geometry background | Tangent, spiral and circular curve regions, with TS, SC, CS and ST points, radius and direction. |
| Independent vertices | Create, delete or drag a vertex on one lane. The other lanes stay where they are. |
| Overlap control | Where vertices coincide, the editor says how many there are and picks one. The space bar switches between them, and Shift moves them together. |
| Lane locking | Choose which lanes are visible and which can be edited. |
| Snapping | To 0 %, to the other lanes, to existing critical stations and to geometry points. |
| New superelevation curves | Can be created on a curve that does not have one yet. |
| Undo, redo, built-in help | Nothing is written to the drawing until the user applies the changes. |

![Two vertices at the same point: the label names both and shows which one is selected](assets/overlapping-vertices.png)

The Portuguese diagram labels TE, EC, CE and ET are TS, SC, CS and ST in English.

## Method

In Civil 3D, a critical station is shared by all lanes, and each lane has its own slope there. The editor keeps that structure and adds one distinction:

- A **vertex** is a station where that lane changes its rate. The designer controls it.
- A **free point** is a station where that lane passes straight through. Its value is always interpolated between the neighbouring vertices.

To move one lane alone, the editor adds a manual critical station for it and leaves the other lanes as free points on their existing lines, so their shape does not change.

When the changes are applied, the editor reads every critical station back and compares it with the edited diagram.

## Worked verification example

### Case S-01: reduce the shoulder slope without touching the lane

A right-hand curve with R = 460 m, 60 m spirals and full superelevation of 6 %. The left lane and its outside shoulder coincide at 6 % from 0+240 to 0+400. The shoulder is reduced to 4 % at both ends of that section. The lane must not move.

![After the edit: the shoulder line drops to 4 % while the lane stays at 6 %](assets/independent-edit.png)

The shoulder now runs straight from −5 % at 0+130 to +4 % at 0+240, a rate of 9 / 110 = 0.0818 % per metre.

| Station | Shoulder, hand calculation | Shoulder, editor | Lane, before and after |
| --- | --- | --- | --- |
| 0+160 End Normal Crown | −5 + 9 × 30/110 = −2.55 % | −2.55 | −2.00 |
| 0+180 Level Crown | −5 + 9 × 50/110 = −0.91 % | −0.91 | 0.00 |
| 0+200 Reverse Crown | −5 + 9 × 70/110 = 0.73 % | 0.73 | 2.00 |
| 0+230 Low Shoulder Match | −5 + 9 × 100/110 = 3.18 % | 3.18 | 5.00 |
| 0+240 Begin Full Super | 4.00 % | 4.00 | 6.00 |

This checks the editing logic. It says nothing about whether a 4 % shoulder is the right design choice for a given project.

## Engineering workflow

1. **Calculate superelevation in Civil 3D** with the project criteria.
2. **Open the graph in Dynamo** and run it. Choose the alignment in the window.
3. **Edit** in the table or in the diagram.
4. **Apply** the changes and read the result log.
5. **Rebuild the corridors** that use the alignment and review the sections.

## How it is built

Python on Dynamo for Civil 3D, using the Civil 3D .NET API and a Windows Forms interface. The superelevation model is plain Python and does not depend on Civil 3D, so the editing rules can be tested outside the program. Automated checks cover reading, the main edits, writing and reading back.

Developed for Civil 3D 2026 (Dynamo 3.4).

## Technical scope and status

- Tested with simulated Civil 3D objects and the real window. **Not yet validated in a live drawing.**
- The editor does not calculate superelevation from design criteria. It edits what Civil 3D calculated.
- New critical stations require design speeds on the alignment.
- A whole superelevation curve cannot be deleted from the editor.
- Curve smoothing is neither displayed nor changed.
- Station equations are not handled. Raw stations are used.

Results must be verified by the responsible engineer. The project makes no claim of certification or measured productivity gains.

## Roadmap

These are possible next steps, not commitments:

- Validation on live drawings.
- Automatic superelevation from Brazilian design criteria.
- English interface.

## About the developer

**Filipe Berbert Miranda**  
**Road Design Engineer | Digital Engineering | Automation | Computational Workflows**

I am a Brazilian civil engineer with experience in road geometric design and infrastructure projects. I build tools that reduce repetitive engineering tasks, and I am interested in opportunities in road design, digital engineering and automation, including international roles and relocation.

[LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [GitHub](https://github.com/TheVoidDweller)

## Feedback

Technical feedback is welcome, especially from designers who edit superelevation diagrams by hand. Please use fictional or anonymized examples when describing a workflow.

---

*Independent project. Autodesk, AutoCAD and Civil 3D are trademarks of Autodesk, Inc., which has no connection with this tool.*
