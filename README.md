# ansible-role-ezzat

Ansible role that deploys the `quiz-ansible` Node.js application from GitLab on containerized Debian/Ubuntu and RedHat/Rocky Linux hosts.

## Requirements

- Target hosts must be reachable by Ansible.
- Target hosts need package repositories available for `apt` or `dnf`.
- The role installs Node.js from NodeSource and uses `git`, `npm`, and `serve`.

## Supported Platforms

- Debian
- Ubuntu
- RedHat compatible systems
- Rocky Linux

## Role Variables

Default variables are defined in `defaults/main.yml`.

```yaml
quiz_repo_url: https://gitlab.com/ftutorials-labs/quiz-ansible.git
quiz_install_dir: /opt/quiz-ansible
quiz_nodesource_rpm_url: https://rpm.nodesource.com/setup_23.x
quiz_nodesource_deb_url: https://deb.nodesource.com/setup_23.x
quiz_nodesource_script: /tmp/setup_nodejs.sh
quiz_port: 3000
quiz_log_file: /tmp/quiz-ansible.log
```

## Example Playbook

```yaml
---
- name: Deploy quiz-ansible
  hosts: all
  become: true

  roles:
    - ansible-role-ezzat
```

## Verification

After running the role, verify the application:

```bash
ansible all -m command -a "node -v"
ansible all -m command -a "npm -v"
ansible all -m command -a "ls -l /opt/quiz-ansible/dist"
ansible all -m shell -a "ss -lnt"
ansible all -m shell -a "curl http://127.0.0.1:3000"
```

## License

MIT

## Author

Ezzat
