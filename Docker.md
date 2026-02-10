Since the Docker images referred to in the repository are and should be pinned here are some notes on this.

Verify the digest matches the tag:

```bash
docker pull ruby:3.2.10-slim-trixie
docker inspect ruby:3.2.10-slim-trixie --format='{{index .RepoDigests 0}}'
```

- `ruby@sha256:659b14d55b9551f2a14ebfee3dd1818876e807d29428e3bb7797ad897abdc19a`

Pull the image with the digest from the inspect above:

```bash
docker pull ruby:3.2.10-slim-trixie@sha256:659b14d55b9551f2a14ebfee3dd1818876e807d29428e3bb7797ad897abdc19a
docker inspect ruby:3.2.10-slim-trixie@sha256:659b14d55b9551f2a14ebfee3dd1818876e807d29428e3bb7797ad897abdc19a --format='{{.Architecture}}'
```

- `arm64`

You should not pin to a specific architecture, but if you want to pull an exact architecture you could do:

```bash
docker pull --platform linux/amd64 ruby:3.2.10-slim-trixie@sha256:659b14d55b9551f2a14ebfee3dd1818876e807d29428e3bb7797ad897abdc19a
```