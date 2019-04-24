The build command allows you to build and optionally push a single docker image.

Arguments
---------

| Argument | Type | Description | Sample values |
|----------|----------|-------------|---------------|
| `dockerfile` | Required string | **Dockerfile** path in the target | `Dockerfile` |
| `--write` | Optional path | Writable path where the built image will be stored as a TAR archive | `/builds/results/image.tar` |
| `--tag` | Optional string | Docker tag applied on the built image | `myrepo/myproject:latest` |
| `--push` | Boolean switch | Push on the configured repository, using the specified tag with `--tag`| |
