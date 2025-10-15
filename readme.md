## Ansible Hands-On | Step by Step for Beginners

Based on this video - [https://youtu.be/Ops94dNqZ-0](https://youtu.be/Ops94dNqZ-0)

To set up vagrant and centos/7 use this - [https://www.youtube.com/watch?v=7DLfOGt8YvA&t=1304s](https://www.youtube.com/watch?v=7DLfOGt8YvA&t=1304s)

* How to setup Ansible Controller machine
* How to setup Ansible Host machines
* Making connection between Controller and Hosts
* Adding host and playbook file on Controller
* Run Playbook to configure Host Machines

We will need Linux machines for this DEMO  
You can use any Linux machines or setup using any cloud platforms like AWS  
In this Demo I am going to use Vagrant to create Linux Virtual Machines  
In any case the process and steps will remain same  

#### Reference:
- [Create Free Linux on AWS and connect from Windows and Mac OS](https://youtu.be/6bb-OqbI8-E)
- [Vagrant Beginner Playlist](https://www.youtube.com/playlist?list=PLhW3qG5bs-L9S272lwi9encQOL9nMOnRa)
- [Vagrant VM Boxes](https://app.vagrantup.com/centos/boxes/7)

---

### Part A - Ansible Controller Machine Setup

**Step 1:** Install VirtualBox and Vagrant on your local machine.

**Step 2:** Open a terminal and navigate to the directory where you want to set up your Ansible project.

**Step 3:** Create a new directory for your Ansible controller VM by running:
```bash
mkdir ansible-controller
```

**Step 4:** Navigate to the directory and create a new file called `Vagrantfile` by running:
```bash
vagrant init centos/7
```

**Step 5:** Edit the `Vagrantfile` and add the following lines to the end of the file to provision Ansible on the VM:

```ruby
config.vm.provision "shell", inline: <<-SHELL
sudo yum install epel-release -y
sudo yum install ansible -y
SHELL

Vagrant.configure("2") do |config|
  config.vm.define "ansible-controller" do |controller|
    controller.vm.hostname = "controller"
  end
  config.vm.box = "centos/7"
  config.vm.provision "shell", inline: <<-SHELL
    sudo yum install epel-release -y
    sudo yum install ansible -y
  SHELL
end
```

**Step 6:** Validate and start the VM:
```bash
vagrant validate
vagrant up
```

**Step 7:** Once the VM is up and running, connect to it:
```bash
vagrant ssh
```

Check Ansible installation:
```bash
ansible --version
```

**Step 8:** Create a new directory for your Ansible project:
```bash
mkdir ansible-project
```

**Step 9:** Navigate to the `ansible-project` directory and create a new file called `hosts`:
```bash
touch hosts
```

**Step 10:** Create a new file called `playbook.yml`.  
As of now, both files are empty. We’ll configure them later.

---

### Part B - Ansible Host Machines Setup

**Step 1:** Navigate to your Ansible project folder.  
**Step 2:** Create a directory for your host machines:
```bash
mkdir host-machines
```

**Step 3:** Navigate to that directory and create a new `Vagrantfile`:
```bash
vagrant init centos/7
```

**Step 4:** Edit the file and modify the configuration to set up two Vagrant machines:
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "centos/7"

  config.vm.define "web" do |web|
    web.vm.hostname = "web"
    web.vm.network "private_network", ip: "192.168.33.10"
  end

  config.vm.define "db" do |db|
    db.vm.hostname = "db"
    db.vm.network "private_network", ip: "192.168.33.11"
  end

  config.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true
  config.vm.usable_port_range = (8000..9000)
end
```

**Step 6:** Validate and start the VMs:
```bash
vagrant validate
vagrant up
```

**Step 7:** Check their status:
```bash
vagrant status
```

Connect to each:
```bash
vagrant ssh web
vagrant ssh db
```

---

### Part C - Making Connection Between Controller and Host Machines

**Step 1:** Ensure all machines are up.  
**Step 2:** Check IPs using:
```bash
ip addr
```

**Step 3:** On Controller, generate SSH keys:
```bash
ssh-keygen
```

**Step 4:** Go to:
```bash
cd ~/.ssh
```

**Step 5:** Copy the public key to hosts:
```bash
ssh-copy-id vagrant@192.168.33.10
ssh-copy-id vagrant@192.168.33.11
```

**Step 6:** Test SSH connection:
```bash
ssh vagrant@192.168.33.10
ssh vagrant@192.168.33.11
```

---

### Part D - Adding Hosts and Playbook File on Controller

**Step 1:** SSH into Controller:
```bash
vagrant ssh <machine name>
```

**Step 2:** Edit the `hosts` file:
```ini
[webservers]
192.168.33.10

[dbservers]
192.168.33.11
```

**Step 3:** Test Ansible connection:
```bash
ansible all -m ping -i hosts
```

**Step 4:** Create a playbook to install Apache:
```yaml
---
- name: Install Apache web server
  hosts: dbservers
  become: true
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: latest
    - name: Start Apache
      service:
        name: httpd
        state: started
        enabled: true
```

**Step 5:** Run the playbook:
```bash
ansible-playbook -i hosts playbook.yml
```

**Step 6:** Access the web server from your browser:
```
http://192.168.33.10
```

---

### Part E - Using Ansible as a Provisioner in Vagrantfile

If Ansible and Vagrant are installed on the same machine, you can use Ansible as a provisioner:

```ruby
config.vm.provision "ansible" do |ansible|
  ansible.playbook = "playbook.yml"
end
```

---

### 📘 Never Stop Learning
**Raghav Pal**  
[AutomationStepByStep.com](https://automationstepbystep.com)
