#There are Ad-Hoc Commands that use to run short term and fast command to perform any action.

- Only Single command can be executed at a time over the command line.

- Ad-hoc commands are commands which can be run individually to perform "Quick Functions"

- Commands that you want to run fast & don't want to write playbook.

- These Ad-hoc commands are not used for configuration management and deployment, because these commands are of one time usage.

- The Ansible Ad-hoc commands uses the /usr/bin/ansible command line tool to automate a single task.

- Used for "small one time" or "quick operational" tasks like copy/creating a file, machine/service start/stop/restart/, whereas Playbooks are preferred for repeatable & maintable Automation.

Drawback: NO IDEMPOTENCY in Ad-hoc commands.
Means: It will repeat the same command/tasks/file, it will run the/execute the same command overwrite any file or folder.

Modules:
 1. Command
 2. Raw 

1. Command Module: $ ansible all -m command -a "xyz"

Examples:
  - $ ansible all -m command -a "uptime"
  - $ ansible all -m command -a "free -m"
  - $ ansbile all -m command -a "touch /etc/httpd/new.conf" -b #-b is added when root/sudo access is required to execute any command.


2. Raw Module: $ ansible all -m command -a "xyz;xyz;xyz"
 It is used when we need to run multiple commands at a time.
 Examples:
 - $ ansible all -m command -a "uptime; free -m; df -hT, lsblk"
   All 4 commands can be executable at a time.


Fun Facts:
 & - run backgroud
 && - and operator
 ; - shows output as seperate.
