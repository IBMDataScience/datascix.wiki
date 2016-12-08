### (a) Overview
---

- The Change Log is rendered in the `What's New` page in the Data Science Experience (DSX) site.
- There are 3 DevOps deployment environments for the DSX site.
   - See section below: `(b) DSX Environments`.
- There are 3 `Change Log` / `What's New` pages.
   - Each page corresponds to a DevOps deployment environment for the DSX site.
   - See section below: `(c) Environment / Change Log Page Mappings`
- Data for the Change Log is stored in JSON (JavaScript Object Notation) files.
- These JSON files adhere to a strict format / schema.
- There are 3 separate JSON files to maintain.
   - Each JSON files corresponds to a DevOps deployment environment for the DSX site.
   - See section below: `(d) Environment / Change Log JSON File Mappings`.
   - It is important that an environment does not rely on resources from another environment to maintain independence and stability.
   - For this reason, we require 3 separate copies of images referenced by the JSON file.
- Publishing a new Change Log entry is simply done by committing a change to a JSON file to this GitHub repository.
   - `Important`: A Change Log entry becomes "live" in it's deployment environment immediately on commit.
   - As a result, extreme care must be taken when making changes.

### (b) DSX Environments
---

#### YP PROD -- Production Environment

- Pre-Auth: http://datascience.ibm.com/
- Post-Auth: https://apsportal.ibm.com/analytics
- Used by internal and external customers.
- Environment Stability: Very High

#### YP QA -- Test Environment

- Pre-Auth: https://datascix-qa.ng.bluemix.net/
- Post-Auth: https://apsx-qa.ng.bluemix.net/analytics
- Used by the QA team for automated UI testing, system verification testing, security testing, etc.
- Environment Stability: High

#### YS1 DEV -- Development Environment

- Pre-Auth: https://datascix-dev.stage1.ng.bluemix.net/
- Post-Auth: https://apsx-dev.stage1.ng.bluemix.net/analytics
- Contains the absolute latest changes
- i.e. Every commit delivered to the micro-services master branch is auto-deployed to this environment.
- Used by the development team for sanity testing.
- Environment Stability: Low (Experimental)

### (c) Environment / Change Log Page Mappings
---

| DSX Environment | DSX Change Log URL |
| --- | --- |
| YS1 DEV | https://apsx-dev.stage1.ng.bluemix.net/whats-new |
| YP QA | https://apsx-qa.ng.bluemix.net/whats-new |
| YP PROD | https://apsportal.ibm.com/whats-new |

### (d) Environment / Change Log JSON File Mappings
---

| DSX Environment | Change Log Path |
| --- | --- |
| YS1 DEV | [public/dev/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/dev/changelog/entries.json) |
| YP QA | [public/qa/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/qa/changelog/entries.json) |
| YP PROD | [public/prod/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/prod/changelog/entries.json) |


