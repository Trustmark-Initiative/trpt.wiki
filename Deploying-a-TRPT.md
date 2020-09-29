> This page is part of the [TRPT User Guide](https://github.com/Trustmark-Initiative/trpt/wiki).

> **NOTE**: The TRPT is not yet ready for operational use. We expect to release TRPT 1.0 for operational use in early 2021.

***

The [_Trustmark Relying Party Tool_ (TRPT)](https://github.com/Trustmark-Initiative/trpt) is an open source software tool that can be used by system administrators to manage the trust relationships between their own information sharing systems and the information sharing systems of their partner organizations. You can deploy an instance of the TRPT at a public-facing location or on an intranet, for use by multiple users within a single organization or across multiple organizations. You can also deploy a TRPT for personal, non-public use on a workstation or laptop.

There are two basic ways to deploy the TRPT software.

### Deploying a TRPT the Hard Way from Source Code

You can deploy a TRPT instance directly from the [TRPT source code](https://github.com/Trustmark-Initiative/trpt), but this option requires expertise in setting up a Java runtime environment, deploying a web server, and configuring a back-end database. In other words, it can be done, but it is not easy. We do not provide instructions for this option, since there is no "best" way to do it, and we assume that anybody who chooses this option has enough system administration skills to figure out the details and tailor their deployment to their preferences and needs.

### Deploying a TRPT the Easy Way Using Docker

A much easier option is to deploy a TRPT using the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy). It enables you to deploy a TRPT in just a few steps, using the [Docker](https://www.docker.com/) virtualization platform. We believe this is the best option for most TRPT users. This option is suitable for all deployment use cases, from deployment of a multi-user TRPT by a system administrator in a data center to setting up a private, one-person TRPT on your laptop. Please see the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for more information about this option.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts)