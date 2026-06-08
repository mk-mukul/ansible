# ansible

Resource for ansible
- https://youtu.be/EcnqJbxBcM0?si=Je0nB-pmVsHG35nj

Commands
```bash

# ##################################################
# Test the connection to the servers
ansible all -i inventory.ini -m ping
# Run the playbook
ansible-playbook -i inventory.ini simple.yaml
# Run the playbook in check mode (dry run)
ansible-playbook -i inventory.ini site.yml --check
# Run the playbook with diff mode to see changes
ansible-playbook -i inventory.ini site.yml --diff
# Run the playbook with increased verbosity
ansible-playbook -i inventory.ini site.yml -v
# Run the playbook with maximum verbosity
ansible-playbook -i inventory.ini site.yml -vvv
# Display the inventory in a human-readable format
ansible-inventory -i inventory.ini --list
# Display the inventory in a graph format
ansible-inventory -i inventory.ini --graph

# ##################################################
# Run a command on the servers
ansible all -i inventory.ini -a "hostname"
# Run a command to check the uptime of the servers
ansible all -i inventory.ini -a "uptime"
# Gather detailed information about the servers
ansible all -i inventory.ini -m setup

# ##################################################
# Copy a file to the servers
ansible all -i inventory.ini \
  -m copy \
  -a "src=index.html dest=/tmp/index.html"
# Fetch a file from the servers
ansible all -i inventory.ini \
  -m fetch \
  -a "src=/var/log/syslog dest=./logs/"

# ##################################################
# Install Apache on the servers
ansible all -i inventory.ini -b \
  -m apt \
  -a "name=apache2 state=present"
# Install Apache on the servers (CentOS/RHEL)
ansible all -i inventory.ini -b \
  -m yum \
  -a "name=httpd state=present"

# ##################################################
# Start the Apache service on the servers
ansible all -i inventory.ini -b \
  -m service \
  -a "name=apache2 state=stopped"
# Restart the Apache service on the servers
ansible all -i inventory.ini -b \
  -m service \
  -a "name=apache2 state=restarted"
# Enable the Apache service to start on boot
ansible all -i inventory.ini -b \
  -m service \
  -a "name=apache2 enabled=yes"

# ##################################################
# Create a user on the servers
ansible all -i inventory.ini -b \
  -m user \
  -a "name=devops state=present"
# Remove a user from the servers
ansible all -i inventory.ini -b \
  -m user \
  -a "name=devops state=absent"
# Create a directory on the servers
ansible all -i inventory.ini -b \
  -m file \
  -a "path=/opt/demo state=directory"

```