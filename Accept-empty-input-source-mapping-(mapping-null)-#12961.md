# Issue Description & Requirements

## Context

When designing a BPMN process in Camunda 8 to be executed through the new Zeebe workflow engine, it is possible to define variables to represent data of a process instance. 

These variables may have different scopes within a process instance depending on what activities are being used in a process definition (e.g., service task, user task, etc.).

All the child elements of a scope can observe all variables of this and higher scopes. Although, activities outside of this scope (e.g., sibling scopes) are not able to observe the variables that are defined in that scope.

The propagation of variables is also important in the context of this ticket, since when variables are merged into a process instance, each variable is propagated from the lower scopes to the higher scopes, and the input/output mappings extension allows creating new variables or customizing how variables are merged into the process instance [2].

```
PROCESS { foo }       # <foo> exists in process

TASK { foo -> body }  # <zeebe:input source="=foo" target="body" />
```

When using the input mapping to map a variable into an activity, there is no explicit way to not map a certain variable that exists in the parent scope.

```
PROCESS { body }

TASK { ? -> body }    # body should not be provided to TASK (!)
```

In order to prevent `body` from being available, it needs to be explicitly (and verbosely) mapped to `null` [2].

```
PROCESS { body }

TASK { null -> body }  # <zeebe:input source="= null" target="body" />
```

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

Therefore, this ticket aims to make the `source` attribute optional by denoting that no mapping shall take place for that variable (e.g. `FOO`).

# Source code files


# Design of the fix


# Fix source code

The required change is only focused on the Zeebe workflow engine. So going through the steps:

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

2. Adaptation of the BPMN engine to support the deployment

Last, when a BPMN is being deployed, there are a couple of validations to be performed by the `ZeebeRuntimeValidators` class, and one of them was to check that a `ZeebeInput` instance can not have an empty string. So, based on the previous changes and the intended outcome, it was removed.

<p align="center">
    <img src="https://github.com/user-attachments/assets/3e148ca1-b0b9-464b-b49e-6ae53b653831" height="415">
</p>

# Submit the fix

- https://github.com/camunda/camunda/pull/29986

# References

- [1] https://docs.camunda.io/docs/8.7/components/concepts/variables/
- [2] https://github.com/camunda/camunda/issues/11163
- [3] https://docs.camunda.org/manual/7.19/user-guide/process-engine/variables/#input-output-variable-mapping
- [4] https://docs.camunda.io/docs/8.7/components/modeler/feel/what-is-feel/
