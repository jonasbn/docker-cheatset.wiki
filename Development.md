# Docker

## Notes on Docker

Since `cheatset` relies on SQLite, it is not possible to use the _slim_ variation of the base image out of the box

See: [Cheatset GitHub repository](https://github.com/Kapeli/cheatset), `[cheatset.gemspec](https://github.com/Kapeli/cheatset/blob/master/cheatset.gemspec)`.

## Build Docker Image

```bash
docker build -t jonasbn/docker-cheatset .
```