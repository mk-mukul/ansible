# ansible

Resource for ansible
- https://youtu.be/EcnqJbxBcM0?si=Je0nB-pmVsHG35nj

Commands
```bash
# Test the connection to the servers
ansible all -i inventory.ini -m ping
# Run the playbook
ansible-playbook -i inventory.ini simple.yaml
```