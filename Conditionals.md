[Link](https://docs.ansible.com/ansible/latest/user_guide/playbooks_conditionals.html)

```
- name: Configure SELinux to start mysql on any port
  ansible.posix.seboolean:
    name: mysql_connect_any
    state: true
    persistent: yes
  when: ansible_selinux.status == "enabled"
  # all variables can be used directly in conditionals without double curly braces
```  


```
- name: Shut down CentOS 6 and Debian 7 systems
  ansible.builtin.command: /sbin/shutdown -t now
  when: (ansible_facts['distribution'] == "CentOS" and ansible_facts['distribution_major_version'] == "6") or
        (ansible_facts['distribution'] == "Debian" and ansible_facts['distribution_major_version'] == "7")
```  
  
```
tasks:

  - name: Register a variable
    ansible.builtin.shell: cat /etc/motd
    register: motd_contents

  - name: Use the variable in conditional statement
    ansible.builtin.shell: echo "motd contains the word hi"
    when: motd_contents.stdout.find('hi') != -1
```  

```
tasks:
  - name: Run the command if "foo" is defined
    ansible.builtin.shell: echo "I've got '{{ foo }}' and am not afraid to use it!"
    when: foo is defined

  - name: Fail if "bar" is undefined
    ansible.builtin.fail: msg="Bailing out. This play requires 'bar'"
    when: bar is undefined
```
