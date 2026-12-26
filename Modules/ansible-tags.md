Ansible tags are labels attached to tasks, blocks, roles, or plays that let you selectively run or skip specific parts of a playbook. 

According to the Ansible Community Documentation, they save execution time on large playbooks when you only need to apply configuration changes, install packages, or run debugging steps.

You can assign one or multiple tags at different levels of your playbook:

Running and Skipping Tags via CLI

Use the --tags (-t) or --skip-tags flags with ansible-playbook to control execution at runtime.
• Run specific tags. Execute only tasks matching the listed tags (ansible-playbook site.yml --tags "nginx,config").
• Skip specific tags. Run everything except tasks matching the listed tags (ansible-playbook site.yml --skip-tags "packages"). (Note: --skip-tags always overrides --tags if a task has both).
• List available tags. Preview all tags in a playbook without executing anything (ansible-playbook site.yml --list-tags).
• Preview targeted tasks. Check which tasks will run for a given tag selection (ansible-playbook site.yml --tags "config" --list-tasks).


Special Built-in Tags

Ansible reserves five special tag keywords for controlling execution behavior:

Keyword : Behavior
always - Runs the task regardless of which --tags are passed, unless explicitly excluded with --skip-tags always.
never -	Prevents the task from running unless explicitly requested (e.g., --tags debug or --tags all,never).
tagged - Runs all tasks that have at least one explicit tag defined (--tags tagged).
untagged -	Runs only tasks that do not have any tags assigned (--tags untagged).
all	Default behavior; runs every task in the playbook except those marked never.
