# ansible

Ansible Basics - https://docs.rockylinux.org/books/learning_ansible/01-basic

Ansible Documentation — https://docs.ansible.com/projects/ansible/latest/index.html

All modules — https://docs.ansible.com/projects/ansible/2.9/modules/list_of_all_modules.html

Roles — https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html

Tags — https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_tags.html

Using variables — https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html

Working with playbooks — https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks.html

YAML Checker - https://yamlchecker.com/

What are Ansible Roles?

Ansible Roles are a structured way to organize automation tasks for reusability, readability, and maintainability. Roles break down a large playbook into smaller, reusable components with a standard directory structure.

Why Use Roles?

 Organize tasks, handlers, vars, and templates cleanly
 Promote reusability and modularity
 Enable scalable automation for large environments
 Share and use roles via Ansible Galaxy
 Encourage team collaboration and best practices

Standard Role Directory Structure

Here’s the standard layout of an Ansible role:
my_role/
├── defaults/      # Low-priority default variables
│   └── main.yml
├── files/         # Static files to be copied to hosts
│   └── app.conf
├── handlers/      # Handlers to be notified (e.g., restart service)
│   └── main.yml
├── meta/          # Role dependencies and metadata
│   └── main.yml
├── tasks/         # Main list of tasks
│   └── main.yml
├── templates/     # Jinja2 templates
│   └── app.conf.j2
├── vars/          # High-priority variables (not easily overridden)
│   └── main.yml

 Only tasks/main.yml is mandatory. Others are optional and added as needed.

Creating a Role (Command-Line)

ansible-galaxy init my_role

This generates the standard folder structure with placeholders for all components.

Using a Role in Playbook

- name: Apply Apache role to webservers
  hosts: webservers
  become: true
  roles:
    - apache

Or with additional options:
- hosts: all
  roles:
    - { role: apache, tags: ['web', 'install'], when: ansible_os_family == 'RedHat' }



Role Dependencies (meta/main.yml)

Roles can depend on other roles:
dependencies:
  - role: common
  - role: firewall

When apache role is used, Ansible first runs common and firewall.

Example File: tasks/main.yml

- name: Install Apache
  yum:
    name: httpd
    state: present

- name: Start Apache
  service:
    name: httpd
    state: started
    enabled: yes



Calling Handlers from Tasks

- name: Copy Apache config
  copy:
    src: httpd.conf
    dest: /etc/httpd/conf/httpd.conf
  notify: Restart Apache

# handlers/main.yml
- name: Restart Apache
  service:
    name: httpd
    state: restarted



Example: Playbook + Role Structure

project/
├── site.yml
└── roles/
    ├── apache/
    │   ├── tasks/
    │   │   └── main.yml
    │   ├── handlers/
    │   │   └── main.yml
    │   ├── templates/
    │   │   └── httpd.conf.j2
    │   └── meta/
    │       └── main.yml



Using Roles from Ansible Galaxy

Install a role from Galaxy:
ansible-galaxy install geerlingguy.apache

Use it in your playbook:
- hosts: webservers
  roles:
    - geerlingguy.apache

Search roles:
ansible-galaxy search nginx



Roles + Tags Combination

You can tag an entire role for selective execution:
- hosts: all
  roles:
    - { role: apache, tags: ['webserver'] }

Run only that role:
ansible-playbook site.yml --tags "webserver"



Best Practices for Roles

 Keep roles focused on a single component (e.g., nginx, users, firewall)
 Use defaults/ for configurable variables
 Avoid hardcoding values in vars/
 Reuse roles across environments (dev, staging, prod)
 Document your role’s purpose and inputs/outputs in README.md

Visual: Ansible Role Structure

Role: apache
|
├── tasks → What to do (install, configure, start)
├── handlers → Triggered on changes (restart services)
├── templates → Dynamic config files (httpd.conf.j2)
├── files → Static files (index.html)
├── defaults → User-overridable variables
├── vars → Fixed variables
├── meta → Role dependencies



Conclusion

Ansible Roles help you write cleaner, reusable, and modular automation. Whether you're managing 10 servers or 10,000, roles make it easier to scale, maintain, and collaborate on your infrastructure as code.
 Roles = Clean Automation Packages! 

