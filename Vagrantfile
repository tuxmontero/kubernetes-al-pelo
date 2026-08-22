Vagrant.configure("2") do |config|
  config.vm.box = "cloud-image/debian-13"
  config.vm.box_check_update = false

  # Share the Vagrant project directory with all guests using
  # VirtualBox shared folders.
  config.vm.synced_folder ".",
    "/vagrant",
    type: "virtualbox",
    owner: "vagrant",
    group: "vagrant"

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
        virtualbox.name = "kb-al-pelo-#{hostname}"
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

        # ------------------------------------------------------------
        # Locale
        # ------------------------------------------------------------

        # The host may forward locale variables such as nl_NL.UTF-8
        # through SSH. Use C.UTF-8 temporarily until en_US.UTF-8 has
        # been installed and generated.
        export LANG=C.UTF-8
        export LANGUAGE=C
        export LC_ALL=C.UTF-8

        unset LC_CTYPE
        unset LC_NUMERIC
        unset LC_COLLATE
        unset LC_TIME
        unset LC_MESSAGES
        unset LC_MONETARY
        unset LC_ADDRESS
        unset LC_IDENTIFICATION
        unset LC_MEASUREMENT
        unset LC_PAPER
        unset LC_TELEPHONE
        unset LC_NAME

        apt update

        # Required packages.
        # cloud-guest-utils provides growpart.
        apt install -y \
          bash \
          cloud-guest-utils \
          locales \
          wget \
          curl \
          vim \
          openssl \
          git

        # Enable and generate the en_US.UTF-8 locale.
        sed -i \
          's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' \
          /etc/locale.gen

        # Ensure the locale exists even if the expected line was not
        # present in /etc/locale.gen.
        grep -q '^en_US.UTF-8 UTF-8$' /etc/locale.gen || \
          echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen

        locale-gen en_US.UTF-8

        # Configure en_US.UTF-8 as the system default locale.
        update-locale \
          LANG=en_US.UTF-8 \
          LANGUAGE=en_US:en \
          LC_ALL=en_US.UTF-8

        # Force login shells to use the configured locale instead of
        # locale variables inherited from the host through SSH.
        cat > /etc/profile.d/locale.sh <<'EOF'
export LANG=en_US.UTF-8
export LANGUAGE=en_US:en
export LC_ALL=en_US.UTF-8
EOF

        chmod 644 /etc/profile.d/locale.sh

        # Use the new locale for the rest of this provisioning run.
        export LANG=en_US.UTF-8
        export LANGUAGE=en_US:en
        export LC_ALL=en_US.UTF-8

        echo "=== Locale configuration ==="
        locale
        locale -a | grep -i 'en_US'

        # ------------------------------------------------------------
        # VirtualBox Guest Additions
        # ------------------------------------------------------------

        # Debian 13 (Trixie) requires trixie-backports before enabling
        # Debian FastTrack.
        cat > /etc/apt/sources.list.d/trixie-backports.sources <<'EOF'
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie-backports
Components: main contrib
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF

        apt update

        # Install the Debian FastTrack archive keyring.
        DEBIAN_FRONTEND=noninteractive apt install -y \
          fasttrack-archive-keyring

        # Enable Debian FastTrack.
        cat > /etc/apt/sources.list.d/fasttrack.sources <<'EOF'
Types: deb
URIs: https://fasttrack.debian.net/debian-fasttrack
Suites: trixie-fasttrack trixie-backports-staging
Components: main contrib
Signed-By: /usr/share/keyrings/fasttrack-archive-keyring.gpg
EOF

        apt update

        # Install the non-X11 VirtualBox Guest Additions utilities.
        # This provides VBoxControl, VBoxService and mount.vboxsf.
        DEBIAN_FRONTEND=noninteractive apt install -y \
          virtualbox-guest-utils

        # Load the VirtualBox shared-folder kernel module now.
        modprobe vboxsf

        # Load vboxsf automatically on every boot.
        echo "vboxsf" > /etc/modules-load.d/vboxsf.conf

        # Enable and start the VirtualBox guest service.
        systemctl enable virtualbox-guest-utils.service || true
        systemctl restart virtualbox-guest-utils.service || true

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

        echo "=== VirtualBox Guest Additions ==="

        if command -v VBoxControl >/dev/null 2>&1; then
          VBoxControl --version
        else
          echo "WARNING: VBoxControl was not found"
        fi

        echo "=== VirtualBox kernel modules ==="
        lsmod | grep vbox || true

        echo "=== /vagrant shared folder ==="
        mount | grep " /vagrant " || true
        ls -ld /vagrant || true

        echo "=== Final locale ==="
        locale
      SHELL
    end
  end
end