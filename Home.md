Welcome to the [TeamCity investigations auto assigner](https://github.com/JetBrains/teamcity-investigations-auto-assigner) wiki!

When the plugin is installed, the Investigations Auto Assigner [build feature](https://confluence.jetbrains.com/display/TCDL/Adding+Build+Features) appears in the build configuration settings. 

Add the build feature to your configuration to enable investigations auto-assignment. You can optionally specify the TeamCity username of the default responsible user whom investigations will be assigned to for cases when it is not clear whose changes actually broke the build.
 
Automatic assignment of investigations is based on [these heuristics](https://github.com/JetBrains/teamcity-investigations-auto-assigner/wiki/Heuristics-Overview).