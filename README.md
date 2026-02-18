# isaackehle.collection

Ansible collection containing roles for system administration, development environment setup, and infrastructure automation.

## Roles

### Development Environment
- `isaackehle.ansible-nodejs` - Install Node.js from NodeSource
- `isaackehle.ansible-npm` - Install and configure npm packages
- `isaackehle.ansible-nvm` - Install Node Version Manager (nvm)
- `isaackehle.ansible-python-install` - Install Python versions
- `isaackehle.ansible-pm2` - Install and configure PM2 process manager

### Database
- `isaackehle.ansible-mongodb` - Install and configure MongoDB
- `isaackehle.ansible-mongodb-local-replica-set` - Set up MongoDB local replica sets
- `isaackehle.ansible-mongodb-storage-move` - Manage MongoDB storage
- `isaackehle.ansible-oracle-client` - Install Oracle client

### Infrastructure
- `isaackehle.ansible-virsh` - Manage virtual machines with virsh
- `isaackehle.ansible-openvpn` - Set up OpenVPN server
- `isaackehle.ansible-storage-init` - Initialize storage devices
- `isaackehle.ansible-ssl-certs` - Manage SSL certificates

### System Administration
- `isaackehle.ansible-openssh` - Configure OpenSSH server and client
- `isaackehle.ansible-auth-key` - Manage SSH authorized keys
- `isaackehle.ansible-restart` - Restart services after configuration changes
- `isaackehle.ansible-update` - System updates and upgrades
- `isaackehle.ansible-hosts` - Manage /etc/hosts entries
- `isaackehle.ansible-common` - Common system configuration
- `isaackehle.ansible-proxy-setup` - Configure system proxy settings

## Requirements

- Ansible 2.9+
- See individual roles for specific requirements

## Installation

### From Ansible Galaxy

```bash
ansible-galaxy collection install isaackehle.collection
```

### From GitHub

```bash
# Clone the collection
git clone https://github.com/isaackehle/ansible-collection.git
# Install locally
ansible-galaxy collection install ./isaackehle.collection --force
```

## Usage

### Using a role from this collection

```yaml
- hosts: servers
  roles:
    - isaackehle.ansible-nodejs
```

### Using multiple roles

```yaml
- hosts: servers
  roles:
    - isaackehle.ansible-common
    - isaackehle.ansible-nodejs
    - isaackehle.ansible-openssh
```

## Testing

This collection uses [Molecule](https://molecule.readthedocs.io/) for testing. To run tests:

```bash
# Install dependencies
pip install molecule molecule-docker ansible-lint

# Run tests for all roles
molecule test

# Run tests for specific role
molecule test -r ansible-nodejs
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT

## Author

Isaac Kehle
- GitHub: https://github.com/isaackehle
- Galaxy: https://galaxy.ansible.com/ui/namespaces/isaackehle/
