## Pages
- [[FAQ]] - Common questions around CodeMC
- [[GitHub Integrations]] - How to integrate CodeMC into GitHub
- [[How to create a Gradle Job]] - No description needed
- [[How to create a Maven Job]] - Also no description needed

## NMS repository
We currently provide a Maven repository containing various NMS artifacts (Spigot/CraftBukkit).
If you want to use it, add the following code to your POM in the repositories section:
```xml
<repository>
    <id>nms-repo</id>
    <url>https://repo.codemc.io/repository/nms/</url>
</repository>
```
