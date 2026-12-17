# Annotations

This page covers what the terminal annotation tools do with your notes: the Markdown they
produce, how they reach the agent, and how the manager edits and jumps.

## The Markdown

Annotations are listed and handed off oldest first, so the agent reads your notes in the order
you wrote them. The Markdown follows Plannotator's feedback format:

````md
# Annotations on terminal selections

## Annotation 1 (workspace / tab)
Comment on: "the selected text"
> your comment

## Annotation 2 (workspace / tab)
Comment on:
```
a selection
over several lines
```
> your comment
````

## Paste and send

`prefix+ctrl+v` and `prefix+ctrl+s` skip the clipboard. They put the Markdown straight into the
prompt of the agent in the focused pane. Paste leaves it unsent; send submits it.

Both first ask Herdr whether the agent is ready. They refuse, type nothing and keep your
annotations active when:

- the pane has no running agent that Herdr recognises;
- the agent is still launching;
- the agent is waiting at an approval or question prompt.

## Copies and remote servers

Copies made inside the manager also emit OSC 52. Herdr 0.9.0 forwards that, so the copy reaches
the clipboard of the machine you are viewing from, even when the plugin runs on a remote server with
no clipboard tool. `prefix+shift+a` and `prefix+ctrl+a` do not, because those actions run
outside a pane and have no terminal to write to.

## Jump to the source

`Enter` in the manager focuses the pane the annotation came from, then closes the manager. Herdr
focuses an agent pane directly. For any other pane, it focuses the tab that holds it. Herdr
cannot scroll a pane to the annotated text, so the jump stops at the pane.

If the pane has closed, or the annotation has no pane recorded, the manager says so and stays
open.

## Edit a comment

`e` in the manager opens the selected comment in the editor. `Ctrl+S` saves; `Esc` cancels.
Editing changes only the comment. The selected text, where it came from and the order stay the
same.

If another manager saves that comment first, your save is rejected and the draft stays open.
To edit the newer version, press `Esc`, then `r` to reload.
