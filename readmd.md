# Ansible Role Project

## Overview
This project automates Linux server provisioning using Ansible Roles.

## Features
- User creation and group management
- Nginx installation and service management
- Directory creation using variables
- File creation using copy module
- Copy existing files
- Generate configuration files using Jinja2 templates
- Service restart using handlers

## Roles
- users
- nginx
- app

## Run

```bash
ansible-playbook -i inventory site.yml -K
