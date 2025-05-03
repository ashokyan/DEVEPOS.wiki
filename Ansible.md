
````

# # **1. Install a Package (e.g., Apache)**
  - name: Install Apache web server
  hosts: webservers
  become: yes
  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present


**# 2. Start and Enable a Service**
- name: Ensure Apache is running and enabled
  hosts: webservers
  become: yes
  tasks:
    - name: Start and enable Apache service
      service:
        name: apache2
        state: started
        enabled: yes

# 3. Create a User

- name: Create a new user
  hosts: all
  become: yes
  tasks:
    - name: Add a new user
      user:
        name: devuser
        state: present
        groups: sudo


# 4. Copy a File to Remote Hosts

- name: Copy index.html to webservers
  hosts: webservers
  become: yes
  tasks:
    - name: Copy the index file
      copy:
        src: ./index.html
        dest: /var/www/html/index.html
        mode: '0644'


# 5. Run Shell Commands

- name: Run a custom shell command
  hosts: all
  become: yes
  tasks:
    - name: Print uptime
      shell: uptime



### -----COMMON BASIC MODULES------

1.apt/yum/dnf    --for installing the packages

- name: Install nginx
  apt:
    name: nginx
    state: present


2.user    ---manage user accounts.

- name: Create a user called 'ansible'
  user:
    name: ansible
    state: present
    groups: sudo


3.copy   --for copying the files

- name: Copy a file to the remote server
  copy:
    src: /path/on/control/index.html
    dest: /var/www/html/index.html


4.fetch    ---Copy files from remote hosts to the control node.

- name: Fetch a log file
  fetch:
    src: /var/log/syslog
    dest: ./logs/
    flat: yes


5.service   ---managing the services(statrt,stop,restart,enable)

- name: Start and enable nginx
  service:
    name: nginx
    state: started
    enabled: yes



6. command and shell
Purpose: Run arbitrary commands. Use command for simple commands, shell when using pipes, redirection, etc.

- name: Print disk usage
  shell: df -h

7.file    --Set file properties like permissions, ownership, and state

- name: Ensure a directory exists
  file:
    path: /opt/myapp
    state: directory
    owner: root
    group: root
    mode: '0755'

8.template
Purpose: Copy a file using Jinja2 template variables.

- name: Copy nginx config using template
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf


````





