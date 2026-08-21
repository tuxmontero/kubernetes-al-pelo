Vagrant.configure("2") do |config|
  config.vm.box = "cloud-image/debian-13"
  config.vm.box_check_update = false

  machines = {
    "jumpbox" => {
      ip: "192.168.56.10",
      memory: 512,
      cpus: 1,
      disk: 10
    },
    "master" => {
      ip: "192.168.56.11",
      memory: 2048,
      cpus: 1,
      disk: 20
    },
    "worker-0" => {
      ip: "192.168.56.12",
      memory: 2048,
      cpus: 1,
      disk: 20
    },
    "worker-1" => {
      ip: "192.168.56.13",
      memory: 2048,
      cpus: 1,
      disk: 20
    }
  }

  machines.each do |hostname, settings|
    config.vm.define hostname do |machine|
      machine.vm.hostname = hostname

      machine.vm.network "private_network",
        ip: settings[:ip]

      # Resize the primary/root disk using Vagrant's native disk support.
      machine.vm.disk :disk,
        size: "#{settings[:disk]}GB",
        primary: true

      machine.vm.provider "virtualbox" do |virtualbox|
        virtualbox.name = "kubernetes-al-pelo-#{hostname}"
        virtualbox.memory = settings[:memory]
        virtualbox.cpus = settings[:cpus]

        virtualbox.customize [
          "modifyvm",
          :id,
          "--natdnshostresolver1",
          "on"
        ]
      end

      machine.vm.provision "shell", inline: <<-SHELL
        set -e

        apt-get update

        # Required packages.
        # cloud-guest-utils provides growpart.
        apt-get install -y \
          bash \
          cloud-guest-utils

        # Use Bash as the default shell for vagrant and root.
        chsh -s /bin/bash vagrant
        chsh -s /bin/bash root

        echo "=== Disk layout before resize ==="
        lsblk
        df -hT /

        # Expand the first partition to use the available disk space.
        if command -v growpart >/dev/null 2>&1; then
          growpart /dev/sda 1 || true
        fi

        # Expand the ext2/ext3/ext4 filesystem.
        if command -v resize2fs >/dev/null 2>&1; then
          resize2fs /dev/sda1 || true
        fi

        echo "=== Disk layout after resize ==="
        lsblk
        df -hT /
      SHELL
    end
  end
end