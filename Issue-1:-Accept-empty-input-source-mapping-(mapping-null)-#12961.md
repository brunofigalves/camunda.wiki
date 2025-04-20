# The issue

The issue can be found at https://github.com/camunda/camunda/issues/11163, and it is a request for a feature to add the ability to fetch local variables at the Business Process Model and Notation (BPMN) activity level only (disable shadowing from parent scopes). Since this might be a complex topic for those that are not acquainted with the realm of BPMN this section provides some additional context.

When designing a BPMN process in Camunda 8 to be executed through the new Zeebe workflow engine, it is possible to define variables to represent data of a process instance. 

These variables may have different scopes within a process instance depending on what activities are being used in a process definition (e.g., service task, user task, etc.).

All the child elements of a scope can observe all variables of this and higher scopes. Although, activities outside of this scope (e.g., sibling scopes) are not able to observe the variables that are defined in that scope.

The propagation of variables is also important in the context of this ticket, since when variables are merged into a process instance, each variable is propagated from the lower scopes to the higher scopes, and the input/output mappings extension allows creating new variables or customizing how variables are merged into the process instance [2].

```
PROCESS { foo }       # <foo> exists in process

TASK { foo -> body }  # <zeebe:input source="=foo" target="body" />
```
<p align="center">Code Snippet 1 - Example of BPMN using input mapping to map a variable from a parent scope.</p>


When using the input mapping to map a variable into an activity, there is no explicit way to not map a certain variable that exists in the parent scope.

```
PROCESS { body }

TASK { ? -> body }    # body should not be provided to TASK (!)
```
<p align="center">Code Snippet 2 - Example of BPMN using input mapping to exemplify when a mapping of a variable from a parent scope is not intended.</p>


In order to prevent `body` from being available, it needs to be explicitly (and verbosely) mapped to `null` [2].

```
PROCESS { body }

TASK { null -> body }  # <zeebe:input source="= null" target="body" />
```
<p align="center">Code Snippet 3 - Example of BPMN input mapping when source is null.</p>


However, from the modeling side, this workaround is very verbose, as there is no other way to prevent a variable from the parent scopes from being provided in a child scope.

## Desired solution

One of the possible solutions is to allow empty input mappings as already supported by Camunda 7 [3]. However, this is not yet supported by Camunda 8, where it is not possible to have an input mapping without specifying the `source` attribute.

```xml
    <bpmn:serviceTask id="Activity1">
      <bpmn:extensionElements>
        <zeebe:ioMapping>
          <zeebe:input target="FOO" />
        </zeebe:ioMapping>
        <zeebe:taskDefinition type="task" />
      </bpmn:extensionElements>
    </bpmn:serviceTask>

```
<p align="center">Code Snippet 4 - Example of BPMN service task using input mapping.</p>


Therefore, this ticket aims to make the `source` attribute optional by denoting that no mapping shall take place for that variable (e.g. `FOO`).

# Requirements

>As a BPMN modeler
>
>I want to explicitly define which variables are mapped to the local scope and prevent unwanted variables from being inherited from the parent scopes
>
>So that I can avoid unintended variable propagation without relying on verbose workarounds like mapping to null

# Design of the fix

Since this issue is only focused on the BPMN engine, it means that all changes will be perfomed within the Zeebe BPM Engine. That said, the following three different modules need to be adapted:

- `bpmn-model`
- `engine`
- `expression-language`

<p align="center">
    <img src="https://github.com/user-attachments/assets/bad80f5f-e755-4fc9-9f5d-71d22d848123" height="100">
    <p align="center">Figure 1 - Zeebe modules dependencies.</p>
</p>

Going by steps:

1. At the `bpmn-model` level, it is required to adapt the `ZeebeInput` model in order to make the `source` attribute optional, and provide a new way of creating a `ZeebeInput` instance through the `ZeebeVariableMappingBuilderImpl` when source is not required

