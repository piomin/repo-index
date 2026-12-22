# List of my repositories with topics

This repository is an index of all the repositories I maintain. It also keeps them up to date: a scheduled GitHub Actions workflow in this repo runs an AI agent (Claude Code) that fixes failing dependency updates in the other repositories.

![Dependency update pipeline](docs/dependency-update-pipeline.svg)

## Automated dependency updates

Repositories marked with ⭐ keep their dependencies up to date automatically:

1. **Renovate** is installed as a GitHub App and enabled per repository. In each repository it looks up new versions in Maven Central and opens a pull request for every update. Optionally it also checks a Maven repository from [Project Lightwell](https://www.redhat.com/en/lightwell) for patch/minor security fixes, instead of jumping to the latest release.
2. **CircleCI** builds the pull request and runs the tests, **SonarQube** scans it.
3. If the checks pass, patch and minor updates are **merged automatically**. Major updates wait for my approval.
4. If the build, the tests or the SonarQube scan fail, the pull request is picked up by one global, scheduled **GitHub Actions** workflow ([`renovate-pr-fixer.yml`](.github/workflows/renovate-pr-fixer.yml)). Every 6 hours it collects the failed Renovate pull requests from all my repositories and starts **Claude Code** on each of them.
5. Claude Code runs a read-only **reviewer subagent** that finds the root cause of the failure, checks for conflicts and scans the codebase for improvements. The agent posts that review on the pull request, fixes the failures and conflicts, applies safe improvements and pushes at most two commits to the same pull request. Each pull request gets one attempt, marked with the `claude-autofix` label. The build runs again and I give the final approval.

## Repositories

⭐- automatically updated
⚠️- not maintained anymore

## Kotlin

- [sample-spring-kotlin-microservice](https://github.com/piomin/sample-spring-kotlin-microservice): spring-boot, kotlin, springdoc
- [course-spring-microservices](https://github.com/piomin/course-spring-microservices): spring-boot, spring-cloud, spring-cloud-stream, spring-cloud-config, spring-cloud-gateway, kotlin, rabbitmq
- [sample-spring-data-webflux](https://github.com/piomin/sample-spring-data-webflux): spring-boot, spring-webflux, kotlin, r2dbc, postgres, spring-data-r2dbc
- [sample-kotlin-ktor-microservices](https://github.com/piomin/sample-kotlin-ktor-microservices)⭐: ktor, kotlin, consul, micrometer, ktor-test
- [sample-kotlin-playground](https://github.com/piomin/sample-kotlin-playground)⭐: kotlin, kotlin-coroutines
- [reactive-playground](https://github.com/piomin/reactive-playground)⭐: kotlin, reactor

## Spring Boot

- [spring-boot-tips](https://github.com/piomin/spring-boot-tips)⭐: spring-boot, spring-web, spring-data, H2
- [spring-boot-logging](https://github.com/piomin/spring-boot-logging)⭐: spring-boot, logstash, loki
- [sample-spring-microservices-new](https://github.com/piomin/sample-spring-microservices-new)⭐: spring-boot, spring-cloud-config, spring-cloud-gateway, eureka, otel
- [sample-spring-microservices-advanced](https://github.com/piomin/sample-spring-microservices-advanced)⭐:  spring-boot, spring-cloud, spring-cloud-gateway, mongodb, eureka
- [sample-spring-reactive](https://github.com/piomin/sample-spring-reactive)⭐: spring-boot, spring-webflux, mongodb
- [sample-spring-boot-graalvm](https://github.com/piomin/sample-spring-boot-graalvm)⭐: spring-boot, H2, hoverfly, graalvm, spring-data-jpa
- [sample-spring-boot-web](https://github.com/piomin/sample-spring-boot-web)⭐: spring-boot, springdoc, loki
- [sample-spring-boot-with-db](https://github.com/piomin/sample-spring-boot-with-db)⭐: spring-boot, postgres, arconia
- [sample-spring-modulith](https://github.com/piomin/sample-spring-modulith)⭐: spring-boot, spring-modulith, spring-data, H2
- [sample-spring-kafka-transactions](https://github.com/piomin/sample-spring-kafka-transactions)⭐: spring-boot, kafka, spring-kafka, kafka-transactions, spring-data-jpa
- [sample-spring-elasticsearch](https://github.com/piomin/sample-spring-elasticsearch)⭐: spring-boot, spring-data, elasticsearch
- [sample-spring-webflux](https://github.com/piomin/sample-spring-webflux)⭐: spring-boot, spring-webflux, reactor, netty, webclient
- [sample-api-versioning](https://github.com/piomin/sample-api-versioning)⭐: spring-boot, spring-mvc, api-versioning, swagger
- [sample-spring-bluegreen-with-db](https://github.com/piomin/sample-spring-bluegreen-with-db)⭐: spring-boot, kubernetes, istio, liquibase, bluegreen-deployment
- [sample-springboot-dekorate-istio](https://github.com/piomin/sample-springboot-dekorate-istio)⭐: spring-boot, kubernetes, jib, dekorate
- [sample-camel-spring-boot](https://github.com/piomin/sample-camel-spring-boot)⭐: spring-boot, camel, zipkin
- [sample-spring-jpa-streamer](https://github.com/piomin/sample-spring-jpa-streamer)⭐: spring-boot, spring-data-jpa, jpa-streamer, H2
- [sample-hazelcast-spring-datagrid](https://github.com/piomin/sample-hazelcast-spring-datagrid)⭐: spring-boot, spring-data-hazelcast, hazelcast, mysql
- [sample-ignite-jpa](https://github.com/piomin/sample-ignite-jpa)⭐: spring-boot, spring-data-ignite, ignite, mysql
- [sample-spring-amqp](https://github.com/piomin/sample-spring-amqp)⭐: spring-boot, rabbitmq, jib, kubernetes
- [sample-spring-boot-saga-eventing](https://github.com/piomin/sample-spring-boot-saga-eventing)⭐: spring-boot, spring-cloud-stream, spring-data-jpa, kafka, H2
- [sample-spring-microservices-transactions](https://github.com/piomin/sample-spring-microservices-transactions)⭐: spring-boot, spring-data-jpa, postgres, rabbitmq, eureka
- [sample-spring-blockchain](https://github.com/piomin/sample-spring-blockchain)⭐: spring-boot, web3j, ethereum, blockchain
- [sample-spring-blockchain-contract](https://github.com/piomin/sample-spring-blockchain-contract)⭐: spring-boot, web3j, ethereum, blockchain, solidity
- [sample-spring-kafka-microservices](https://github.com/piomin/sample-spring-kafka-microservices)⭐: spring-boot, kafka, spring-kafka, kafka-streams
- [sample-spring-boot-on-kubernetes](https://github.com/piomin/sample-spring-boot-on-kubernetes)⭐: spring-boot, kubernetes, skaffold, spring-data-mongo, mongodb, okteto
- [sample-spring-microservices](https://github.com/piomin/sample-spring-microservices)⚠️: spring-boot, spring-cloud, spring-cloud-netflix, ribbon, zuul, eureka, hystrix, zipkin
- [sample-spring-redis](https://github.com/piomin/sample-spring-redis)⭐: spring-boot, redis, spring-data-redis, lettuce
- [sample-redis-microservices](https://github.com/piomin/sample-redis-microservices)⭐: spring-boot, redis, spring-data-redis, spring-cloud-config
- [sample-jasperreport-boot](https://github.com/piomin/sample-jasperreport-boot)⭐: spring-boot, spring-data-jpa, jasper-reports, H2
- [spring-boot-istio](https://github.com/piomin/spring-boot-istio)⭐: spring-boot, library, istio, kubernetes-client
- [sample-testing-microservices](https://github.com/piomin/sample-testing-microservices): spring-boot, spring-cloud, pact, gatling, hoverfly
- [sample-nomad-java-services](https://github.com/piomin/sample-nomad-java-services)⭐: spring-boot, spring-cloud, consul, spring-cloud-consul, nomad
- [sample-spring-boot-autoscaler](https://github.com/piomin/sample-spring-boot-autoscaler)⭐: spring-boot, spring-cloud, eureka, spring-boot-actuator
- [sample-spring-boot-graphql](https://github.com/piomin/sample-spring-boot-graphql)⭐: spring-boot, H2, netflix-dgs, hibernate, spring-graphql
- [sample-spring-security-microservices](https://github.com/piomin/sample-spring-security-microservices): spring-boot, oauth2, ssl, kubernetes, cert-manager

## AI
- [claude-ai-spring-boot](https://github.com/piomin/claude-ai-spring-boot): claude-code, spring-boot, docker, flyway, junit, jwt, kubernetes, postgres, testcontainers
- [ai-software-factory](https://github.com/piomin/ai-software-factory): ai, claude-code, opencode, tekton, vllm, kubernetes, openshift
- [spring-ai-showcase](https://github.com/piomin/spring-ai-showcase): spring-boot, spring-ai, openai, H2
- [spring-ai-apps](https://github.com/piomin/spring-ai-apps): spring-boot, spring-ai, mcp
- [quarkus-ai-showcase](https://github.com/piomin/quarkus-ai-showcase): quarkus, quarkus-langchain4j, openai, H2
- [quarkus-ai-apps](https://github.com/piomin/quarkus-ai-apps): quarkus, quarkus-langchain4j, openai, mcp

## Spring Cloud

- [sample-message-driven-microservices](https://github.com/piomin/sample-message-driven-microservices)⭐: spring-boot, spring-cloud, spring-cloud-stream, rabbitmq, kafka
- [sample-spring-chaosmonkey](https://github.com/piomin/sample-spring-chaosmonkey)⭐: spring-boot, spring-cloud, chaos-monkey, chaos-engineering
- [sample-spring-cloud-testing](https://github.com/piomin/sample-spring-cloud-testing): spring-boot, spring-cloud, eureka, mongodb, pact, spring-cloud-gateway, spring-cloud-contract
- [sample-spring-cloud-webflux](https://github.com/piomin/sample-spring-cloud-webflux)⭐: spring-boot, spring-cloud, eureka, spring-webflux, spring-cloud-gateway, mongodb
- [sample-spring-cloud-consul](https://github.com/piomin/sample-spring-cloud-consul)⭐: spring-boot, spring-cloud, consul, openfeign, hoverfly, otel
- [sample-spring-cloud-messaging](https://github.com/piomin/sample-spring-cloud-messaging)⭐: spring-boot, spring-cloud, spring-cloud-stream, rabbitmq, eureka, spring-cloud-gateway
- [sample-spring-cloud-stream](https://github.com/piomin/sample-spring-cloud-stream)⭐: spring-boot, spring-cloud, spring-cloud-stream, rabbitmq, otel
- [sample-spring-cloud-microservices-future](https://github.com/piomin/sample-spring-cloud-microservices-future)⭐: spring-boot, spring-cloud, consul, spring-cloud-gateway, spring-cloud-loadbalancer
- [sample-spring-cloud-comm](https://github.com/piomin/sample-spring-cloud-comm)⚠️: spring-boot, spring-cloud, eureka, zuul, ribbon, hystrix
- [sample-spring-cloud-stream-kafka](https://github.com/piomin/sample-spring-cloud-stream-kafka)⭐: spring-boot, spring-cloud, spring-cloud-stream, kafka, kafka-streams, H2
- [sample-spring-microservices-kubernetes](https://github.com/piomin/sample-spring-microservices-kubernetes)⭐: spring-boot, spring-cloud, spring-cloud-kubernetes, spring-cloud-openfeign, skaffold, spring-boot-admin
- [sample-spring-cloud-zookeeper](https://github.com/piomin/sample-spring-cloud-zookeeper)⭐: spring-boot, spring-cloud, spring-cloud-zookeeper, spring-cloud-openfeign, testcontainers
- [sample-spring-cloud-gateway](https://github.com/piomin/sample-spring-cloud-gateway)⭐: spring-boot, spring-cloud, spring-cloud-gateway, redis, eureka, spring-security
- [sample-graphql-microservices](https://github.com/piomin/sample-graphql-microservices): spring-boot, spring-cloud, eureka, spring-cloud-openfeign, apollo-client, graphql-java
- [spring-cloud-kubernetes-discovery-ext](https://github.com/piomin/spring-cloud-kubernetes-discovery-ext)⭐: spring-boot, spring-cloud, spring-cloud-kubernetes, library, kubernetes
- [spring-cloud-schema-registry-client-apicurio](https://github.com/piomin/spring-cloud-schema-registry-client-apicurio)⭐: spring-boot, spring-cloud, spring-cloud-schema-registry, spring-messaging, library, apicurio, testcontainers
- [sample-spring-oauth2-microservices](https://github.com/piomin/sample-spring-oauth2-microservices): spring-boot, spring-cloud, spring-security, eureka, zuul, spring-security-oauth2
- [sample-spring-cloud-contract-ci](https://github.com/piomin/sample-spring-cloud-contract-ci): spring-boot, spring-cloud, spring-cloud-contract
- [sample-spring-cloud-config-bus](https://github.com/piomin/sample-spring-cloud-config-bus)⭐: spring-boot, spring-cloud, spring-cloud-config, rabbitmq
- [sample-spring-cloud-security](https://github.com/piomin/sample-spring-cloud-security): spring-boot, spring-cloud, spring-security, vault, oauth2
- [sample-spring-cloud-pcf](https://github.com/piomin/sample-spring-cloud-pcf)⚠️: spring-boot, spring-cloud, ribbon, eureka, feign, pcf
- [sample-spring-cloud-azure](https://github.com/piomin/sample-spring-cloud-azure)️: spring-boot, spring-cloud, spring-cloud-azure, azure-spring-apps, azure-pipelines, azure-function, cosmosdb

## Quarkus

- [sample-quarkus-microservice](https://github.com/piomin/sample-quarkus-microservice)⭐: quarkus, postgres, openapi
- [sample-quarkus-microservices](https://github.com/piomin/sample-quarkus-microservices)⭐: quarkus, pact, opentelemetry, openapi
- [sample-quarkus-applications](https://github.com/piomin/sample-quarkus-applications)⭐: quarkus, graphql, virtual-threads, H2, postgres
- [sample-quarkus-serverless-kafka](https://github.com/piomin/sample-quarkus-serverless-kafka)⭐: quarkus, kafka, H2, knative, kubernetes
- [sample-quarkus-microservices-consul](https://github.com/piomin/sample-quarkus-microservices-consul)⭐: quarkus, consul, H2, spring-cloud-gateway
- [sample-quarkus-kafka-streams](https://github.com/piomin/sample-quarkus-kafka-streams)⭐: quarkus, kafka, kafka-streams, H2, openshift
- [sample-camel-quarkus](https://github.com/piomin/sample-camel-quarkus)⭐: quarkus, camel, camel-k, kubernetes, kafka, postgres

## Micronaut

- [sample-micronaut-microservices](https://github.com/piomin/sample-micronaut-microservices)⭐: micronaut, zipkin, consul, krakend, spring-cloud, eureka
- [sample-micronaut-kubernetes](https://github.com/piomin/sample-micronaut-kubernetes)⭐: micronaut, micronaut-kubernetes, mongodb, skaffold, testcontainers
- [sample-micronaut-applications](https://github.com/piomin/sample-micronaut-applications)⭐: micronaut, rx-java, jwt
- [sample-kafka-micronaut-microservices](https://github.com/piomin/sample-kafka-micronaut-microservices): micronaut, kafka, zipkin, testcontainers
- [sample-micronaut-jpa](https://github.com/piomin/sample-micronaut-jpa): micronaut, micronaut-data-jpa, postgres, testcontainers
- [sample-micronaut-security](https://github.com/piomin/sample-micronaut-security): micronaut, micronaut-security, oauth2, jwt
- [sample-kotlin-micronaut-microservices](https://github.com/piomin/sample-kotlin-micronaut-microservices): micronaut, micronaut-data-jpa, kotlin, postgres, spring-cloud-config, eureka

## Kubernetes

- [sample-istio-services](https://github.com/piomin/sample-istio-services)⭐: istio, kubernetes, minikube, spring-boot, service-mesh
- [openshift-cluster-config](https://github.com/piomin/openshift-cluster-config)⭐: openshift, argocd, helm, acm, openshift-operators
- [helm-charts](https://github.com/piomin/helm-charts)⭐: helm, kubernetes, spring-boot
- [kubernetes-config-argocd](https://github.com/piomin/kubernetes-config-argocd): argocd, kubernetes, vcluster, helm, cert-manager
- [sample-terraform-kubernetes-argocd](https://github.com/piomin/sample-terraform-kubernetes-argocd): terraform, kubernetes, argocd, sealed-secrets, olm, kafka
- [sample-argocd-liquibase-kustomize](https://github.com/piomin/sample-argocd-liquibase-kustomize): kubernetes, argocd, liquibase, kustomize
- [sample-kubernetes-cluster-api-argocd](https://github.com/piomin/sample-kubernetes-cluster-api-argocd): argocd, kubernetes, cluster-api
- [terraform-local-k8s](https://github.com/piomin/terraform-local-k8s): terraform, kubernetes, argocd, vault
- [terraform-openshift](https://github.com/piomin/terraform-openshift): terraform, openshift, kubernetes, argocd, vault
- [openshift-quickstart](https://github.com/piomin/openshift-quickstart)⭐: openshift, kubernetes, quarkus, spring-boot, kafka, knative
- [kubernetes-quickstart](https://github.com/piomin/kubernetes-quickstart)⭐: kubernetes, kafka, spring-boot, skaffold
- [course-kubernetes-microservices](https://github.com/piomin/course-kubernetes-microservices)⭐: kubernetes, kotlin, spring-boot, micronaut, jib
- [kubernetes-workshop](https://github.com/piomin/kubernetes-workshop)⭐: kubernetes, istio, spring-boot, skaffold, jib
- [hands-on-java-with-kubernetes](https://github.com/piomin/hands-on-java-with-kubernetes)⭐: kubernetes, java, spring-boot, quarkus, skaffold, jib, jkube, book

## Other Java Apps
- [sample-microservice-kumuluz](https://github.com/piomin/sample-microservice-kumuluz)⭐: kumuluzee, jee, microprofile, consul
- [sample-amqp-logging](https://github.com/piomin/sample-amqp-logging)⭐: logback, rabbitmq, spring-amqp, testcontainers 
- [sample-microservices-protobuf](https://github.com/piomin/sample-microservices-protobuf)⭐: protobuf-java, openfeign, spring-web 
- [sample-envoy-proxy](https://github.com/piomin/sample-envoy-proxy): envoy-proxy, kubernetes, spring-web
- [sample-microprofile-microservices](https://github.com/piomin/sample-microprofile-microservices): wildfly, jakartaee, microprofile, opentracing, openapi
- [sample-serverless-aws-lambda](https://github.com/piomin/sample-serverless-aws-lambda)⭐: aws-lambda, dynamodb, s3, aws-sqs, aws-sns
- [sample-eclipselink-jpa](https://github.com/piomin/sample-eclipselink-jpa)⭐: spring-boot, oracle, eclipse-link, jpa
- [sample-java-sonar](https://github.com/piomin/sample-java-sonar)⭐: java, sonar-plugin, sonarqube
- [sample-java-playground](https://github.com/piomin/sample-java-playground)⭐: java, guava, jool, streamex, java-streams
- [sample-java-new-features](https://github.com/piomin/sample-java-new-features)⭐: java, records
- [sample-java-kubemq](https://github.com/piomin/sample-java-kubemq)⭐: java, kubemq, kubernetes, skaffold, jib
- [sample-vertx-microservices](https://github.com/piomin/sample-vertx-microservices): vertx, mongodb, consul
- [sample-vertx-kafka-messaging](https://github.com/piomin/sample-vertx-kafka-messaging): vertx, kafka
- [sample-vertx-kubernetes](https://github.com/piomin/sample-vertx-kubernetes): vertx, mongodb, kubernetes
- [sample-java-concurrency](https://github.com/piomin/sample-java-concurrency)⭐: java-concurrency, virtual-threads, http-server

## Other Languages
- [web-api-example](https://github.com/piomin/web-api-example): dotnet, asp, swagger, rest-api
- [sample-react-microfrontend](https://github.com/piomin/sample-react-microfrontend): react, react-redux, redux-saga, axios
- [sample-gatling-load-tests](https://github.com/piomin/sample-gatling-load-tests): scala, gatling, postgres, spring-web, spring-data-jpa
