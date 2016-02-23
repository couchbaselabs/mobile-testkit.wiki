```
$ export ANSIBLE_CONFIG="/path/to/sync-gateway-testcluster/provision/ansible/playbooks/ansible.cfg"
$ ansible sync_gateways -u centos -i provisioning_config -m command -a 'ls -al /tmp'
```