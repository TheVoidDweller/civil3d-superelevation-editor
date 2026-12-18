# Superelevation Editor for Civil 3D

**Edit superelevation lane by lane, check it, and show it on the plan, in one window.**

A Dynamo tool for Autodesk Civil 3D that edits the superelevation of an alignment lane by lane. Developed by **Filipe Berbert**, a civil engineer working on road design and engineering automation.

> **Version 0.2.1.** Validated by the developer in Civil 3D 2026.

[Connect on LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [See my road design toolkit](https://github.com/filipeberbert/road-geometric-design-tool)

![Editor window: critical station table above, superelevation diagram below, with spirals in yellow and circular curves in blue](assets/editor.png)

The interface is in **Portuguese** and keeps the Civil 3D names for critical stations. The alignment shown here is fictional.

This repository presents the project, its method and worked verification examples. The source code and the Dynamo graph are not included.

## Why I built this

Civil 3D already has a tabular editor and grips in the superelevation view. In my own work, two things kept slowing me down. When lines overlap, such as a lane and its shoulder at full superelevation, it is hard to move one without the other. And I wanted to see tangents, spirals and curves behind the diagram while shaping it.

So I designed an editor around a simple idea: each lane is its own line, with its own vertices, and the geometry is always visible behind it.

Editing is only part of the job. The designer also has to find mistakes, protect earlier work, rebuild the corridor and show the cross slopes on the plan. Version 0.2 brings those steps into the same window.

## Current features

**Editing**

| Feature | What it does |
| --- | --- |
| Table and diagram together | A change in one appears in the other at once. |
| Geometry background | Tangent, spiral and circular curve regions, with TS, SC, CS and ST points, radius and direction. |
| Independent vertices | Create, delete or drag a vertex on one lane. The other lanes stay where they are. |
| Overlap control | Where vertices coincide, the editor says how many there are and picks one. The space bar switches between them, and Shift moves them together. |
| Lane locking and snapping | Choose which lanes can be edited. Snap to 0 %, to other lanes, to critical stations and to geometry points. |
| New superelevation curves | Can be created on a curve that does not have one yet. |
| Undo, redo, built-in help | Nothing is written to the drawing until the user applies the changes. |

**Working with the drawing**

| Feature | What it does |
| --- | --- |
| Window stays open | Civil 3D remains usable while the editor is open. Changes are applied without closing it. |
| Automatic backup | A copy of the superelevation is saved before every write and can be loaded back, for example after a recalculation replaces manual edits. |
| Corridor rebuild | The corridors that use the alignment can be rebuilt as the changes are applied. |
| Plan marker | Selecting a station marks it temporarily on the plan and centres the view on it. |
| Checks | Lists likely problems by station. Clicking one goes to that station. |
| Slope arrows | Draws arrows and percentages on the plan, with the pavement width read from the corridor. |

![Two vertices at the same point: the label names both and shows which one is selected](assets/overlapping-vertices.png)

The Portuguese diagram labels TE, EC, CE and ET are TS, SC, CS and ST in English.

### What the checks look for

- Superelevation curves that overlap.
- Full superelevation that does not cover the whole circular curve.
- Relative gradient above a limit set by the user.
- Difference between lane and shoulder slopes above a limit set by the user.
- Corridor regions with no section at the superelevation critical stations. The editor can turn that option on.
- New stations outside a superelevation curve, and alignments without design speeds.

### How the arrows work

The arrows point in the direction of water flow. A crowned section gets one arrow on each side of the axis. A section that falls to one side gets a single arrow from edge to edge. A level side gets a double-headed arrow.

![Arrows generated at four stations: normal crown, level crown, reverse crown and full superelevation](assets/slope-arrows.png)

The figure is drawn from the polylines and texts that the tool created for the fictional alignment. They are ordinary objects on their own layers. Generating them again replaces only the arrows of that alignment.

## Method

In Civil 3D, a critical station is shared by all lanes, and each lane has its own slope there. The editor keeps that structure and adds one distinction:

- A **vertex** is a station where that lane changes its rate. The designer controls it.
- A **free point** is a station where that lane passes straight through. Its value is always interpolated between the neighbouring vertices.

To move one lane alone, the editor adds a manual critical station for it and leaves the other lanes as free points on their existing lines, so their shape does not change.

When the changes are applied, the editor saves a backup, writes the changes in one transaction, reads every critical station back and compares it with the edited diagram.

## Worked verification examples

All three cases use the fictional alignment shown above: a right-hand curve with R = 460 m, 60 m spirals and full superelevation of 6 %.

### Case S-01: reduce the shoulder slope without touching the lane

The left lane and its outside shoulder coincide at 6 % from 0+240 to 0+400. The shoulder is reduced to 4 % at both ends of that section. The lane must not move.

![After the edit: the shoulder line drops to 4 % while the lane stays at 6 %](assets/independent-edit.png)

The shoulder now runs straight from −5 % at 0+130 to +4 % at 0+240, a rate of 9 / 110 = 0.0818 % per metre.

| Station | Shoulder, hand calculation | Shoulder, editor | Lane, before and after |
| --- | --- | --- | --- |
| 0+160 End Normal Crown | −5 + 9 × 30/110 = −2.55 % | −2.55 | −2.00 |
| 0+180 Level Crown | −5 + 9 × 50/110 = −0.91 % | −0.91 | 0.00 |
| 0+200 Reverse Crown | −5 + 9 × 70/110 = 0.73 % | 0.73 | 2.00 |
| 0+230 Low Shoulder Match | −5 + 9 × 100/110 = 3.18 % | 3.18 | 5.00 |
| 0+240 Begin Full Super | 4.00 % | 4.00 | 6.00 |

### Case S-02: a transition that is too short

The left lane is 3.60 m wide. Its full superelevation is moved from 0+240 to 0+210, so the lane now turns from −2 % to +6 % in 50 m. The limit in the window is 0.50 %.

![Checks tab: three warnings for relative gradient and one corridor region without sections at critical stations](assets/checks.png)

| Item | Hand calculation | Editor |
| --- | --- | --- |
| Relative gradient before | 3.60 × 8 / 80 = 0.36 % | No warning |
| Relative gradient after | 3.60 × 8 / 50 = 0.576 % | 0.58 % |
| As a ratio | 100 / 0.576 = 1:174 | 1:174 |

The same result appears three times because each interval between critical stations is checked separately.

### Case S-03: length of the slope arrows

The right lane is widened by 0.60 m on the inside of the curve, in proportion along the spiral.

| Station | Hand calculation | Arrow drawn |
| --- | --- | --- |
| 0+160 Normal crown | 3.60 m on each side | 3.600 and 3.600 |
| 0+200 Reverse crown | 3.60 + 3.60 + 0.60 × 20/60 = 7.40 m, to the right | 7.400, to the right |
| 0+240 Full superelevation | 3.60 + 3.60 + 0.60 = 7.80 m, to the right | 7.800, to the right |

These cases check that the implementation follows its method. They say nothing about whether a 4 % shoulder or a 0.50 % limit is the right choice for a given project.

## Engineering workflow

1. **Calculate superelevation in Civil 3D** with the project criteria.
2. **Open the graph in Dynamo** and run it. Choose the alignment in the window.
3. **Edit** in the table or in the diagram.
4. **Review the checks** and go to each station that needs attention.
5. **Apply** the changes. The editor saves a backup and, if selected, rebuilds the corridors.
6. **Generate the slope arrows** and review the plan and the sections.

## How it is built

Python on Dynamo for Civil 3D, using the Civil 3D .NET API and a Windows Forms interface. The superelevation model is plain Python and does not depend on Civil 3D, so the editing rules can be tested outside the program. Automated tests cover reading, the main edits, writing and reading back, backups, checks and arrows.

The tool runs from a single Dynamo file and needs no administrator rights. Developed for Civil 3D 2026 (Dynamo 3.4).

## Technical scope and status

- Version 0.2.1 was validated by the developer in Civil 3D 2026. The examples on this page were generated outside Civil 3D, from simulated objects, so that no project data is shown.
- The editor does not calculate superelevation from design criteria. It edits what Civil 3D calculated.
- The limits used by the checks are entered by the user. The editor does not include design standard tables.
- The arrows do not follow later changes. They have to be generated again.
- Arrows cover the travel lanes only, not the shoulders. On divided roads with a median, each carriageway needs its own alignment.
- New critical stations require design speeds on the alignment.
- A whole superelevation curve cannot be deleted from the editor.
- Curve smoothing is neither displayed nor changed.
- Station equations are not handled. Raw stations are used.

Results must be verified by the responsible engineer. The project makes no claim of certification or measured productivity gains.

## Roadmap

These are possible next steps, not commitments:

- Automatic superelevation from Brazilian design criteria.
- English interface.

## About the developer

**Filipe Berbert Miranda**  
**Road Design Engineer | Digital Engineering | Automation | Computational Workflows**

I am a Brazilian civil engineer with experience in road geometric design and infrastructure projects. I build tools that reduce repetitive engineering tasks, and I am interested in opportunities in road design, digital engineering and automation, including international roles and relocation.

[LinkedIn](https://www.linkedin.com/in/filipe-b-6b13359a/) · [GitHub](https://github.com/filipeberbert)

## Feedback

Technical feedback is welcome, especially from designers who edit superelevation diagrams by hand. Please use fictional or anonymized examples when describing a workflow.

---

*Independent project. Autodesk, AutoCAD and Civil 3D are trademarks of Autodesk, Inc., which has no connection with this tool.*
