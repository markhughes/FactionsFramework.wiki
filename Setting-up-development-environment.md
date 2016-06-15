# Setting up development environment
Having your development environment in place is easy. Simply reference FactionsFramework, make your plugin depend on FactionsFramework, and you're ready to go.

## Shading, Shadowing, FatJar, etc
You may have heard of the term Maven Shading, Gradle Shadowing, or FatJar. This is an odd way of saying "merge together two jar files". __This is not advised__. This means that you have to update your plugin every time that FactionsFramework updates. 

This could become a nuisance for server operators when they are required to update everything plugin using FactionsFramework. Also, it can cause conflicts with non-favourable consequences.  

## Maven Repository
You can reference your Buck, Gradle, or Maven projects to this Maven repository to automate dependency management.

_Coming Soon_