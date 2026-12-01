# Azure setup for staff

This guide covers everything staff must do in Azure for the **Continuous
Deployment to Azure Container Apps** lab. Students never run anything in this
folder. All of the cohort's use of Azure is kept in one resource group, which
is deleted at the end of the module.

> **`provision.sh` was dry run on 2026-12-01** (Azure side only: shared parts,
> apps, identities, federated credentials, role assignments, and a rerun on an
> existing group). A GitHub workflow logging in and deploying has **not** yet
> been tested, so the `join/action` question in step 4 is still open.

## At a glance

| When | What | Time needed |
|---|---|---|
| Several weeks before the CD lab | Confirm you have the Azure permissions (step 1) | Depends on IT |
| Before the dry run | Install the tools and publish a placeholder image (steps 2 and 3) | 30 minutes |
| At least a week before the CD lab | Dry run with one test student (step 4) | 1 hour |
| Before the CD lab | Collect student details, provision, hand out settings (steps 5 to 7) | 30 minutes plus about a minute per student |
| During the CD lab | Help with failures (see Troubleshooting) | |
| After the module | Tear everything down (step 8) | 5 minutes |

## How access works

| Who | What they can do | How |
|---|---|---|
| A student's GitHub repository, `main` branch only | Update and read **that student's own** Container App | A managed identity with a federated credential, and Contributor on that one app |
| A student's own university account (optional) | Look at the resource group in the portal | Reader on the resource group |
| Staff | Everything in the resource group | Owner on the resource group |

What this means:

- **No student holds a password, key or client secret for Azure.** The values
  they are given (client ID, tenant ID, subscription ID, resource names) only
  identify things. They are safe to email or post on Moodle.
- **A student cannot create resources,** so the cost is limited to what
  `provision.sh` creates. Each student gets one app with 0.25 vCPU and 0.5 GiB,
  at most one replica, which scales to zero when idle.
- **A student cannot touch another student's app.** Their identity has no
  rights on it.
- **Only `main` can deploy.** Workflows on pull request branches cannot,
  because the federated credential matches only `refs/heads/main`.
- **Nothing is left behind in Entra ID.** The identities are user-assigned
  managed identities inside the resource group, not app registrations, so
  `teardown.sh` removes them along with everything else.

## Step 1 - Confirm your Azure permissions

Do this first. It is the step most likely to need somebody else.

You need a subscription where you hold **Owner**, or **Contributor plus User
Access Administrator**, on the subscription or on the resource group the
script will create. The script creates role assignments and federated
credentials, which ordinary Contributor rights do not allow.

Ask IT to confirm that, in your subscription, you can:

- create resource groups, Container Apps environments and Log Analytics workspaces
- create user-assigned managed identities and federated credentials on them
- create role assignments, including assigning Reader to student accounts
- use the region `uksouth`, or name another region that has Container Apps quota

## Step 2 - Install the tools

- **Azure CLI.** Install it, open a new Git Bash window, then sign in and choose the subscription:

  ```bash
  az login
  az account set --subscription "<subscription name or id>"
  az account show --query "{name:name, id:id}" --output table
  ```

- **Git Bash.** The scripts are Bash. The script installs the `containerapp`
  CLI extension itself.
- **Register the Container Apps provider** once per subscription (already done
  on Azure Monthly SoAC, 2026-12-01):

  ```bash
  az provider register --namespace Microsoft.App --wait
  ```

## Step 3 - Publish a placeholder image

Each student's app needs an image to run before their first deployment
replaces it. It must be public and must listen on port 3000. The reference
build of this repository is ideal.

1. Push this repository to a GitHub repository of your own, for example
   `<you>/notes-devops`, and make the repository public.
2. Let the **Deploy** workflow run on `main`. Its `publish` job pushes the
   image. The `deploy` and `smoke` jobs fail because no Azure variables are
   set yet, which is expected.
3. On the repository's front page, open the `notes-devops` package. Under
   **Package settings**, change its visibility to **Public**.
4. Copy the full image name. It looks like
   `ghcr.io/<you>/notes-devops:<40-character commit id>`.

## Step 4 - Dry run with one test student

Run the whole path once before any student depends on it.

1. Create `test.csv` with one row, pointing at **your** repository from step 3:

   ```
   student_id,github_repo,azure_upn
   test01,<you>/notes-devops,
   ```

2. Provision it into a separate resource group, so the dry run cannot get mixed
   up with the real one:

   ```bash
   cd infra
   RESOURCE_GROUP=rg-acca7023-dryrun \
   INITIAL_IMAGE=ghcr.io/<you>/notes-devops:<sha> \
   ./provision.sh test.csv
   ```

3. Put the values from `student-settings.csv` into your test repository as
   Actions **variables** (not secrets), as students do in CD Task 2.
4. Work through CD Tasks 6 to 8 in your test repository: deploy, see a green
   **Smoke test**, then run **Rollback** with an empty revision, with an older
   revision, and finally with `latest`.
5. Delete the dry run:

   ```bash
   RESOURCE_GROUP=rg-acca7023-dryrun ./teardown.sh
   ```

What to watch for:

