# WordPress Ansible Role

## Description
This Ansible role automates the installation and configuration of a full LAMP stack and WordPress.  
It installs and configures:

- Apache Web Server  
- MariaDB Database Server  
- PHP and required extensions  
- WordPress files and configuration  

All tasks are automated and idempotent using proper Ansible role structure.

---

## Requirements
- Ubuntu 20.04+ (target node)  
- Ansible 2.9+ (controller machine)  
- SSH access from controller to node  
- Sudo privileges on target node  

--- 

## Role Structure

```text
roles/wordpress/
├── defaults/
│   └── main.yml
├── handlers/
│   └── main.yml
├── meta/
│   └── main.yml
├── tasks/
│   ├── apache.yml
│   ├── mariadb.yml
│   ├── wordpress.yml
│   └── main.yml
├── templates/
│   ├── apache-wordpress.conf.j2
│   └── wp-config.php.j2
├── vars/
│   └── main.yml
└── README.md

---

## Role Variables

| Variable        | Default Value      | Description                          |
|-----------------|-----------------|--------------------------------------|
| `wp_db_name`    | `wordpress`      | Name of the WordPress database        |
| `wp_db_user`    | `wpuser`         | Database user for WordPress           |
| `wp_db_password`| `strongpassword` | Password for the WordPress DB user    |
| `wp_db_host`    | `localhost`      | Database host                         |

> **Note:** Replace defaults with secure values for production.

---

## Usage

Example playbook (`site.yml`):

```yaml
- name: Deploy WordPress
  hosts: wordpress
  become: yes

  roles:
    - wordpress

---

- ansible-playbook -i inventory site.yml