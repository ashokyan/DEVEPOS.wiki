## # Playbook Example: Install Apache on Ubuntu

   ---
- name: Install Apache Web Server
  hosts: web_servers  # Target group of servers (defined in inventory file)
  become: yes         # Run tasks with sudo privileges

  tasks:
    - name: Update package cache
      apt:
        update_cache: yes

    - name: Install Apache
      apt:
        name: apache2
        state: present

    - name: Start Apache Service
      service:
        name: apache2
        state: started
        enabled: yes  # Ensures Apache starts on boot

    - name: Deploy a simple HTML file
      copy:
        content: "<h1>Welcome to Ansible Automated Web Server</h1>"
        dest: /var/www/html/index.html


# Steps to Run This Playbook:
  sudo apt update && sudo apt install ansible -y

# Define Inventory File 

[web_servers]
192.168.1.100  ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

# Run the Playbook:

ansible-playbook -i hosts apache-install.yml


