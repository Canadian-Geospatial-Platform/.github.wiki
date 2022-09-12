
# Repository Setup

* default branch as "main"
* repository names must be lowercase and use dashes to separate words (e.g. my-repo)
* add a brief description of the repo in the **About** section
* repository must be versioned/tagged at creation and updated with release notes
* readme file must be provided in both official languages, both in the same file or in separate files (e.g. `README.md`, `LISEZMOI.md`), and at a minimum have a description of the repo
* include a `CONTRIBUTING.md` (e.g. https://github.com/github/docs/blob/main/CONTRIBUTING.md)
* include a `LICENSE.md` (be sure to audit the licensing of any third party software and ensure that the license you choose is compatible)

## Project management

* set up a milestones for releases
* if scrum is employed, set up a milestone for each iteration and ensure that issues are assigned
* pin any significant issues that are being addressed in the current iteration
* if your repo is standalone, set up a **Project** to provide a way for progress to be communicated

## Security

* set up a **Security policy** if applicable
* enable **Security advisories** if applicable
* enable **Dependabot alerts** if applicable
* enable **Code scanning alerts** if applicable

## Branch Protection

* for the "main" branch set up protection by enabling:
  * **Require a pull request before merging** and **Require approvals** with minimum of 1 approval
  * **Require deployments to succeed before merging** if applicable

## Maintenance

* on a monthly basis review repository access permissions removing or reducing permissions as needed to accommodate resourcing
* on a daily basis review Dependabot alerts and ensure that critical vulnerabilities are prioritized in next iteration

## Misc.

### User Stories

Format:
```
WHO:  As an <actor>
WHAT: I want a <feature>
WHY:  So that <benefit>
```


