# Back-up_And_Restore_File_On_A_Linux-Server_Using_Ansible

## Introduction

Data backup and restoration are crucial for maintaining data integrity and business continuity. Using Ansible, we can automate these processes across multiple Linux servers — ensuring consistency, reliability, and reduced manual effort.

This guide walks you through installing and configuring Ansible, setting up your inventory, and writing playbooks for backup and restore operations.

## Task 1: Install and Configure Ansible
- Step 1.1: Install Ansible

On your control node (the machine where you run Ansible):
sudo apt update && sudo apt install ansible -y 

- Step 1.2: Verify Installation
ansible --version

You should see output showing the installed version and configuration paths.

## Task 2: Set Up the Ansible Inventory File

Create an inventory file that lists your target Linux servers.
sudo nano /etc/ansible/hosts

- Add your managed nodes under a group called linux_servers:
"[linux_servers]
server1 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
server2 ansible_host=192.168.1.11 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa"

- Test the Connection
ansible linux_servers -m ping

If configured properly, you’ll get "pong" responses.

## Task 3: Create an Ansible Playbook to Back Up Files

Create a playbook file named backup_files.yml:
"---
- name: Backup files on the server
  hosts: linux_servers
  become: yes
  tasks:
    - name: Create backup directory
      file:
        path: /backup
        state: directory
        mode: '0755'

    - name: Copy files to backup directory
      copy:
        src: /path/to/files
        dest: /backup/
        remote_src: yes"

Replace /path/to/files with the actual directory you want to back up (e.g., /etc, /var/www/html, etc.)

- Run the Backup Playbook
ansible-playbook backup_files.yml

This will:

Create /backup if it doesn’t exist.

Copy files from /path/to/files into /backup.

## Task 4: Create an Ansible Playbook to Restore Files

Create a second playbook named restore_files.yml:
"---
- name: Restore files from backup
  hosts: linux_servers
  become: yes
  tasks:
    - name: Copy files back to original location
      copy:
        src: /backup/
        dest: /path/to/files
        remote_src: yes"

- Run the Restore Playbook
ansible-playbook restore_files.yml

This will restore your files from /backup to the original directory.

## Task 5: Test the Backup and Restore Functionality
Step 5.1: Create a Test File

On your target server:

echo "This is a test file" | sudo tee /path/to/files/testfile.txt

- Step 5.2: Run Backup Playbook
ansible-playbook backup_files.yml

- Verify:
ls /backup/

You should see testfile.txt copied there.

- Step 5.3: Simulate Data Loss

Delete the original file:
sudo rm /path/to/files/testfile.txt

- Step 5.4: Run Restore Playbook
ansible-playbook restore_files.yml

- Verify:
cat /path/to/files/testfile.txt

It should show the original content.

## Summary
Task	Description	Command/Playbook
1	Install Ansible	sudo apt install ansible -y
2	Configure Inventory	/etc/ansible/hosts
3	Backup Files	backup_files.yml
4	Restore Files	restore_files.yml
5	Test Functionality	ansible-playbook backup_files.yml and restore_files.yml