[discord]: https://discord.gg/AGcFMu6
[settings]: https://github.com/settings/connections/applications/2debe3b061b244423bf5

## How could I get my Project added to CodeMC?
Please join our [Discord server][discord] as we're always looking for more people joining our community.  
Make sure that your project is also open source and that you provided your GitHub username.

## My project is not Minecraft oriented. Can I still join?
Yes. We welcome all open source projects right now.

## I can't access my organization's folder or any jobs configuration, what should I do?
Make sure you've granted access to your organization while performing the first login.  
Please head over to your [GitHub connection Settings][settings] and grant access to the organization(s) needed.

## How do I deploy my Maven artefact to the repository?
When using maven, add the following code to your `pom.xml`:  
```xml
<distributionManagement>
    <repository>
        <id>codemc-releases</id>
        <url>https://repo.codemc.io/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>codemc-snapshots</id>
        <url>https://repo.codemc.io/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

Alternatively, could you also upload your project without the above code and from the Maven goals command line.  
Example:  
```
clean install org.apache.maven.plugins:maven-deploy-plugin:2.8.2:deploy -DaltSnapshotDeploymentRepository=codemc-snapshots::default::https://repo.codemc.io/repository/maven-snapshots/ -DaltReleaseDeploymentRepository=codemc-releases::default::https://repo.codemc.io/repository/maven-releases/
```