- **The deploy step fails with an authorisation error** that mentions
  `Microsoft.App/managedEnvironments/join/action`. This means Contributor on
  the app alone is not enough to update it. The likely fix is to give each
  identity a role on the Container Apps environment that includes that
  action, for example by adding to `provision.sh`, after the existing role
  assignment:

  ```bash
  ENV_ID=$(az containerapp env show --name "$ENVIRONMENT" \
    --resource-group "$RESOURCE_GROUP" --query id --output tsv)
  az role assignment create --assignee-object-id "$PRINCIPAL_ID" \
    --assignee-principal-type ServicePrincipal \
    --role Contributor --scope "$ENV_ID" --output none
  ```

  Contributor on the environment is broader than strictly necessary. A custom
  role with only the `join` action is tighter, if your tenant allows custom roles.
- **Environment creation fails with a quota or region error.** Rerun with
  `LOCATION=<another region>`.
- **A role assignment fails.** Your permissions from step 1 are not sufficient.

## Step 5 - Collect student details

Students need a public repository named for the project. They create it in
the **Agile Setup and Git Workflow** lab. Once they have one, collect the
details into `students.csv`, using `students.example.csv` as the pattern:

```
student_id,github_repo,azure_upn
1234567,theirgithubname/notes-devops,1234567@student.uwtsd.ac.uk
```

- `student_id` becomes part of resource names (`notes-<student_id>`). Use
  lower case letters and digits only.
- `github_repo` is `owner/repository`, exactly as it appears in the
  repository's address. **It is case sensitive.** A mismatch is the most
  common reason a student cannot log in to Azure. Copying it from each
  student's repository address is safer than taking it from a form.
- `azure_upn` is optional. It gives the student Reader access in the portal,
  which only CD Task 9 uses, and students may skip that task. Leave it empty to
  skip. If the account is not found, the script prints a warning and carries on.

`students.csv` and `student-settings.csv` hold student identifiers. Do not commit them.

## Step 6 - Provision the cohort

```bash
cd infra
INITIAL_IMAGE=ghcr.io/<you>/notes-devops:<sha> ./provision.sh students.csv
```

The defaults can be changed with environment variables:

| Variable | Default |
|---|---|
| `RESOURCE_GROUP` | `rg-acca7023-notes` |
| `LOCATION` | `uksouth` |
| `ENVIRONMENT` | `cae-acca7023` |
| `WORKSPACE` | `log-acca7023` |

The script creates the shared parts once (resource group, Log Analytics
workspace, Container Apps environment). Then, for each student, it creates the
Container App, the identity, the federated credential and the role
assignments. Creating the environment takes several minutes.

When it finishes, open a couple of the `url` values from
`student-settings.csv` in a browser. Each should show the Notes page.

## Step 7 - Hand out the settings

Give each student their row of `student-settings.csv`. These are the values CD
Task 1 refers to:

| Column | Repository variable the student creates |
|---|---|
| `AZURE_CLIENT_ID` | `AZURE_CLIENT_ID` |
| `AZURE_TENANT_ID` | `AZURE_TENANT_ID` |
| `AZURE_SUBSCRIPTION_ID` | `AZURE_SUBSCRIPTION_ID` |
| `AZURE_RESOURCE_GROUP` | `AZURE_RESOURCE_GROUP` |
| `AZURE_CONTAINER_APP` | `AZURE_CONTAINER_APP` |
| `url` | none. This is the public address they open in Task 1. |

None of these values is a secret.

### Adding a late student

Rerunning `provision.sh` on the existing resource group works (tested in the
dry run, about a minute per student; the shared parts are reused, not rebuilt).

1. **First rename the existing `student-settings.csv`.** Each run overwrites it.
2. Run `provision.sh` with a CSV containing only the new students.

## Troubleshooting during the CD lab

| Symptom | Likely cause | Fix |
|---|---|---|
| **Log in to Azure** fails with an error saying no matching federated identity record was found | The repository name in `students.csv` differs from the student's actual repository (often in letter case), or the run was not on `main` | Compare the two exactly. To correct it, delete the federated credential and create it again with the right subject: `az identity federated-credential delete` / `create` on `id-notes-<student_id>` |
| **Log in to Azure** fails with a message about a missing variable or client ID | A repository variable is missing, misspelt, or was created as a secret | Check the five names in **Settings → Secrets and variables → Actions → Variables** |
| **Create a new revision** fails with an authorisation error | See the `join/action` note in step 4 | Add the role on the environment |
| The new revision fails to start, or the logs say the image cannot be pulled | The student's GHCR package is still private | CD Task 5: make the package public |
| **Smoke test** times out after an earlier rollback | Traffic is still pinned to an old revision, so the new revision gets 0% | Run the **Rollback** workflow with `latest` |
| **Smoke test** times out on a first deployment | Cold start from zero replicas, or the container is crashing | Rerun the job. If it fails again, read **Log stream** in the portal |
| The first request to the app takes several seconds | The app scales to zero when idle | Expected. No fix needed |

## Cost

Every app scales to zero when idle and is capped at one small replica, so
students' apps cost little or nothing while nobody is using them. The Container
Apps consumption plan includes a monthly free allowance per subscription. The
Log Analytics workspace keeps 30 days of logs and charges for the data it
ingests, which for this workload is small. Check the resource group's **Cost
analysis** page after the first week, rather than relying on an estimate.

## Step 8 - After the last session

```bash
cd infra
./teardown.sh
```

It lists every resource in the group, asks you to type the group name to
confirm, and starts the deletion. Check that it has finished:

```bash
az group exists --name rg-acca7023-notes
```

`false` means everything is gone, including the identities. Students'
repository variables become harmless identifiers for things that no longer
exist. Delete your copies of `students.csv` and `student-settings.csv`.
