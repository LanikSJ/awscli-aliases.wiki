# Usage
## GitHub Managed
Requires pull the latest updates to keep current:
```bash
$ mkdir -p GitHub; cd GitHub
$ git clone https://github.com/LanikSJ/awscli-aliases
$ mkdir -p ~/.aws/cli
$ ln -sf ~/GitHub/awscli-aliases/alias ~/.aws/cli/alias
```
## Manual
Requires downloading the file again to get the updates:
```bash
$ mkdir -p ~/.aws/cli
$ wget -O ~/.aws/cli/alias https://raw.githubusercontent.com/LanikSJ/awscli-aliases/master/alias
```
## Testing
Test to make sure aliases work (AWS Credentials Required):
```bash
aws whoami
```