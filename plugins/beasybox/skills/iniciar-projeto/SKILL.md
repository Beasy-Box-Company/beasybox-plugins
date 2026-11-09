---
name: iniciar-projeto
description: Starts a Beasybox project end to end — picks or registers the client, picks or builds the playbook, asks for the deadline and applies the playbook to the client, creating the deliverable and its tasks. Use when the consultant asks to start, open or set up a project, an engagement or a deliverable for a client.
---

# Start a project in Beasybox

In Beasybox, a project is a **deliverable** for a client, created from a **playbook**. Each
playbook stage becomes a task, with dates counted backwards from the deadline. This script joins
the three pieces. Nothing is saved without the consultant's yes.

Answer in the user's language: their Beasybox profile language when known, otherwise the
language they write in.

## When to use

- The consultant asked to start, open or set up a project, an engagement or a deliverable.
- They just registered a client and want to get the work going.

## Script

1. **The client.** Call `beasybox_list_clients`.
   - If the client is there, confirm which one by name and CNPJ.
   - If not, follow the `criar-cliente` script and come back here with the `client_id`.
2. **The playbook.** Call `beasybox_list_playbooks` and suggest the ones that match what the
   consultant described. For each, show the area, the cycle in days and the number of stages.
   - If they want to see the stages, call `beasybox_get_playbook`.
   - If none fits, follow the `criar-playbook` script and come back here with the `playbook_id`.
   - Beasybox's own playbooks (`origem: base`) can be applied normally. They just can't be
     edited from here.
3. **The deadline.** Ask the consultant for the delivery date. The date is **always** theirs: do
   not suggest a computed one, do not use today plus the cycle, do not make one up. If they say
   "three weeks from now", convert it to `YYYY-MM-DD` and confirm the date with them.
4. **The name.** Propose `<playbook> · <client>` and let the consultant change it.
5. **Show the deliverable and wait for the yes.**
   - Show the client, the playbook, the deadline and the name.
   - Show the list of tasks that will be created: one per stage, each with its approximate period
     within the cycle.
   - If the playbook cycle does not fit before the deadline (for example, a 30-day cycle and a
     deadline 10 days away), warn them: the first tasks will be created with dates in the past.
6. **With the yes, apply.** Call `beasybox_apply_playbook` with `client_id`, `playbook_id`,
   `due_date` and `name`. Each call creates a new deliverable: do not repeat it.
7. **Hand over and offer the next step.**
   - Give the consultant the deliverable's `url` and the list of tasks with their dates.
   - The tasks are created as a proposal: the consultant confirms them on screen.
   - To start the work, offer the `executar-tarefa` script on the first task, with its
     `task_id`.