Ansible Roles Official Documentation: Ansible Roles
[10:32 AM]What are Ansible Tags?

Ansible Tags allow you to label specific tasks, plays, or roles in your playbooks so you can run or skip them selectively. This is helpful when you want to avoid running the entire playbook and instead focus on specific parts for testing or efficiency.

Why Use Tags in Ansible?

 Run only selected tasks or roles
 Skip time-consuming or already executed steps
 Test/debug small parts of a playbook
 Improve playbook execution flexibility
 Avoid duplication of playbooks for partial runs

How to Use Tags in Ansible

 Tagging a Task

- name: Install Apache
  yum:
    name: httpd
    state: present
  tags: install

 Tagging Multiple Tasks with Same Tag

- name: Install packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
  tags:
    - packages

 Tagging an Entire Role

- hosts: webservers
  roles:
    - { role: apache, tags: ["web", "install"] }



Running Tagged Tasks Only

Use the --tags option to run specific tagged tasks or roles.
ansible-playbook playbook.yml --tags "install"

You can also run multiple tags:
ansible-playbook playbook.yml --tags "install,restart"



Skipping Tagged Tasks

Use the --skip-tags option to avoid executing specific tags.
ansible-playbook playbook.yml --skip-tags "configure"



List All Available Tags in a Playbook

This helps you see what tags are defined:
ansible-playbook playbook.yml --list-tags



Tag with Conditional Statements

Tags can be used along with when conditions:
- name: Restart Apache if needed
  service:
    name: httpd
    state: restarted
  when: apache_installed
  tags: restart



Example: Using Tags in a Playbook

- hosts: all
  become: true
  tasks:
    - name: Install packages
      yum:
        name: httpd
        state: present
      tags: install

    - name: Copy configuration file
      copy:
        src: httpd.conf
        dest: /etc/httpd/conf/httpd.conf
      tags: configure

    - name: Restart Apache
      service:
        name: httpd
        state: restarted
      tags: restart



Tag Execution Flow

CommandEffect--tags "install"Only runs tasks with install tag--skip-tags "restart"Skips tasks with restart tag--tags "install,restart"Runs both install and restart tasks--list-tagsLists all defined tags in the playbook

Conclusion

Ansible tags are a powerful way to gain fine-grained control over playbook execution. Whether you're testing, deploying in phases, or skipping heavy steps, tags help make your automation faster, smarter, and more flexible.
 Think of tags as checkpoints for task execution in your automation journey.

Ansible Tags Official Documentation: Using Tags in Ansible
[10:32 AM]Ansible Variables: Types, Usage, and Best Practices

What are Ansible Variables?

Ansible variables store dynamic values for use in playbooks, tasks, templates, and roles. They enhance automation by making configurations flexible, reusable, and environment-specific.

1. Types of Ansible Variables

1.1 Playbook Variables

Defined inside a playbook under vars.
- hosts: web_servers
  vars:
    app_name: "MyApp"
  tasks:
    - debug: msg="Application Name is {{ app_name }}"

1.2 Inventory Variables

Defined in inventory.ini.
[web_servers]
server1 ansible_host=192.168.1.10 app_port=8080

1.3 Host Variables (host_vars/)

Defined in host_vars/server1.yml.
app_version: "1.2.3"

1.4 Group Variables (group_vars/)

Defined in group_vars/web_servers.yml.
env: "production"

1.5 Command-Line Variables

Passed using -e.
ansible-playbook site.yml -e "env=staging"

1.6 Prompted Variables

Ask for user input at runtime.
- hosts: all
  vars_prompt:
    - name: "username"
      prompt: "Enter your username"
      private: no
  tasks:
    - debug: msg="Your username is {{ username }}"

1.7 Facts (Gathered Variables)

Collected automatically via setup.
- hosts: all
  tasks:
    - debug: msg="OS Type is {{ ansible_os_family }}"

1.8 Role Variables (Defaults & Vars)

defaults/main.yml (low priority)vars/main.yml (higher priority)1.9 Registered Variables

Stores output of a command.
- hosts: all
  tasks:
    - command: whoami
      register: user_output
    - debug: msg="Current user is {{ user_output.stdout }}"

1.10 Environment Variables

