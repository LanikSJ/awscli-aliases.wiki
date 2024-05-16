# Docker
If you would like to try the aliases in a Docker container:
```bash
$ docker run -v ~/.aws/credentials:/root/.aws/credentials:ro -it ghcr.io/laniksj/awscli-aliases whoami
```
# Testing
Test to make sure aliases work (AWS Credentials and [Installation](https://github.com/LanikSJ/awscli-aliases/wiki/Installation) Required):
```bash
aws whoami
```