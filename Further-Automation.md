**The [samples](https://github.com/andydandy74/DynamoAutomation/tree/master/samples) section contains examples for all of the methods desribed below except the usage of the Windows Task Scheduler.**

##Custom Config Files
Creating and parsing your own configuration files is actually quite easy. It will help you minimise the number of inputs to a single input that reads a custom-made configuration file. Those config files can be simple text files that include attribute-value pairs, like so:

> ModelDir=C:\temp\DynamoAutomation\revit_models\dir1   
> GraphPath=C:\temp\DynamoAutomation\slave_graphs\CountWalls_R2016_withConfig.dyn   
> RevitVersion=2016   
> OutputDir=C:\temp\DynamoAutomation\output   
> JournalFileName=DynamoJournalFile   
> ReportFileName=AutomatedReport   
> JournalOverwrite=1

##Working with Presets
Presets were introduced with Dynamo 0.8.2. You can think of presets as something that is analogous to family types in Revit as they let you **store different sets of default values for a group of nodes**. To create a new preset, follow these simple steps:
* Make sure that all your input nodes are laid out in such a way that it is easy to select them as a group.
* Make sure that all your input nodes are set to the desired values.
* Select all relevant input nodes.
* Choose ```Edit > Presets > Create Preset From Selection``` (or simply press ```Ctrl + T```).
* Name your preset.
When you open a Dynamo graph that contains presets you can bring up the values of a given preset by choosing ```Edit > Presets > Restore Preset > NAME_OF_YOUR_PRESET```. It is currently not possible to edit a preset, but choosing  ```Edit > Presets > Delete Preset > NAME_OF_YOUR_PRESET``` lets you delete a specified preset from the list of stored presets. There is also no way to preview the node values of a preset other than restoring that preset and examining the respective nodes.

DynamoAutomation includes three nodes that facilitate the batch-creation of presets:
- ```Presets.ByWorkspacePathAndSliderNames```: Creates Presets of all possible combinations of any given ```Integer Slider``` values within a Dynamo workspace and adds them to the original workspace file.
- ```Presets.ByWorkspacePathSliderNamesAndNewPath```: As above, except that it creates a new separate Preset file
- ```Presets.Clear```: Removes all Presets from a given workspace file.

Since this approach stores the data directly in the graph it may be considered superior to working with custom configuration files. In the end, it's probably a matter of taste and how you want to maintain your automation scenarios. Note that while you can use presets in both Dynamo Sandbox and the Revit addin, **presets currently cannot be triggered in the Revit addin** so you might want to use presets with master slaves and configuration files with slave scripts.