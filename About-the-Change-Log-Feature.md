### Overview

- The Change Log is rendered in the `What's New` page in the Data Science Experience (DSX) site.
- Data for the Change Log is stored in JSON (JavaScript Object Notation) files.
- These JSON files adhere to a strict format / schema.
- There are 3 separate JSON files to maintain.
- Each JSON files corresponds to a DevOps deployment environment for the DSX site.

| DSX Environment | Description |
| --- | --- |
| YP PROD | Production Environment
- Pre-Auth: http://datascience.ibm.com/
- Post-Auth: https://apsportal.ibm.com/analytics
- Used by internal and external customers.
- Environment Stability: Very High
|
	


env-YP QA	
Test Environment

Pre-Auth: https://datascix-qa.ng.bluemix.net/
Post-Auth: https://apsx-qa.ng.bluemix.net/analytics
Used by the QA team for automated UI testing, system verification testing, security testing, etc.
Environment Stability: High
env-YS1 DEV	
Development Environment

Pre-Auth: https://datascix-dev.stage1.ng.bluemix.net/
Post-Auth: https://apsx-dev.stage1.ng.bluemix.net/analytics
Contains the absolute latest changes
i.e. Every commit delivered to the micro-services master branch is auto-deployed to this environment.
Used by the development team for sanity testing.
Environment Stability: Low (Experimental)


### Change Log / Environment Mappings

| DSX Environment | Change Log Path | DSX URL |
| --- | --- | --- |
| YS1 DEV | [public/dev/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/dev/changelog/entries.json) | https://apsx-dev.stage1.ng.bluemix.net/whats-new |
| YP QA | [public/qa/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/qa/changelog/entries.json) | https://apsx-qa.ng.bluemix.net/whats-new |
| YP PROD | [public/prod/changelog/entries.json](https://github.com/IBMDataScience/datascix/blob/master/public/prod/changelog/entries.json) | https://apsportal.ibm.com/whats-new |