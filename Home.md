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

## GitHub integration

#### GitHub CommitStatus Integration:

1) Go to https://github.com/settings/tokens
2) Click "Generate new token"
3) Name it "YOURNAME-github" and select the following scopes: repo, admin:repo_hook, admin:org_hook
4) Click on "Generate token" and copy the code
5) Go to https://ci.codemc.org/job/YOUR_ORG_NAME/
6) Click Configure and under the "Projects" click the "Add" button next to the "Credentials" field.
7) A drop down menu will open, click your org name.
8) Enter your username and paste the token as password, then click "Add".
9) Select the credentials in the drop down menu.
10) Click "Save"

#### GitHub AutoBuild Integration:

1) Go to https://github.com/organizations/YOUR_ORG_NAME/settings/hooks
2) Click "Add webhook"
3) Put https://ci.codemc.org/github-webhook/ as the Payload URL
4) Under the "Which events would you like to trigger this webhook?" category, select "Let me select individual events" and then enable the "Pull requests", "Pushes" and "Repositories" events.
5) Click on "Add webhook"



## NMS repository
We are currently providing a Maven repository containing variuos NMS artifacts (spigot/craftbukkit).
If you want to use it, please add the following code to your POM repositories section:
```xml

        <repository>
            <id>nms-repo</id>
            <url>https://repo.codemc.org/repository/nms/</url>
        </repository>
```
