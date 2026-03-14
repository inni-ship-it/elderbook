---
name: create-project-structure
description: Use when the user wants to create, scaffold, or initialize the structure for the project. Triggers on requests like "create a quarkus app", "scaffold a new project", "init quarkus", or "new java project".
argument-hint: [artifact-id]
---

# Quarkus Project Initializer

You are helping the user scaffold a new Quarkus application.

## Gather required information

Before running any commands, determine the following. Use project context (pom.xml, directory names, CLAUDE.md) to infer values when possible. **Ask the user for anything you cannot confidently deduce.**

| Parameter | Flag | How to infer |
|-----------|------|-------------|
| **Group ID** | `-DprojectGroupId` | Look at existing `pom.xml` files for `<groupId>`, or ask the user (e.g. `com.example`) |
| **Artifact ID** | `-DprojectArtifactId` | Use `$ARGUMENTS` if provided, otherwise ask |
| **Extensions** | (added after creation) | Ask what the app needs: REST API, database, messaging, etc. Suggest common ones based on the user's description |

## Common extensions to suggest

When the user describes what they want to build, suggest relevant extensions:

- **REST API**: `quarkus-rest`, `quarkus-rest-jackson`
- **Database**: `quarkus-hibernate-orm-panache`, `quarkus-jdbc-postgresql` (or `-mysql`, `-h2`)
- **Reactive**: `quarkus-rest-reactive`, `quarkus-hibernate-reactive-panache`
- **Messaging**: `quarkus-smallrye-reactive-messaging-kafka`, `quarkus-smallrye-reactive-messaging-amqp`
- **Health/Metrics**: `quarkus-smallrye-health`, `quarkus-micrometer`
- **OpenAPI**: `quarkus-smallrye-openapi`
- **Security**: `quarkus-oidc`, `quarkus-security-jpa`
- **Testing**: `quarkus-junit5`, `io.rest-assured:rest-assured`
- **Dev experience**: `quarkus-devtools`, `quarkus-container-image-docker`

## Steps

1. **Confirm inputs** — present the group ID, artifact ID, and suggested extensions to the user before proceeding.

2. **Create the project** — run:
   ```
   mvn io.quarkus.platform:quarkus-maven-plugin:create \
     -DprojectGroupId=<group-id> \
     -DprojectArtifactId=<artifact-id> \
     -Dpath=.
   ```

3. **Add extensions** — for each extension the user wants, run inside the newly created project directory:
   ```
   mvn quarkus:add-extension -Dextensions="<extension-name>"
   ```
   You can add multiple extensions in one command by comma-separating them:
   ```
   mvn quarkus:add-extension -Dextensions="quarkus-rest,quarkus-rest-jackson,quarkus-smallrye-openapi"
   ```

4. **Verify** — run `mvn quarkus:dev` or `mvn compile` to confirm the project builds.

5. **Summarize** — tell the user what was created and how to run it (`mvn quarkus:dev`).
