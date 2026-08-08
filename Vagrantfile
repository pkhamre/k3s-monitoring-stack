# -*- mode: ruby -*-
# vi: set ft=ruby :

# --- USER CUSTOMIZATION ---
# Change the values below to your desired settings.

# The username for the new user account with sudo permissions.
USERNAME = "kube"
# The absolute path to your SSH public key.
PUBLIC_KEY_PATH = File.expand_path("~/.ssh/id_ed25519.pub")
# Hostname for the virtual machine.
HOSTNAME = "k3s-single"
# IP address for the virtual machine.
IPADDR = "192.168.122.42"

# Base box for VM
VAGRANT_BOX = "cloud-image/ubuntu-26.04"
VAGRANT_BOX_VERSION = "20260731.0.0"

# Verify that the specified SSH public key file exists before proceeding.
if !File.exist?(PUBLIC_KEY_PATH)
  raise "SSH public key not found at path: #{PUBLIC_KEY_PATH}. Please update the PUBLIC_KEY_PATH variable in the Vagrantfile."
end
publicKey = File.read(PUBLIC_KEY_PATH).strip

Vagrant.configure("2") do |config|
  config.vm.box = VAGRANT_BOX
  config.vm.box_version = VAGRANT_BOX_VERSION

  config.vm.define HOSTNAME do |node|
    node.vm.hostname = HOSTNAME

    # ** CORRECTED NETWORK CONFIGURATION **
    # Use 'private_network' to assign a static IP and 'libvirt__network_name'
    # to connect to an existing libvirt virtual network.
    node.vm.network "private_network",
      ip: IPADDR,
      libvirt__network_name: "default"

    node.vm.provider "libvirt" do |libvirt|
      libvirt.memory = 2048
      libvirt.cpus = 2
    end
  end

  # --- COMMON PROVISIONING SCRIPT ---
  # This script runs on all nodes to create a user and set up SSH access.
  config.vm.provision "shell", inline: <<-SHELL
  echo ">>> Starting user and SSH configuration..."

  # Create the user with a home directory and add to the sudo group
  if ! id -u #{USERNAME} >/dev/null 2>&1; then
    echo ">>> Creating user '#{USERNAME}'"
    useradd #{USERNAME} --create-home --shell /bin/bash --groups sudo
  else
    echo ">>> User '#{USERNAME}' already exists"
    fi

    # Grant passwordless sudo to the new user
    echo ">>> Configuring passwordless sudo for '#{USERNAME}'"
    echo '#{USERNAME} ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/#{USERNAME}
    chmod 0440 /etc/sudoers.d/#{USERNAME}

    # Set up SSH key-based authentication
    echo ">>> Adding SSH public key for '#{USERNAME}'"
    HOME_DIR=$(eval echo ~#{USERNAME})
    mkdir -p $HOME_DIR/.ssh
    echo '#{publicKey}' > $HOME_DIR/.ssh/authorized_keys

    # Set correct permissions for the .ssh directory and authorized_keys file
    chown -R #{USERNAME}:#{USERNAME} $HOME_DIR/.ssh
    chmod 700 $HOME_DIR/.ssh
    chmod 600 $HOME_DIR/.ssh/authorized_keys

    echo ">>> User configuration complete!"
    SHELL

  end
