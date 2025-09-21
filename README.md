---
- name: Patch and update web server
  hosts: all
  become: yes  # This means "use sudo"
  
  tasks:
    - name: Update apt package cache (for Ubuntu/Debian)
      apt:
        update_cache: yes
      when: ansible_os_family == "Debian"

    - name: Update all packages to the latest version (Ubuntu/Debian)
      apt:
        upgrade: dist
        autoremove: yes
        autoclean: yes
      when: ansible_os_family == "Debian"

    - name: Update all packages (RedHat/CentOS/Amazon Linux)
      yum:
        name: '*'
        state: latest
      when: ansible_os_family == "RedHat"

    - name: Check if a reboot is required (Ubuntu/Debian)
      stat:
        path: /var/run/reboot-required
      register: reboot_required_file
      when: ansible_os_family == "Debian"

    - name: Reboot server if required (wait for 2 minutes for it to come back)
      reboot:
        msg: "Server patching complete. Rebooting..."
        connect_timeout: 5
        reboot_timeout: 300
        pre_reboot_delay: 0
        post_reboot_delay: 30
        test_command: uptime
      when: 
        - reboot_required_file.stat.exists | default(false)
        - ansible_os_family == "Debian"
       
    - name: Server patching completed
      debug:
        msg: "Server has been successfully patched and is up to date!"
