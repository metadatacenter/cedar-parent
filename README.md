# cedar-parent

[![CI](https://github.com/metadatacenter/cedar-parent/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/metadatacenter/cedar-parent/actions/workflows/ci.yml)

Parent project for all CEDAR Java-based components

This repository contains a POM that specifies configuration and dependency version information for all Java-based CEDAR components.
The [CEDAR project repository](https://github.com/metadatacenter/cedar-project) contains a POM that can be used to build these components.

## Building and Installing

To build you must have the following items installed:

+ [Java 21](https://adoptium.net/temurin/releases/?version=21)
+ [Git](https://git-scm.com/)
+ Apache [Maven](https://maven.apache.org/) (or the bundled `./mvnw` wrapper)

Get a copy of the latest code:

```bash
git clone https://github.com/metadatacenter/cedar-parent.git
cd cedar-parent
./mvnw clean install
```

From a configured CEDAR workspace, `cedarcli build parent` (or `cedarcli build java`) installs this
parent before building downstream repositories. Setup, build, and dependency management details are
maintained in the [CEDAR backend runbook](https://github.com/metadatacenter/cedar-development/blob/develop/ops/BACKEND-RUNBOOK.md).

## Questions

If you have questions about this repository, please subscribe to the [CEDAR Developer Support
mailing list](https://mailman.stanford.edu/mailman/listinfo/cedar-developers).
After subscribing, send messages to cedar-developers at lists.stanford.edu.


