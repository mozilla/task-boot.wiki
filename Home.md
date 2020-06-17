TaskBoot allows you to build and publish Docker images from your Git repositories in Taskcluster.

You are supposed to use it through its own Docker image [mozilla/taskboot:latest](https://hub.docker.com/r/mozilla/taskboot/tags) in your [Taskcluster CI pipeline](https://docs.taskcluster.net/docs/reference/integrations/github/intro)

You can [first read about the basic concepts and options](Base) we use across commands.

And then dive into all the available commands:

- [build](Build) to build a single Docker image,
- [build-compose](BuildCompose) to build several images from a [docker-compose.yml](https://docs.docker.com/compose/overview/) file,
- [build-hook](BuildHook) to build a [Taskcluster hook](https://docs.taskcluster.net/docs/reference/core/hooks) from a json payload,
- [deploy-heroku](DeployHeroku) to deploy on [Heroku](https://www.heroku.com/) a previously built Docker image.
- [deploy-s3](DeployS3) to deploy on [AWS S3](https://aws.amazon.com/s3/) a previously built frontend (or any other file).
- [push-artifact](PushArtifact) to push images previously built in a dependent Taskcluster task.
- [cargo-publish](CargoPublish) to publish a `Rust` crate on [crates.io](https://crates.io/).
