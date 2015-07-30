# Concepts

#### Project

Has a _name_ and a _repository_.

#### Pipeline

Tracks a _branch_ within a project.

#### Channel

A named deployment target for a project. Could be e.g. "Staging", "Production", etc. Points to a cluster.

#### Build

Refers to a specific _commit_ in a branch in a pipeline. Collects information about CI, Docker images, etc. for the commit.

#### Configuration

A set of key-value pairs describing the ENV of a project. Specific to a channel. Immutable and versioned.

#### Release

The combination of a build and a configuration – deployed to a single channel. Immutable and versioned.

#### Cluster

A place where projects run. Global across all projects.