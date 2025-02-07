# Usage

## Docker

If you would like to try the aliases in a Docker container:

```bash
docker run -v ~/.aws/credentials:/home/redhat/.aws/credentials:ro -it ghcr.io/laniksj/awscli-aliases whoami
```

## CLI

Test to make sure aliases work (AWS Credentials and [Installation](https://github.com/LanikSJ/awscli-aliases/wiki/Installation) Required):

```bash
aws whoami
```

You can find further Examples in the [Alias Directory](https://github.com/LanikSJ/awscli-aliases/wiki/Alias-Directory).
