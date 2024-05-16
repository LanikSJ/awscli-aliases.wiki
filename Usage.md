# Usage
## GitHub Managed
Requires updating from GitHub to keep current (GitHub Credentials Required):
### SSH
```bash
$ mkdir -p ~/GitHub; cd ~/GitHub
$ git clone git@github.com:LanikSJ/awscli-aliases
$ mkdir -p ~/.aws/cli
$ ln -sf ~/GitHub/awscli-aliases/alias ~/.aws/cli/alias
```
### HTTPS
```bash
$ mkdir -p ~/GitHub; cd ~/GitHub
$ git clone https://github.com/LanikSJ/awscli-aliases
$ mkdir -p ~/.aws/cli
$ ln -sf ~/GitHub/awscli-aliases/alias ~/.aws/cli/alias
```
### Update Using:
```bash
cd ~/GitHub/awscli-aliases
git pull
```
## Manual
Requires downloading the file again to get the updates:
```bash
$ mkdir -p ~/.aws/cli
$ wget -O ~/.aws/cli/alias https://raw.githubusercontent.com/LanikSJ/awscli-aliases/master/alias
```
## Docker
If you would like to try the aliases in a docker container:
```bash
$ docker run -v ~/.aws/credentials:/root/.aws/credentials:ro -it ghcr.io/laniksj/awscli-aliases whoami
```
## Testing
Test to make sure aliases work (AWS Credentials Required):
```bash
aws whoami
```