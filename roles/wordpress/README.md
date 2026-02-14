# WordPress Role

## Description
This role installs and configures Apache, MariaDB, PHP, and WordPress.

## Requirements
- Ubuntu 20.04+
- Ansible 2.9+
- SSH access to target host

## Variables
- wp_db_name
- wp_db_user
- wp_db_password
- wp_db_host

## Usage

ansible-playbook -i inventory site.yml
