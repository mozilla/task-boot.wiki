The `build` command allows you to build and optionally push a single docker image.

:warning: The image is built using [img](https://github.com/genuinetools/img/), and not an official Docker release, but every Dockerfile should be processed successfully.

Arguments
---------

| Argument | Type | Description | Sample values |
|----------|----------|-------------|---------------|
| `dockerfile` | Required string | **Dockerfile** path in the target | `Dockerfile` |
| `--write` | Optional path | Writable path where the built image will be stored as a TAR archive | `/builds/results/image.tar` |
| `--tag` | Optional string | Docker tag applied on the built image | `myrepo/myproject:latest` |
| `--push` | Boolean switch | Push on the configured repository, using the specified tag with `--tag`| |


Taskcluster integration
-----------------------

As this command builds a Docker image, you will need the following:

* scope `docker-worker:capability:privileged` on your task
* a worker type that can use the privileged capability (ask a #taskcluster admin)
* request the **priviliged** state in your task payload:

```yaml
payload:
  capabilities:
    privileged: true
```