Used to set OS-level variables.
- hosts: all
  tasks:
    - shell: echo $HOME
      environment:
        PATH: "/usr/local/bin:{{ ansible_env.PATH }}"



2. Variable Precedence (Highest to Lowest)

Command-Line Variables (-e "var=value")
Role Variables (vars/main.yml)
Task Variables (vars: inside task)
Play Variables (vars: at play level)
Inventory Variables (group_vars, host_vars)
Facts (gathered via setup)
Role Defaults (defaults/main.yml)

3. Using Variables in Conditions (when)

- hosts: all
  tasks:
    - name: Install Nginx only on Ubuntu
      apt:
        name: nginx
        state: present
      when: ansible_os_family == "Debian"



4. Using Variables in Loops (with_items)

- hosts: all
  tasks:
    - name: Create multiple users
      user:
        name: "{{ item }}"
        state: present
      with_items:
        - user1
        - user2
        - user3



5. Jinja2 Filters for Variables

Convert to lowercase → {{ app_name | lower }}
Convert to uppercase → {{ app_name | upper }}
Set a default value → {{ db_host | default('localhost') }}
Join list elements → {{ my_list | join(',') }}
Replace string → {{ app_name | replace('v1', 'v2') }}Example:
- hosts: all
  vars:
    app_name: "MyApplication"
  tasks:
    - debug:
        msg: "Application Name (Uppercase): {{ app_name | upper }}"



6. Encrypting Variables Using Ansible Vault

Encrypt sensitive values like API keys.
ansible-vault encrypt_string 'SuperSecret123' --name 'db_password'

Example output in YAML:
db_password: !vault |
      $ANSIBLE_VAULT;1.1;AES256
      6138373462393139656562303037636433306262...



7. Debugging Variables (debug & ansible-playbook --check)

Check variable values using debug.
- hosts: all
  tasks:
    - debug: msg="Server IP: {{ ansible_default_ipv4.address }}"

Test execution without changes:
ansible-playbook site.yml --check



8. Using Variables in Templates (.j2 Jinja2 Templates)

Dynamic configuration files using Jinja2.
Template (config.j2):
server {
    listen 80;
    server_name {{ domain_name }};
    root {{ document_root }};
}

Playbook using template:
- hosts: web_servers
  vars:
    domain_name: "example.com"
    document_root: "/var/www/html"
  tasks:
    - name: Deploy Nginx configuration
      template:
        src: config.j2
        dest: /etc/nginx/sites-enabled/default



9. Using set_fact for Dynamic Variables

- hosts: all
  tasks:
    - name: Calculate total memory in MB
      set_fact:
        total_memory_mb: "{{ ansible_memtotal_mb }}"
    - debug:
        msg: "Total memory: {{ total_memory_mb }} MB"



10. Avoiding Common Mistakes with Variables

 Using Undefined Variables Without Defaults
- hosts: all
  tasks:
    - debug: msg="Database: {{ db_host }}"  # ❌ Error if db_host is undefined

 Use default() to prevent errors:
- hosts: all
  tasks:
    - debug: msg="Database: {{ db_host | default('localhost') }}"

 Forgetting to Enclose Variables in Quotes
vars:
  app_version: 2.0  # ❌ Wrong (interpreted as a float)

 Correct Approach:
vars:
  app_version: "2.0"  # ✅ String format

 Incorrect Indentation in YAML
vars:
app_name: "MyApp"  # ❌ Missing indentation

 Correct YAML Formatting:
vars:
  app_name: "MyApp"



Conclusion

Ansible variables are essential for dynamic automation. Using Jinja2 filters, Ansible Vault, and structured variables improves flexibility and security. Follow best practices for naming, precedence, and debugging to ensure reliable automation. 

Official Documentation

For the latest and most detailed information, refer to the Ansible Variables Official Documentation: Ansible Variables - Official Docs
[10:35 AM]-vvvv (Verbose Mode)

The -vvvv flag increases the verbosity level to maximum, showing detailed debugging information, including SSH communication details. Ansible supports different levels of verbosity to debug issues.
-v → Basic output-vv → More details-vvv → Debugging details-vvvv → Maximum verbosity (useful for troubleshooting SSH and execution details) Example:ansible-playbook site.yml -vvvv
ansible all -m ping -vvvv

More Info: https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_debugger.html
