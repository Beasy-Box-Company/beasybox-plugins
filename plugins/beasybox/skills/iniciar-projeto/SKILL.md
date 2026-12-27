---
name: iniciar-projeto
description: Starts a Beasybox project end to end — picks or registers the client, picks or builds the playbook, asks when the project starts or ends and applies the playbook to the client, creating the project and its tasks. Use when the consultant asks to start, open or set up a project or an engagement for a client.
---

# Start a project in Beasybox

In Beasybox, a **project** belongs to a client and is created from a **playbook** (in tool names and
fields it is still called `deliverable`). Each playbook stage becomes a task, with dates counted from the day the project starts or backwards from the day it ends. This script joins
the three pieces. Nothing is saved without the consultant's yes.

Answer in the user's language: their Beasybox profile language when known, otherwise the
language they write in.

## When to use

- The consultant asked to start, open or set up a project or an engagement.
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
3. **The date.** Ask the consultant for ONE date: the day the project **starts** (`comeca_em`) or
   the day it **ends** (`due_date`). The date is **always** theirs: do not suggest a computed one,
   do not use today plus the cycle, do not make one up. If they say "three weeks from now",
   convert it to `YYYY-MM-DD` and confirm the date with them. Never send both. In a workspace without the new schedule, `comeca_em` is turned into the end date the playbook gives from that start (calendar days) and the response shows the end: tell the consultant that date.
4. **The name.** Propose `<playbook> · <client>` and let the consultant change it.
5. **Show the project and wait for the yes.**
   - Show the client, the playbook, the start or end date and the name.
   - Show the list of tasks that will be created: one per stage, each with its approximate period
     within the cycle.
   - If the playbook cycle does not fit before the end date (for example, a 30-day cycle and an
     end date 10 days away), warn them: the first tasks will be created with dates in the past.
     Starting from a start date there is no such problem: the end is what the cycle gives.
6. **With the yes, apply.** Call `beasybox_apply_playbook` with `client_id`, `playbook_id`,
   `comeca_em` or `due_date` (one of them) and `name`. Each call creates a new project: do not
   repeat it.
7. **Hand over and offer the next step.**
   - Give the consultant the project's `url` and the list of tasks with their dates.
   - Read `proposta_da_ia` in the response and say what happened:
     - `true`: the project is a **proposal**. The client does not see it, and only the consultant
       confirms it on screen, with "Confirmar cronograma", and then publishes it.
     - `false` (a workspace without the new schedule): the project and its tasks were created as
       always, and the tasks wait for the consultant's confirmation on the project page. There is
       no "Confirmar cronograma" and no publishing there; do not mention them.
   - To link tasks of the project afterwards, use `beasybox_add_dependency` and
     `beasybox_remove_dependency`.
   - To start the work, offer the `executar-tarefa` script on the first task, with its
     `task_id`.
