# Installation

## AWS CLI

You can install the AWS CLI from [here](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).  
Alternatively you can install AWS CLI using [awscli.sh](https://github.com/LanikSJ/awscli-aliases/blob/master/awscli.sh).

```bash
source <(curl -s https://raw.githubusercontent.com/LanikSJ/awscli-aliases/master/awscli.sh)
```

## GitHub Managed

Requires updating from GitHub to keep current (GitHub Credentials Required):

### SSH

```bash
mkdir -p ~/GitHub; cd ~/GitHub
git clone git@github.com:LanikSJ/awscli-aliases
mkdir -p ~/.aws/cli
ln -sf ~/GitHub/awscli-aliases/alias ~/.aws/cli/alias
```

### HTTPS

```bash
mkdir -p ~/GitHub; cd ~/GitHub
git clone https://github.com/LanikSJ/awscli-aliases
mkdir -p ~/.aws/cli
ln -sf ~/GitHub/awscli-aliases/alias ~/.aws/cli/alias
```

### Update

```bash
cd ~/GitHub/awscli-aliases
git pull
```

## Manual

Requires downloading the file again to get the updates:

```bash
mkdir -p ~/.aws/cli
wget -O ~/.aws/cli/alias https://raw.githubusercontent.com/LanikSJ/awscli-aliases/master/alias
```
