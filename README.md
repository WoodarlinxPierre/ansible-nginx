# Ansible Nginx Web Server

A small project I built to learn the basics of Ansible. One playbook installs Nginx, deploys a web page from a Jinja2 template, and makes sure the service is running.

## What it does
- Installs Nginx with the `apt` module
- Deploys `index.html` from a template using variables and facts (`ansible_hostname`)
- Ensures Nginx is started and enabled at boot
- Restarts Nginx through a handler **only when the page changes**

## Project structure
- `inventory.ini`: hosts to manage
- `site.yml`: main playbook
- `roles/nginx/tasks/main.yml`: install, deploy the web page and start Nginx
- `roles/nginx/handlers/main.yml`: restart Nginx when the page changes
- `roles/nginx/templates/index.html.j2`: Jinja2 template for the web page
- `roles/nginx/defaults/main.yml`: default variables
## How to run
ansible-playbook -i inventory.ini site.yml -K

Tested on Ubuntu (WSL2) with Ansible.

## Results

**First run**: Nginx installed, page deployed, handler triggered
![First run](first-run.png)

**Second run (idempotent)**: nothing to change, `changed=0`, no restart
![Idempotent run](idempotent-run.png)

**After changing the site title**: only the template task changes, handler restarts Nginx
![Change detection](change-detection.png)

**Result in the browser**
![Web page](web-page.png)

## What I learned
- Inventory, plays, tasks and modules (`apt`, `template`, `service`)
- Variables, Jinja2 templates and facts
- Handlers and `notify`
- Idempotence: describing the desired state instead of steps
- Validating with `--syntax-check` and previewing with `--check --diff`
- organizing a playbook 

## Next steps
- Use loops and conditionals (`when`)
- Transform data with Jinja2 filters
- Use tags to run only part of the playbook
- Manage a remote host over SSH
- Store secrets with Ansible Vault
