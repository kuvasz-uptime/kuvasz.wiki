# Distributions

If you want to use Kuvasz, you have to get a Docker image from the [official repository](https://hub.docker.com/r/kuvaszmonitoring/kuvasz). You'll find two types of them for a given version: with or without a "-native" suffix. The difference between them is that the "regular" ones are based on `gcr.io/distroless/java:11` and the "native" ones contain native binaries, built with GraalVM.

While the native images are less resource-hungry, and guarantee a faster startup time, they are considered experimental and have some limitations. You can find the known issues of these native images [here](https://github.com/kuvasz-uptime/kuvasz/issues?q=is%3Aopen+is%3Aissue+label%3Abug+label%3Anative-only).