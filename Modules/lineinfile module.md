ansible.builtin.lineinfile is a built-in Ansible module used to add, replace, or remove single lines in a text file idempotently. Check the ansible.builtin.lineinfile module documentation for full parameter details.

Common Parameters

• path (required): Target file path on the remote host.
• line: The exact line text to ensure is present (appended to the end of the file by default).
• regexp: Regular expression used to find an existing line to replace.
• search_string: Literal string match alternative when you want to avoid regex escaping.
• state: present (default) or absent (removes matching lines).
• insertafter / insertbefore: Controls placement using a regex pattern, line number, EOF, or BOF (Beginning Of File).
• create: Set to true to create the file if it does not exist.
• validate: Command to verify the file before applying changes (e.g., checking config syntax)


When to Use Something Else

• Multiple lines or whole files: Use ansible.builtin.template or ansible.builtin.copy when managing full configuration files.
• Multi-line blocks: Use ansible.builtin.blockinfile for blocks wrapped in markers.
• Replacing multiple occurrences: Use ansible.builtin.replace when changing several matching lines across a file.