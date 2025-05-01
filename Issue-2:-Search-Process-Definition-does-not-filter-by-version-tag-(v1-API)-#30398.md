# The Issue

The explored issue can be found [here](https://github.com/camunda/camunda/issues/30374), and it is a bug regarding the api. More specifically, this bug occurs when calling the `/v1/process-definitions/search` endpoint while using a `versionTag` filter, making it so that the filter is ignored in the search process.

At the moment the issue was created, calling the api with a `versionTag` filter would return process definitions, despite having different version tags. The intended behavior would be that the call returns only process definitions with the filtered version tag.

## Desired solution

The suggested solution was to add a filter for `versionTag` in the method `buildFiltering`, where the filter for the search is created, in files `ElasticsearchProcessDefinitionDao` and `OpensearchProcessDefinitionDao`.

# Requirements

>As a user
>
>I want to be able to fetch a process definition based on their version tag

# Design of the fix

In BPMN, a process is a sequence of activities leading from some defined triggering event to one or more possible end states. The class `ProcessDefinition` includes information about a process, such as `name`, `version`, `bpmnProcessId`, `tenantId`, and `versionTag`, which is the attribute that this issue revolves around. The classes `ElasticSearchDao` and `OpensearchSearchableDao` include methods for searching objects, in the context of this issue, process definitions (`buildQueryOn` for Elasticsearch `search` for Opensearch). Those methods use a method `buildFiltering`, present in the classes `ElasticsearchProcessDefinitionDao` and `OpensearchProcessDefinitionDao`. This method takes in a query and builds a Elasticsearch/Opensearch query containing the filters defined in the input query.

<p align="center">
    <img src="https://github.com/user-attachments/assets/2be568c4-af78-4afe-90dd-340d726f87be">
    <p align="center">Figure 1 - ProcessDefinitionDao class diagram.</p>
</p>

In this issue, for both `ProcessDefinitionDao`s, a `versionTag` filter was not taken into account in the `builFiltering` method for the construction of the final query. As such, any filter for `versionTag` included on the initial query would be disregarded. To fix this, the `versionTag` filter was included in both processes, allowing for the methods to identify the parameter in their filter.

# Source code files

The source files modified on this issue were:

- `ElasticsearchProcessDefinitionDao.java`
- `OpensearchProcessDefinitionDao.java`

Unit tests:

- `ElasticsearchProcessDefinitionDaoTest.java`
- `OpensearchProcessDefinitionDaoTest.java`

Integration tests:

- `ProcessDefinitionDaoIT.java`

# Fix source code

The following changes were made in order to solve this issue:

1. Adding a filter for `versionTag` in `buildFiltering` in `ElasticsearchProcessDefinitionDao` and `OpensearchProcessDefinitionDao`, respectively.

<p align="center">
    <img src="https://github.com/user-attachments/assets/b7ca615d-6d18-46ed-9a5f-48a22a7acdeb">
    <p align="center">Figure 2 - Changes applied to Elasticsearch method.</p>
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/1a7e06a5-3aaf-4cd0-85b4-ef3312f56d72">
    <p align="center">Figure 3 - Changes applied to Opensearch method.</p>
</p>


2. Adding unit tests to verify the applied changes.

<p align="center">
    <img src="https://github.com/user-attachments/assets/f9cc9923-25c6-4ea8-981f-d3583935074b">
    <p align="center">Figure 4 - Test added for ElasticSearch.</p>
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/722e22af-0d8e-4ad7-9ddf-e16acf61ab8d">
    <p align="center">Figure 5.1 - Test added for Opensearch.</p>
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/35c85556-ad5e-47b6-8187-2cf82da1ac90">
    <p align="center">Figure 5.2 - Test added for Opensearch.</p>
</p>

3. Adding a integration test, first by adding version tags to the tested objects, and then creating a test to verify the changes.

<p align="center">
    <img src="https://github.com/user-attachments/assets/defa833f-da49-4b1c-96a4-6d0ecd508ca8">
    <p align="center">Figure 6.1 - Changes made to objects in "ProcessDefinitionDaoIT".</p>
</p>


<p align="center">
    <img src="https://github.com/user-attachments/assets/a9ce1fad-c262-4ad0-9f60-e8b1e3d258eb">
    <p align="center">Figure 6.2 - Integration test added to "ProcessDefinitionDaoIT".</p>
</p>

# Submit the fix

After fixing the issue, a pull request was opened on the project's GitHub and can be found [here](https://github.com/camunda/camunda/pull/30398). After some quick feedback from the Camunda team, some requested changes were made and a new integration test was added, and the pull request was accepted. Although the changes were accepted, the pull request has not been merged yet, due to some issues in the CI pipeline that don't stem from the pull request's changes.

# References

- https://github.com/camunda/camunda/issues/30374
- https://github.com/camunda/camunda/blob/main/CONTRIBUTING.md