# Welcome to the jemma-remote-binding wiki!

## JEMMA remote binding (JRC) architecture
The JEMMA remote binding provides a preliminary approach toward its complete integration inside OpenHAB and the eclipse smarthome ecosystem. In order to fit into the eclipse smarthome architecture each JEMMA gateway has been molded as a Bridge entity that offers a way to access every appliance it manages. Each type of appliance has its own ThingHandler

![](https://raw.githubusercontent.com/wiki/ismb/jemma-remote-binding/Jemma-binding.png)

## Setting up the JRC
Make sure to have an OpenHAB environment up and running otherwise setup a new one following [this guide](https://github.com/openhab/openhab-distro/blob/master/docs/sources/development/ide.md). If you haven't already one, set up a JEMMA GW following [this guide](https://github.com/ismb/jemma/wiki/Running-JEMMA-release-with-a-FlexKey).
1. Clone this repository into one folder local to your machine or add a new Git repository inside your Eclipse IDE.
2. From within the Eclipse IDE import the project into the OpenHAB workspace.
3. Inside


