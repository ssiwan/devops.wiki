# Ansible Vault
To encrypt: ansible-vault encrypt inventories/sandbox/group_vars/filebeat.yml --vault-password-file ~/.ssh/vault.txt

Example to run with vault:
ansible-playbook -i inventories/sandbox/hosts.yml deploy-filebeat.yml --vault-password-file ~/.ssh/vault.txt -vv

Vault reference: https://gist.github.com/tristanfisher/e5a306144a637dc739e7

Ansible vault edit: ansible-vault edit filebeat.yml