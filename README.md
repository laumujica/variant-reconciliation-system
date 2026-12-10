![VRS — Variant Reconciliation System: Make the meaningful decisions visible.](docs/assets/vrs-cover.jpg)

# Variant Reconciliation System

**A structured way to make content decisions before production.**

The Variant Reconciliation System (VRS) is a review tool developed from a real editorial workflow. It helps teams compare different versions of a page, make decisions component by component, and prepare an approved content reference for production.

The original client-specific prototype was called the **Variant Decision Board (VDB)**. VRS is a public demonstration of the same approach, adapted with fictional material.

**Laura Mujica · 2026**  
Creative workflow design · Content systems · AI-assisted development · Production research

[Open the demo](https://laumujica.github.io/variant-reconciliation-system/demo/)

## The challenge

A client had developed the concept and content for a multi-volume book using AI-generated page images. Many pages existed in several versions, with differences in wording, layout and visual elements.

An initial audit revealed that rebuilding the pages as editable files would require many content decisions first. Selecting one complete version could mean losing useful material from another, while manually comparing every version made the review process difficult to track.

The client had limited time available, and we worked remotely across time zones. The process needed to make individual decisions clear and allow us to work asynchronously.

## The approach

I designed a workflow that separates the source material into meaningful component groups. Instead of choosing an entire page, the client could compare the available options for each component, record decisions and add context.

The original board was tested with the client on selected pages from two volumes. One review set contained **seven source versions and 13 component groups**; other pages could require a different number of decisions.

The tool evolved through use. An early version saved decisions only on the client’s computer. When the client traveled, we realized that I could not access those decisions. I then incorporated cloud storage so we could both work with the same information.

## How the review works

1. **Sources:** explore the complete page versions and add notes.
2. **Decisions:** compare options for each component, select content, add context and record the decision.
3. **Approved summary:** see the selected material together.
4. **Activity:** review the history of decisions and changes.
5. **Review & Export:** compare approved images with their extracted text, make corrections and export the checked content as a Markdown file.

The workflow also defines different responsibilities. The client makes content decisions, while the designer or administrator checks the text against the approved images and prepares the export.

## The public demo

The demo uses three fictional AI-generated page versions, four component groups and 11 options. The sample content was created for this demonstration to protect the client’s material.

The public version illustrates the review process with simulated roles and locally saved decisions. It can be reset to explore the workflow again. The original prototype used cloud storage to share decisions between participants.

![The VRS public demo showing three fictional page variants and the five review stages.](docs/assets/vrs-demo-current.png)

The board works with prepared source material and component data. It does not automatically analyze newly uploaded pages or build an editable InDesign document.

## My role

I audited the source material, identified the decisions needed before production, designed the review workflow and interface, and directed its AI-assisted development.

The wider project also included refining the identity manual, defining production requirements, testing editable page reconstruction, and assessing what would be needed to prepare the book for print.

## Outcome and learning

The client found the tool useful, and we used it to make progress on selected pages. The pilot helped clarify both the value of a shared review process and the scale of the work still ahead.

The agreed time and budget were not sufficient to complete the broader production. After further diagnosis and testing, I explained the conditions required to continue and recommended a handoff to a specialist.

The experience reinforced the importance of connecting an initial audit to a clear scope, and of revisiting that scope when the evidence shows that a project needs more time or different expertise.

## Technology

The public demo uses HTML, CSS and vanilla JavaScript. The original prototype used Firebase Firestore for shared data.

---

**Laura Mujica · 2026 ⚡**  
[lauramujica.com](https://lauramujica.com/)