![BPMN Model](http://www.plantuml.com/plantuml/png/fL6z2i8m4Dxp51cLOX-WY5Gt1oV5mIrDFqiWZU5o6LHyTsEBqdPHCCEHW-_dlhioi2AEhHN2E0QTbOOy0HMEYeogBC9EUMzSiud6rY1v5pAzxFR2R9sFF4iA3RYGUwQ4cuj7Xn3QgX36McEfRUkjDAcWXUFml-tGiiDq3ZtpdeAoqG-v29T86cjEj2eo2ldvBdkfrOJG6_rEo0YD2McPXwl7hBtKiEyKnMxGTID_sq-UKvwl9faAgGcA8KG9Lx-kzmG0)
<p align="center">Figure 2 - Classes of the BPMN model where changes are required.</p>

2. At the `engine` level, it is required to adapt the parsing of the BPMN itself, evaluating if the `source` attribute is present; if not, the implied `null` mapping must be supported by the `expression-language` module

![Proxy Pattern](http://www.plantuml.com/plantuml/png/xLLTIyCm57tlhyYZejiFAAFg_01X7w9pWYzorzsEG9gKcqGKsNytQPgkEZz1n0S7W-IUqtjESi_MGss0Z2r5akG2j6Pp80uBWMEeAYvNCmAf2qKb4djAcFlicLWwbvKr3K_lyEukPSTA2CmDLt9mmF31e5ngTekuY9spVLUk2BLsd178bOKLfknqgxPRo_QC-WsfTP9mQP0AoB53Y6TVeTaKTtPJTcN82RHWlBq9bEZXQULjWHW4NXQ8N5yPC3ptZ8LI0a56O0w2BxVghlCPS649nqxQ6Ur8ltHy3yA2rxn4RONvac-kc-RVqes46o1PJyL18wxDOEEXWRAMEtkiwXR1dDyraL93MnH87ZlXv8OPzks3GVCDzM6mwv7XA-SJMov2ox1gWHDBjRrQhLctu0KIL_K4mchp51YSyJ3MMoLn6Gijmv--lONkCR8Nb6aHph2viHYETVmHJgmGdV3niX9OeZIw4ydzzuRzfEjmhNkJyz7T_6XqVPgoQwcXmCwbzgWTmVOu_c3AFm_gVmv_B8UUvSEOVF0owFVxvBxPgwocB2TqXfBaqFqD-_VACm00)
<p align="center">Figure 3 - Classes of the BPMN parsing engine where changes are required.</p>

3. Still at the the `engine` level, it is required to change the deployment validations since the `source` is now optional for input mapping

![Proxy Pattern](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuKhEIImkLeXAJKrA3IhDAydCJGrBpCbCIIp9BofMgEPI089geEAIpEHQxVJK4eIaHcf5GL5gSN5cVfvFObvwQM9wgfM2AuQOZW92NK1HVZAGbL-4h10kgCbLo-MGcfS2SXK0)
<p align="center">Figure 4 - Classes of the BPMN deployment engine where changes are required.</p>


# Source code files

The source files modified on this issue were:
- `ZeebeVariablesMappingBuilder.java`
- `ZeebeInputImpl.java`
- `VariableMappingTransformer.java`
- `ZeebeRuntimeValidators.java`
- `NullExpression.java`

Unit tests:
- `ZeebeInputTest.java`
- `ZeebeRuntimeValidationTest.java`
- `ActivityInputMappingTest.java`
- `VariableMappingTransformerTest.java`

# Fix source code

Going through the previous steps defined in the design section:

1. Changing the BPMN model

This was the very first change by adapting the `ZeebeInputImpl` class to make the source attribute not required and add a new method to the `ZeebeVariablesMappingBuilder` interface to support this new way of creating input instances without passing the `source` and make it null by default

<p align="center">
    <img src="https://github.com/user-attachments/assets/a3b0118b-26ea-42e2-a377-05c6581991b6" height="250">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/1ab90ea9-5ea7-43e6-a8a5-65837488c892" height="263">
</p>

At the end of this step, the unit tests were adapted to cope with these changes.

2. Adaptation of the BPMN engine to support the model

In this step, it was necessary to ensure that the engine could cope with the changes performed on the model module. So, the `VariableMappingTransformer` was adapted to perform a conditional logic when the `source` attribute does not exist and map it internally to a `NullExpression` instance.

The `NullExpression` class intends to represent a null expression in Friendly Enough Expression Language (FEEL) [4].

<p align="center">
    <img src="https://github.com/user-attachments/assets/a51bbf43-6731-4734-a4d8-2e1aa29ade99" height="510">
</p>

<p align="center">
    <img src="https://github.com/user-attachments/assets/fe3cd649-4302-49e8-8a31-50a960c9aa55" height="500">
</p>

At the end of this step, the unit tests were adapted to cope with these changes.

3. Adaptation of the BPMN engine to support the deployment

Last, when a BPMN is being deployed, there are a couple of validations to be performed by the `ZeebeRuntimeValidators` class, and one of them was to check that a `ZeebeInput` instance can not have an empty string. So, based on the previous changes and the intended outcome, it was removed.

<p align="center">
    <img src="https://github.com/user-attachments/assets/3e148ca1-b0b9-464b-b49e-6ae53b653831" height="415">
</p>

# Submit the fix

The following pull request was submitted on the Camunda 8 GitHub project:
- https://github.com/camunda/camunda/pull/29986

It is worth mentioning that the Camunda team provided good support during the development phase. All the raised questions were answered, and they helped me through the implementation. At the final stage, we struggled to get the PR merged because of the CI pipelines where many checks are performed to ensure the code quality, branching strategy, and so forth, but we got it merged. Thus, this feature will be released in the 8.8 version, and there are some chances to backport it to previous Zeebe versions.

# References

- [1] https://docs.camunda.io/docs/8.7/components/concepts/variables/
- [2] https://github.com/camunda/camunda/issues/11163
- [3] https://docs.camunda.org/manual/7.19/user-guide/process-engine/variables/#input-output-variable-mapping
- [4] https://docs.camunda.io/docs/8.7/components/modeler/feel/what-is-feel/
