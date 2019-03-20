> This article will help you to preform seamless pre-chat info submission

## Skip Prechat form

In order to skip the prechat, add the following implementation:

```Java
BoldAccount boldAccount = new BoldAccount(bold api key)
boldAccount.skipPrechat();
```

## Adding Department as extra data

While skippping the prechat, the department is the agent's default department.
In order to set another deparment, add the following at the BoldAccount creation:

```Java
boldAccount.addExtraData(new Pair<>(VisitorDataKeys.Department, bold department code));
```