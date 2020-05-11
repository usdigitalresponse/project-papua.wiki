[**HOME**](Home) » [**TECHNICAL DOCUMENTATION**](papua-technical-documentation)

This technical documentation reflects PAPUA's architecture, which prioritizes modularity and rapid setup/teardown over long-term maintainability.

Check out the MVP demo at https://papua.usdigitalresponse.org/

# System Overview

## Planning
In the early stages of this project we outlined design, tasks, and considerations using a catchall system design document. 
We have since frozen this document and migrated much of the planning and exposition to Github. Check out the [Project Roadmap](project-roadmap) for more details, 
or see the original <a href="https://github.com/usdigitalresponse/project-papua/wiki/about-papua/images/mvp-system-design-doc.png" target="_blank">MVP System Design Doc</a>.

## AWS-first
For the prototype, we’re focusing on leveraging AWS services with out-of-the-box utility. This approach excludes on-prem, 
Azure, and GCP systems, but is an acceptable risk due to time constraints and slow pace of technical requirements-gathering. 
We will revisit specific implementations (or even cloud-agnostic ones!) if the need for that solution becomes clear.

### AWS Amplify
Project PAPUA is built and deployed using AWS Amplify, primarily to support fast development cycles and quick, low-config deployments to our eventual clients. Below is a summary of the big value-adds we’re getting from Amplify:
- SSL + Domains
- Continuous deployments from Github to AWS 
- “one-click deploys” with a UI
- Injects the API endpoint into our React bundle for us
- Starter cloudformation templates to work off of for API Gateway / Lambdas / etc
- Tooling to build + upload Lambda deployment packages

## Design
PAPUA's visual and UX design is intended to provide inclusive access out-of-the-box. We use the [Grommet](https://v2.grommet.io/) design system to accomplish this goal. Check out the [design overview](design-overview) for more details.

## Financial
The cost estimate is likely to change over time. The MVP is expected to cost between $500-1000 per 1 million claims. 95% of the cost is from data transfer in and out of AWS. See the [cost estimation page](cost-estimate) for more details.