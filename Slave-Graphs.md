Unlike [master graphs](https://github.com/andydandy74/DynamoAutomation/wiki/Master-Graphs), slave graphs can vary significantly from each other since they contain the logic of what Dynamo is actually supposed to do with the Revit model. On an abstract level, slave graphs should always share two characteristics: all of them will 

1. **process the model in some way** and
2. **report back on their activities**.