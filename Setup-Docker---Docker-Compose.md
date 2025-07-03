## setup-docker-compose.sh

Shell script to install **Docker Engine** and **Docker Compose plugin** on major Linux distributions.

### Supported Distributions

* Ubuntu / Debian
* CentOS / RHEL / Rocky / AlmaLinux
* Fedora
* openSUSE / SLES

### Quick Installation

Run the script as root using:

```bash
curl -fsSL https://raw.githubusercontent.com/pndhkm/linux-tools/main/setup-docker-compose.sh | bash
```

If `sudo` is not available:

```bash
su -
curl -fsSL https://raw.githubusercontent.com/pndhkm/linux-tools/main/setup-docker-compose.sh | bash
```

### What the Script Does

* Detects the Linux distribution
* Installs required system dependencies
* Adds the official Docker GPG key and repository
* Installs:

  * docker-ce
  * docker-ce-cli
  * containerd.io
  * docker-buildx-plugin
  * docker-compose-plugin
* Enables and starts the Docker service
* Optionally adds the invoking user to the `docker` group
* Automatically runs a test container (`hello-world`) to confirm installation

### After Installation

If the current user was added to the `docker` group, log out and log back in to apply the group change. Alternatively, you can run:

```bash
newgrp docker
```

### Notes

* The script assumes it is being run with root privileges.
* Docker Compose is available using the `docker compose` command (not `docker-compose`).

