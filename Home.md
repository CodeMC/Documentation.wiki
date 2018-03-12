# Welcome to the CodeMC wiki!

## FAQ:

**I would like to add a build job to jenkins, what should I do?**<br>
Just get in touch, we'd love to expand our community.

**I have a non Minecraft-related project, can i join anyway?**<br>
Yes, at the moment we accept off-topic projects.

**I don't have access to my organization folder and jobs configuration, how to fix that?**
You probably didn't grant access to your organization while performing the first login.
Please go to [https://github.com/settings/connections/applications/2debe3b061b244423bf5](https://github.com/settings/connections/applications/2debe3b061b244423bf5) and grant access to the organization/s.

**How do I deploy my build Maven artifact to the repository?**<br>
Add the following code to your pom file:
```xml
    <distributionManagement>
        <snapshotRepository>
            <id>codemc-snapshots</id>
            <url>https://repo.codemc.org/repository/maven-snapshots/</url>
        </snapshotRepository>
        <repository>
            <id>codemc-releases</id>
            <url>https://repo.codemc.org/repository/maven-releases/</url>
        </repository>
    </distributionManagement>
```
If you don't want to modify your POM you can define the destination repository from the Maven goals command line, like this:
```
clean install org.apache.maven.plugins:maven-deploy-plugin:2.8.2:deploy -DaltSnapshotDeploymentRepository=codemc-snapshots::default::https://repo.codemc.org/repository/maven-snapshots/ -DaltReleaseDeploymentRepository=codemc-releases::default::https://repo.codemc.org/repository/maven-releases/
```

## NMS repository
We are currently providing a Maven repository containing variuos NMS artifacts (spigot/craftbukkit).
If you want to use it, please add the following code to your POM repositories section:
```xml

        <repository>
            <id>nms-repo</id>
            <url>https://repo.codemc.org/repository/nms/</url>
        </repository>
```
