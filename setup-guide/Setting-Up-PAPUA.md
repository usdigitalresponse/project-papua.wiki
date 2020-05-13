[**HOME**](Home) » [**PAPUA SETUP GUIDE**](Setting-up-papua)

## Overview
### Initial Setup
[[images/initial-setup.png]]
### Updating the Frontend
[[images/updating-frontend.png]]
### Updating the Backend
[[images/updating-backend.png]]

This page will help you get the complete PAPUA system deployed via AWS Amplify. You can optionally deploy a standalone frontend with Github Pages. See more details and steps on the [Github Pages Setup](Github-Pages-Setup) page.

## Prerequisites
Before you can start using PAPUA, make sure you have access to and are familiar with the following:

### Github
In order to take full advantage of project features, please ensure you have an existing Github account with access to your organization. The deployment and update process depends on updates to your fork of this repository.

### AWS account
PAPUA is built to take advantage of the AWS ecosystem of services. With a properly configured AWS account, deployment time for this MVP is less than 10 minutes. We do not currently support Azure, GCP, or on-prem deployments, please [talk to us](mailto:pua-requests@usdigitalresponse.org) if this is a hard requirement for you.

### Text editing software
The website that PAPUA displays is based on information entered in `form.yml`, found in the repo. While we fully support making edits to the form directly in the browser, it is significantly easier to download `form.yml` to your computer and edit locally. Any text editor will do, but we've taken some steps to make editing as easy as possible by including [intellisense support](https://code.visualstudio.com/docs/editor/intellisense). We recommend using an IDE like [VSCode](https://code.visualstudio.com/) that can display intellisense hints.

## Step 1: 
Fork the project. You can hit the fork button on our repo, or click the button below to both fork *and* deploy the project.

[![amplifybutton](https://oneclick.amplifyapp.com/button.svg)](https://console.aws.amazon.com/amplify/home#/deploy?repo=https://github.com/usdigitalresponse/project-papua)

Your fork is now configured to auto-deploy the master branch to your Amplify deployment.

## Step 2: [Optional]
Update the questions used in your state's PAPUA form by editing forms.yml and committing those changes to the master branch of your fork.

## Step 3: [Optional] 
Update the state logo by dropping a <state code>.png file into public and committing that change to the master branch of your fork.

## Step 4: [Optional] 
By default, this system will produce an hourly CSV of claim submissions. If you want to customize this, you can implement a "transformer" which will write claims in batches into your state's system. You can do this by adding a file to backend/functions/transformer/src/transformers/<state code>.ts where <state code> is your state's two-letter state abbreviation (CA, OR, etc).

Inside that file, implement a function like so:

```
// backend/functions/transformer/src/transformers/<state code>.ts
import { Transformer } from './index'

// Name this function the same name as your state code.
//
// cfg includes the hour/day of this run.
// claims includes an array of all JSON claims uploaded in the previous hour.
export const ca: Transformer = async (cfg, claims) => {
  // TODO(you): write `claims` into your system.

  return {}
}
```

You can this commit this file to the master branch in your fork, which will update your deployment on Amplify. To switch the backend transformer from the default (csv) to your state's (<state code>) just update the STATE_CODE environment variable.

At this point, you can now reboot your Lambda to pick up this environment change by clicking on your backend environment and selecting Redeploy this version.

## Step 5: [Optional] 
Redirect a subdomain from your state's website to this Amplify app. See details in the [AWS custom domain documentation](https://docs.aws.amazon.com/amplify/latest/userguide/custom-domains.html), specific configuration will depend on a few factors.
