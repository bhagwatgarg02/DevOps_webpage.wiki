Getting Started
What is Ansible?
Ansible is an open-source automation tool that simplifies configuration management, application deployment, and task automation. It uses a declarative language (YAML) to describe system configurations and automate complex tasks without the need for agents on remote systems.

Installation
To get started with Ansible, you'll need to install it on the machine from which you plan to run your Ansible commands.

Linux
sudo apt update
sudo apt install ansible

macOS
brew install ansible

Windows
On Windows, Ansible can be installed using the Windows Subsystem for Linux (WSL) or by using tools like Cygwin.

Ansible Configuration
Ansible uses a configuration file (ansible.cfg) to customize its behavior. The default configuration file is located at /etc/ansible/ansible.cfg. You can create your own configuration file or modify the existing one.

# ansible.cfg

[defaults]
inventory = /path/to/your/inventory
remote_user = your_remote_user

Inventory
Ansible uses an inventory file to define the hosts on which it will run tasks. The default inventory file is located at /etc/ansible/hosts. You can create a custom inventory file and specify it using the -i option.

# inventory.ini

[web_servers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[db_servers]
db1 ansible_host=192.168.1.20

Advanced Usage
Playbooks
Playbooks are Ansible's configuration, deployment, and orchestration language. They allow you to define a set of tasks to be executed on specified hosts.

# playbook.yaml

---
- name: Install and start Nginx
  hosts: web_servers
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
Roles
Roles provide a way to organize and structure Ansible projects. A role is essentially a collection of playbooks, variables, and tasks that can be reused across different projects.

Variables
Variables in Ansible allow you to reuse values throughout your playbooks. They can be defined at various levels, including in playbooks, roles, or inventory files.

# playbook_with_variables.yaml

---
- name: Use Variables
  hosts: web_servers
  become: true

  vars:
    nginx_port: 80

  tasks:
    - name: Install and configure Nginx
      apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started

    - name: Open port {{ nginx_port }} in firewall
      ufw:
        rule: allow
        port: "{{ nginx_port }}"
Examples
Example 1: Basic Command
Run a simple Ad-Hoc command to check if hosts are reachable:
ansible all -m ping
Example 2: Install Packages
Install packages on remote hosts using Ansible:
ansible web_servers -m apt -a "name=nginx state=present" --become
Example 3: Run a Playbook
Run a playbook to configure Nginx on web servers:
ansible-playbook -i inventory.ini playbook.yaml

These examples provide a starting point for working with Ansible. For more in-depth information, refer to the [official Ansible documentation](https://docs.ansible.com/).


ansible all -m ping


