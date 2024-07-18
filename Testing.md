The manual way to test the Docker image is by generating a cheatsheet, this can be done as follows.

```bash
docker run --rm --volume $PWD:/tmp jonasbn/cheatset:latest generate sample.rb
```
