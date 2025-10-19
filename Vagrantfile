# -*- mode: ruby -*-
# vi: set ft=ruby :

###############################################################################
# Kali Linux Multi-Provider Vagrantfile
#
# Supported providers:
#   - VirtualBox
#   - Libvirt (Proxmox / QEMU-KVM)
#   - VMware (Workstation / Fusion)
#
# ---------------------------------------------------------------------------
# Basic commands:
#   vagrant box add kalilinux/rolling # choose your preferred provider
#   vagrant box add kalilinux/rolling --provider=vmware_desktop # optional
#   vagrant up --provider=virtualbox
#   vagrant up --provider=libvirt
#   vagrant up --provider=vmware_desktop
#
# Optional environment overrides:
#   export KALI_VM_MEMORY=8192
#   export KALI_VM_CPUS=4
#   vagrant up
#
# Connect to the VM:
#   vagrant ssh
#
# Package and reuse your customized box:
#   vagrant package --output kali-custom.box
#   vagrant box add kali-custom kali-custom.box
#
# Default synced folders:
#   ./dotfiles  →  /home/vagrant/dotfiles
#   (optional, only if the folder exists)
#
###############################################################################

Vagrant.configure("2") do |config|
    # ---------------------------------------------------------------------------
    # Base configuration
    # ---------------------------------------------------------------------------
    config.vm.box = "kalilinux/rolling"
    config.vm.hostname = "kali-vagrant"
  
    # Networking (private DHCP)
    config.vm.network "private_network", type: "dhcp"
  
    # Optional: synced folder for dotfiles
    if File.directory?("./dotfiles")
      config.vm.synced_folder "./dotfiles", "/home/vagrant/dotfiles",
        owner: "vagrant",
        group: "vagrant",
        mount_options: ["dmode=775,fmode=664"]
    end
  
    # SSH configuration
    config.ssh.insert_key = true
    config.ssh.forward_agent = true
    config.ssh.keep_alive = true
  
    # ---------------------------------------------------------------------------
    # Default resource settings
    # ---------------------------------------------------------------------------
    memory = ENV.fetch("KALI_VM_MEMORY", "4096")
    cpus   = ENV.fetch("KALI_VM_CPUS", "2")
  
    # ---------------------------------------------------------------------------
    # VirtualBox provider
    # ---------------------------------------------------------------------------
    config.vm.provider "virtualbox" do |vb|
      vb.name   = "kali-vagrant"
      vb.memory = memory
      vb.cpus   = cpus
      vb.gui    = false
  
      # Improve host integration (clipboard, drag & drop, etc.)
      vb.customize ["modifyvm", :id, "--clipboard", "bidirectional"]
      vb.customize ["modifyvm", :id, "--draganddrop", "bidirectional"]
      vb.customize ["modifyvm", :id, "--audio", "none"]
    end
  
    # ---------------------------------------------------------------------------
    # Libvirt provider (Proxmox / QEMU-KVM)
    # ---------------------------------------------------------------------------
    config.vm.provider "libvirt" do |lv|
      lv.memory = memory
      lv.cpus   = cpus
      lv.machine_virtual_size = 40  # Disk size in GB
      lv.disk_bus = "virtio"
      lv.nic_model_type = "virtio"
      lv.video_type = "virtio"
      lv.cpu_mode = "host-passthrough"
    end
  
    # ---------------------------------------------------------------------------
    # VMware provider (Workstation / Fusion / vCloud)
    # ---------------------------------------------------------------------------
    config.vm.provider "vmware_desktop" do |v|
      v.vmx["memsize"]  = memory
      v.vmx["numvcpus"] = cpus
      v.vmx["gui"]      = "FALSE"
      v.vmx["ethernet0.virtualDev"] = "vmxnet3"
      v.vmx["displayName"] = "kali-vagrant"
    end
  
    # ---------------------------------------------------------------------------
    # Provisioning logic
    # ---------------------------------------------------------------------------
    if File.exist?("ansible/playbook.yml")
        # Install Ansible inside the VM
        config.vm.provision "shell", inline: <<-SHELL
        apt-get update -y
        apt-get install -y ansible python3-pip git
        SHELL
    
        # Run the Ansible playbook inside the guest
        config.vm.provision "ansible_local" do |ansible|
        ansible.playbook = "ansible/playbook.yml"
        ansible.limit = "all"
        ansible.become = true
        ansible.compatibility_mode = "2.0"
        ansible.provisioning_path = "/vagrant"
        end
    
    elsif File.exist?("provision.sh")
        config.vm.provision "shell", path: "provision.sh", privileged: true
    else
        puts "[!] No provisioning detected (ansible/playbook.yml or provision.sh not found)."
    end
  
    # ---------------------------------------------------------------------------
    # User message after startup
    # ---------------------------------------------------------------------------
    config.vm.post_up_message = <<~MSG
      [+] Kali Linux VM ready!
  
      Provider: #{ENV["VAGRANT_DEFAULT_PROVIDER"] || "auto-detect"}
      Memory:   #{memory} MB
      CPUs:     #{cpus}
  
      Access:
        vagrant ssh
  
      Tools directory (inside VM):
        /home/vagrant/Tools
    MSG
  end
  