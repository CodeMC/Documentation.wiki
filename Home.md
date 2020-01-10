## FAQ:

**I would like to add a build job to Jenkins, what should I do?**<br>
Get in touch via [Discord](https://discord.gg/AGcFMu6), we'd love to expand our community.

**I have a non Minecraft-related project, can i join anyway?**<br>
Yes, at the moment we accept projects unrelated to Minecraft.

**I don't have access to my organization folder and jobs configuration, how to fix that?**<br>
You probably didn't grant access to your organization while performing the first login. Please go to [the GitHub connection settings](https://github.com/settings/connections/applications/2debe3b061b244423bf5) and grant access to the organization(s) needed.

**How do I deploy my build Maven artifact to the repository?**<br>
If you are using Maven, add the following code to your POM file:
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
If you don't want to modify your POM, you can define the destination repository from the Maven goals command line. Here's an example
```
clean install org.apache.maven.plugins:maven-deploy-plugin:2.8.2:deploy -DaltSnapshotDeploymentRepository=codemc-snapshots::default::https://repo.codemc.io/repository/maven-snapshots/ -DaltReleaseDeploymentRepository=codemc-releases::default::https://repo.codemc.io/repository/maven-releases/
```

## GitHub integrations
#### GitHub CommitStatus Integration:
1) Go to https://github.com/settings/tokens
2) Click "Generate new token"
3) Name it "YOURNAME-github" and select the following scopes: repo, admin:repo_hook, admin:org_hook
4) Click on "Generate token" and copy the code
5) Go to https://ci.codemc.io/job/YOUR_ORG_NAME/
6) Click Configure and under the "Projects" click the "Add" button next to the "Credentials" field.
7) A drop down menu will open, click your org name.
8) Enter your username and paste the token as password, then click "Add".
9) Select the credentials in the drop down menu.
10) Click "Save"

#### GitHub AutoBuild Integration:
##### Organizations
1) Go to https://github.com/organizations/YOUR_ORG_NAME/settings/hooks
2) Click "Add webhook"
3) Put https://ci.codemc.io/github-webhook/ as the Payload URL
4) Under the "Which events would you like to trigger this webhook?" category, select "Let me select individual events" and then enable the "Pull requests", "Pushes" and "Repositories" events.
5) Click on "Add webhook"
##### Repositories
1) Go to https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/settings/hooks
2) Click "Add webhook"
3) Put https://ci.codemc.io/github-webhook/ as the Payload URL
4) Under the "Which events would you like to trigger this webhook?" category, select "Let me select individual events" and then enable the "Pull requests", "Pushes" and "Repositories" events.
5) Click on "Add webhook"

## NMS repository
We currently provide a Maven repository containing various NMS artifacts (Spigot/CraftBukkit).
If you want to use it, add the following code to your POM in the repositories section:
```xml
<repository>
    <id>nms-repo</id>
    <url>https://repo.codemc.io/repository/nms/</url>
</repository>
```
