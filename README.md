# java-runtime-container

Java Docker images designed for use with Pterodactyl/Pelican's Egg system.

# Liberia

[`(liberica-runtime-container)`](https://hub.docker.com/r/bellsoft/liberica-runtime-container)

Alpaquita based images with Liberica JDK/JRE.

| JDK Version | Bundle Type | Libc Variant | Flavors | Image Tag                                                        |
|:-----------:| ----------- |:------------:|:-------:|:----------------------------------------------------------------:|
| `21`        | `jdk`       | `glibc`      | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-21-glibc` |
| `21`        | `jdk`       | `musl`       | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-21-musl`  |
| `25`        | `jdk`       | `glibc`      | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-25-glibc` |
| `25`        | `jdk`       | `musl`       | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-25-musl`  |
| `27`        | `jdk`       | `glibc`      | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-27-glibc` |
| `27`        | `jdk`       | `musl`       | `cds`   | `ghcr.io/happyareabean/java-runtime-container:liberica-27-musl`  |

# OpenJ9

[`(ibm-semeru-runtimes)`](https://hub.docker.com/_/ibm-semeru-runtimes)

Latest Ubuntu LTS based images with OpenJ9.

| JDK Version | Bundle Type | Image Tag                                                |
|:-----------:| ----------- |:--------------------------------------------------------:|
| `25`        | `jdk`       | `ghcr.io/happyareabean/java-runtime-container:openj9-25` |

# Eclipse Temurin

[`(eclipse-temurin)`](https://hub.docker.com/_/eclipse-temurin)

Alpine Linux based images with Eclipse Temurin.

| JDK Version | Bundle Type | Image Tag                                                 |
|:-----------:| ----------- |:---------------------------------------------------------:|
| `25`        | `jdk`       | `ghcr.io/happyareabean/java-runtime-container:temurin-25` |
