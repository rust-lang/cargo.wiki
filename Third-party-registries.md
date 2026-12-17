The following is a list of commercial and community-developed [registries](https://doc.rust-lang.org/cargo/reference/registries.html) and tools for supporting registries. Please add your own if it's intended and ready for general use.

### Commercial Registries

* [AWS CodeArtifact](https://docs.aws.amazon.com/codeartifact/latest/ug/using-cargo.html)
* [Azure Artifacts](https://learn.microsoft.com/azure/devops/artifacts/get-started-cargo)
* [Benthic Zone](https://benthiczone.dev/)
* [Cloudsmith](https://cloudsmith.com/product/formats/cargo-registry)
* [Depot Packages](https://depot.dev/docs/packages/cargo)
* [JFrog Artifactory](https://www.jfrog.com/confluence/display/JFROG/Cargo+Registry)
* [JetBrains Space](https://www.jetbrains.com/help/space/cargo-sparse-registry.html)
* [Sonatype Nexus OSS](https://www.sonatype.com/products/repository-oss) (Free) with the community [Cargo extension](https://github.com/sonatype-nexus-community/nexus-repository-cargo)
* [Shipyard.rs](https://shipyard.rs)
* [Code Code Ship](https://codecodeship.com) Sell pro / paid versions of your library.
* [Inedo ProGet](https://docs.inedo.com/docs/proget/feeds/cargo) available in the free edition

### Open-source Registries

* [Crates Registry](https://github.com/TalRoni/crates-registry) - A tool for serving and publishing crates and serving rustup installation.
* [Alexandrie](https://hirevo.github.io/alexandrie/installation-script.html)
* [Cratery](https://github.com/cenotelie/cratery) - Lightweight private cargo registry with batteries included, built for organisations
* [Panamax](https://github.com/panamax-rs/panamax) - Mirror rustup and crates.io repositories, for offline Rust and cargo usage.
* [Estuary](https://github.com/onelson/estuary)
* [Kellnr](https://kellnr.io/) - Private registry, host documentation, proxy crates.io
* [Ktra](https://book.ktra.dev/)
* [Margo](https://github.com/integer32llc/margo) - a simple Cargo registry using static files
* [Meuse](https://github.com/mcorbin/meuse)
* [Gitea](https://gitea.io/) - A git hosting system which includes a Cargo registry.
* [w4/gitlab-cargo-shim](https://github.com/w4/gitlab-cargo-shim) host a Cargo registry using the GitLab package repository
* [pulp_rust](https://pulpproject.org/pulp_rust/) - Cargo registry support for the Pulp repository management suite. Supports private registries with access control and crates.io caching proxy.

### Other tools and libraries

* [cargo index](https://github.com/ehuss/cargo-index) - A demonstration CLI and API, not intended for production use.
* [cargo-http-registry](https://github.com/d-e-s-o/cargo-http-registry) - A cargo registry allowing for quick publishing (and downloading) of crates locally.
* [registry_api](https://github.com/Protryon/registry_api) - Server-side Cargo registry API library.
