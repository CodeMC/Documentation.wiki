## CommitStatus Integration
1. Go to https://github.com/settings/tokens
2. Click `Generate new token`
3. Give the token a matching name (i.e. `CodeMC-CommitStatus`) and grant the below scopes:
    - `repo`
    - `admin:repo_hook`
    - `admin:org_hook`
4. Click on `Generate token` and copy the generated code.
5. Go to https://ci.codemc.io/job/:yourOrgName (Replace `:yourOrgName` with your (organisation's) name)
6. Click on `Configure` and under Projects click the `Add` button right next to the `Credentials` field.
7. A drop-down menu will open. Click your org name.
8. Enter your username and paste the token as password, then click `Add`.
9. Select the credentials in the drop-down menu.
10. Click `Save`.

## AutoBuild Integration
### Organisations
1. Go to https://github.com/organiuations/:yourOrgName (Replace `:yourOrgName` with your organisation's name).
2. Click `Add Webhook`
3. Put https://ci.codemc.io/github-webhook/ as the Payload URL.
4. Under `Which events would you like to trigger this webhook?` select `Let me select individual events` and enable the below options:
    - `Pull requests`
    - `Pushes`
    - `Repositories`
5. Click `Add Webhook`

### Repositories
1. Go to https://github.com/:userOrOrgName/:repository/settings/hooks (Replace the `:values` with the right info)
2. Click `Add webhook`
3. Put https://ci.codemc.io/github-webhook/ as the Payload URL.
4. Under `Which events would you like to trigger this webhook?` select `Let me select individual events` and enable the below options:
    - `Pull requests`
    - `Pushes`
5. Click `Add Webhook`