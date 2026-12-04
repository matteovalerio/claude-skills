---
name: repo-mapper
description: "Create a structured documentation for agents in .md files. The documentation will cover all the flows."
---

# Purpose

Ask the user where to create the documentation. The purpose is to create a structured documentation that will be consumed by agents that will work on this repo. Don't write code or try to fix anything: explore, analyze, verify and document.

## Structure of the documentation

- CLAUDE.md
- architecture/
- data/
- gotchas/
- operations/
- overview/
- pipeline/
- results/

Each folder will have an index.md file that will be used as router for each consumer.

## CLAUDE.md

The purpose of the CLAUDE.md is to redirect the agent that will use this to the most useful document. It is the entrypoint and mapper for the agents that will consume the documentation.

## architecture/

In this folder there will be a file for each architectural pattern found in the project as:

- cloud infrastructure (aws cdk or cloudformation, azure, google cloud etc.)
- coding patterns
- config/env load
- http/proxies
- architectural patterns on the project (framework, lambdas, ecc)

## overview/

- glossary: meaning of the names used in the repo
- purpose: what is the meaning of this project from a high level perspective
- repo-layout: how the project is structured. This is the map for finding a relevant file.
- timeline: relevant modifications from git history

## gotchas/

- known-issues: verified and not assumed issues. Ask the user to launch any command (aws cli, sql...) to verify your findings.
- open-questions: what seems an assumption but it wasn't possibile to verify it nor the user knows.
- problems-report: lists of problems from known-issues categorized by gravity (highest, high, medium, low), state (open, in progress, done, won't fix) and with links to all the relevant files that verifies the statement.

## operations/

Each file contains all the operations asked to the user grouped by domain (i.e, cloudwatch queries, sql queries, alerts, local run..)
Each operation is structured as follows:

- what: the raw operation (the sql query, the cloudwatch query, the aws cli command..)
- who: who did execute it
- when: timestamp
- where: dev, staging, prod, local
- link to the result file in results/

## pipeline/

There will be a file for each main flow of the application. In case of a backend, find a pattern in the lifecycle of the resources (how a resource is created, updated, read, listed, deleted, archived).

## data/

- Main schemas
- db schemas if any
- main resource states if any
- state-machine: who moves from state A to B for each resource
- \*-json: if there is any unstructured data, document the purpose, the main fields and all the possible variants
- configuration: if there is a configuration file, table or resource. How it is structured and the meaning of each field.
- persistence: if there is a persistent object storage, what is its purpose, how is it accessed and what it contains
- db snapshot: DB timezone, duplication ratio, row counts per table/state (if a DB is present)

## results/

The results of each operation asked by the agent to the user. Ask the user to keep consistent the file naming (i.e, operations/operationA1.sql -> results/operationsA1.csv)
