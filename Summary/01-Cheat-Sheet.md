# Ansible Advanced – Cheat Sheet

## 1. Ansible Basics

* Automation tool for configuration management, provisioning, orchestration, and deployment

```bash
ansible --version                # Show Ansible version
ansible-doc -l                   # List all modules
ansible-config dump              # Show configuration
ansible all -m ping              # Test connectivity
ansible localhost -m setup       # Gather system facts
```

---

## 2. Inventory Management

### Static Inventory

```ini
[web]
server1 ansible_host=192.168.1.10
server2 ansible_host=192.168.1.11

[db]
db1 ansible_host=192.168.1.20
```

### Inventory Commands

```bash
ansible-inventory --list         # Show inventory
ansible-inventory --graph        # Graph inventory structure
ansible all --list-hosts         # List target hosts
```

---

## 3. Ad-Hoc Commands

```bash
ansible all -m ping              # Ping all hosts
ansible web -m shell -a "uptime"  # Run shell command
ansible all -m copy -a "src=file.txt dest=/tmp/"  # Copy file
ansible all -m yum -a "name=httpd state=present"  # Install package
ansible all -b -m service -a "name=httpd state=started"  # Start service
```

---

## 4. Playbook Management

```bash
ansible-playbook site.yml        # Run playbook
ansible-playbook site.yml --check  # Dry run
ansible-playbook site.yml --diff   # Show changes
ansible-playbook site.yml --syntax-check  # Validate syntax
ansible-playbook site.yml -l web   # Limit hosts
ansible-playbook site.yml --tags install  # Run specific tags
```

### Sample Playbook

```yaml
---
- hosts: web
  become: yes

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
```

---

## 5. Variables Management

### Variable Definition

```yaml
app_name: nginx
app_port: 80
```

### Variable Commands

```bash
ansible-playbook site.yml -e "env=prod"  # Extra variables
ansible all -m debug -a "var=hostvars"   # Show variables
```

---

## 6. Facts & Debugging

```bash
ansible all -m setup             # Gather facts
ansible all -m debug -a "msg=Hello"  # Print debug message
ansible all -m debug -a "var=ansible_hostname"  # Show hostname
```

---

## 7. Roles Management

```bash
ansible-galaxy init webrole      # Create role structure
ansible-galaxy install geerlingguy.nginx  # Install role
ansible-galaxy list              # List installed roles
```

### Role Structure

```text
roles/
└── webrole/
    ├── tasks/
    ├── handlers/
    ├── templates/
    ├── files/
    ├── vars/
    ├── defaults/
    └── meta/
```

---

## 8. Templates & Jinja2

### Jinja2 Template Example

```jinja2
server_name={{ inventory_hostname }}
listen={{ app_port }}
```

### Template Command

```yaml
- name: Deploy config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
```

---

## 9. File & Copy Modules

```yaml
- name: Copy file
  copy:
    src: file.txt
    dest: /tmp/file.txt

- name: Create file
  file:
    path: /tmp/demo.txt
    state: touch
```

---

## 10. Package & Service Modules

### Package Installation

```yaml
- name: Install package
  apt:
    name: nginx
    state: present
```

### Service Management

```yaml
- name: Start service
  service:
    name: nginx
    state: started
    enabled: yes
```

---

## 11. Handlers

### Handler Example

```yaml
handlers:
  - name: restart nginx
    service:
      name: nginx
      state: restarted
```

### Notify Example

```yaml
notify:
  - restart nginx
```

---

## 12. Loops & Conditions

### Loop Example

```yaml
- name: Install packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - git
    - curl
```

### Condition Example

```yaml
when: ansible_os_family == "Debian"
```

---

## 13. Vault Management

```bash
ansible-vault create secrets.yml  # Create encrypted file
ansible-vault edit secrets.yml    # Edit vault
ansible-vault view secrets.yml    # View vault
ansible-vault encrypt secrets.yml # Encrypt file
ansible-vault decrypt secrets.yml # Decrypt file
```

---

## 14. Tags Management

```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
  tags:
    - install
```

### Tag Commands

```bash
ansible-playbook site.yml --tags install  # Run specific tag
ansible-playbook site.yml --skip-tags db  # Skip tags
```

---

## 15. Troubleshooting Commands

```bash
ansible-playbook site.yml -vvv   # Verbose logs
ansible all -m ping              # Connectivity test
ansible-config dump              # Show config
ansible-playbook site.yml --syntax-check  # Syntax validation
```

---

## 16. Dynamic Inventory

```bash
ansible-inventory -i aws_ec2.yml --graph  # AWS dynamic inventory
```

### Sample AWS Dynamic Inventory

```yaml
plugin: aws_ec2
regions:
  - ap-south-1
```

---

## 17. Daily Must-Have Commands

```bash
ansible all -m ping              # Connectivity check
ansible-playbook site.yml        # Run playbook
ansible-playbook site.yml --check  # Dry run
ansible-doc -l                   # List modules
ansible-inventory --graph        # Inventory structure
ansible-vault view secrets.yml   # View secrets
```

---

## 18. Ansible Architecture

```text
User → Ansible CLI
Ansible CLI → Inventory
Ansible CLI → Playbooks
Playbooks → Modules
Modules → Managed Nodes
Managed Nodes → SSH Connection
Roles → Reusable Automation Components
Vault → Encrypted Secrets
```

---

### Tip

Mastering Ansible enables agentless automation, configuration management, and infrastructure orchestration at scale.
