TaskBoot allows you to build and publish Docker images from your Git repositories in Taskcluster.

You are supposed to use it through its own Docker image [mozilla/taskboot:latest](https://hub.docker.com/r/mozilla/taskboot/tags) in your [Taskcluster CI pipeline](https://docs.taskcluster.net/docs/reference/integrations/github/intro)

Here are the available commands:

- [build](commands/Build.md) to build a single Docker image,
- [build-compose](commands/BuildCompose.md) to build several images from a [docker-compose.yml](https://docs.docker.com/compose/overview/) file,
- [build-hook](commands/BuildHook.md) to build a [Taskcluster hook](https://docs.taskcluster.net/docs/reference/core/hooks) from a json payload,
- [push-artifact](commands/PushArtifact.md) to push previously built images in a Taskcluster task.
