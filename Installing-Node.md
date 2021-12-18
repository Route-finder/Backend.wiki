The following Bash script will use [NVM](https://github.com/nvm-sh/nvm) to install Node.

```Bash
#!/bin/bash

# Install steps for setting up Node.js Environment on Ubuntu using NVM

# Install and setup NVM:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
source ~/.bashrc

# List versions available and choose one to install
nvm remote-list

echo "This project is tested with the latest Fermium LTS"
read -P "Enter a Version to Install: " version

# Install chosen Node.js version
nvm install $version

# Install project requirements for backend from package.json
nvm install
```

For further details, refer to the [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04#option-3-%E2%80%94-installing-node-using-the-node-version-manager) guide to installing Nodejs on Ubuntu using NVM.