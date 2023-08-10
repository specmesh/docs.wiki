SpecMesh is an opinionated modelling layer over Apache Kafka resources that combines GitOps, AsyncAPI (modelling), a parser, testing, and provisioning tools as well as chargeback support. By utilizing this methodology and toolset, it enables organizations to adopt Kafka at scale while incorporating simplification guardrails to prevent many typical mistakes. Resource provisioning is concealed beneath the AsyncAPI specification, providing a simplified view that allows both technical and non-technical users to design and build their Kafka applications as data products.



Guides:
- [Apache Kafka Quick Start](https://github.com/specmesh/getting-started-apachekafka)
- [AWS MSK Guide](https://github.com/specmesh/docs/wiki/Using-SpecMesh-with-AWS-MSK)
- More coming

# In 60 seconds

Here is a simple SpecMesh API spec. When the [`provision`](https://github.com/specmesh/specmesh-build/tree/main/cli/README.md) command is executed, a specified set of `topics` will be provisioned for each `app.id` + `channel` - i.e. `acme.lifestyle.onboarding._public.user_signed_up`. In this case, the domain owner (app-id) is the only principle with ACL permissions to write to it, however, all principles can consume from the `_public` topic. ACLs are implied through the `_private`, `_protected`, `_public` convention. The structural requirement enforces clear topic and acl ownership (including schemas), but also means the ecosytem resources can not be mined to extract `storage` and `consumption` metrics for billing purposes.
```yaml
asyncapi: '2.5.0'
id: 'urn:acme.lifestyle.onboarding'
info:
  title: ACME Lifestyle Onboarding
  version: '1.0.0'
  description: |
    The ACME lifestyle onboarding app that allows stuff - see this url for more detail.. etc

channels:
  _public.user_signed_up:
    bindings:
      kafka:
        partitions: 3
        replicas: 1
        configs:
          cleanup.policy: delete
          retention.ms: 999000

    publish:
      message:
        payload:
          $ref: "/schema/simple.schema_demo._public.user_signed_up.avsc"

  _private.user_checkout:
    publish:
      message:
        payload:
          $ref: "/schema/simple.schema_demo._public.user_checkout.yml"


  _protected.purchased:
    publish:
      summary: Humans purchasing food - note - restricting access to other domain principles
      tags: [
        name: "grant-access:.some.other.domain.root"
      ]
      message:
        name: Food Item
        tags: [
          name: "human",
          name: "purchase"
        ]
```

# Apache Kafka Best Practices enforced by SpecMesh
SpecMesh enables the following best practices
1. Topic structures that reflect ownership using Aggregate/AppId concepts
1. Clearly named and configured topic properties (partitioning, replication retention etc)
1. [GitOps](https://www.redhat.com/en/topics/devops/what-is-gitops) as the source of truth for configuration and change management
1. Simplified, self-governance modelling by prefixing topic `_private`, `_protected`,`_public` concepts. i.e. `acme:lifestyle.onboarding._public.user_signed_up`
1. Systematic & consistent provisioning of structured topics and their associated Kafka resources
1. Industry standard based provisioning process
1. Combining disparate resources into a simplified, yet logical model (topics, schemas, ACLs)
1. Prevention of incorrectly named topics or other resources
1. Bundling together sets of topics into a single, publishable API that [models well known concepts](https://www.asyncapi.com/docs/tutorials/getting-started/event-driven-architectures)
1. Support for metadata modelling and attachment ([AsyncAPI tags](https://www.asyncapi.com/docs/reference/specification/v2.4.0#a-nametagsobjectatags-object))
1. Chargeback capability that breaks down consumption and production metrics on a per app/aggregate-id basis
1. Export AsyncAPI specs of apps using the app/aggregate-id (currently in draft form)


# Adoption
SpecMesh is designed for users (or applications) that are eager to build new Apache Kafka apps using this approach (resource structuring/modelling). Existing apps that do not conform to the required structure captured in the AsyncAPI spec cannot be adapted at this time; however, we have plans to support such apps in the future.

# Compared to?
- **[Ansible](https://www.ansible.com/) & [Terraform](https://developer.hashicorp.com/terraform/docs)** are [DevOps tools](https://www.atlassian.com/devops) tools - they maintain their own state of provisioned resources against which their execution will check as the scripts are run. It is generally advisable to use Ansible and Terraform for Server-like infrastructure (i.e. Brokers, Load balancers, Firewalls) as opposed to App-like resources (data infra - such as topics where GitOps is more suitable). Confluent support both [Ansible](https://docs.confluent.io/ansible/current/overview.html) and [Terraform](https://docs.confluent.io/cloud/current/clusters/terraform-provider.html).
- **[JulieOps](https://julieops.readthedocs.io/en/3.x/)** is a Kafka [GitOps](https://www.cloudbees.com/gitops/what-is-gitops) tool with similarities to SpecMesh; both utilize GitOps to provision and maintain Kafka resources (Topics etc). However, their underlying philosophies differ. SpecMesh serves as a data modeling abstraction layer based upon the [AsyncAPI](https://www.asyncapi.com/), while JulieOps does not hide or model the underlying resources. Instead of being conflated, they are independently configured, including ACLs, topics, and schemas. JulieOps also extends into server-side infrastructure provisioning, such as connectors and ksqlDB. 


# GitOps versus DevOps and SpecMesh

This section is included to encourage both developers and DevOps teams to consider their differences. Technically, there isn't much distinction between them besides the state changelog mechanism: Self-managed versus Git-centric sources of truth. However, in practice, we often see DevOps teams managing server infrastructure, such as spinning up clusters, server processes, and databases. This long-lived infrastructure underpins the application runtime. Conversely, developers typically follow the GitOps process as part of standard development procedures, including pull requests, code analysis, and peer reviews.

In this context, SpecMesh is developer-centric and rooted in GitOps, empowering developers to self-govern. Developers can create `_private`, `_protected`, and `_public` topics, modify and evolve schemas (event models), and write their streaming apps accordingly.

