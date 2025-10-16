# demo-decorating-pipelines-with-compliance-in-azure-devops

Demonstration and hands on material for the session Decorating Pipelines with Compliance in Azure DevOps.
Link to the session: [.NET Assemble - Decorating Pipelines with Compliance in Azure DevOps](https://netassemble.mstack.nl/#DecoratingPipelineswithComplianceinAzureDevOps)

## Session description

Decorating Pipelines with Compliance in Azure DevOps
Get ready to peek behind the CI/CD curtain! In this fun, educational, and interactive session, we’ll explore the power of pipeline decorators in Azure DevOps, one of the platform’s most underrated governance features. You’ll learn how to inject compliance and security steps directly into your organization’s pipelines without changing a single line of YAML. Through a live demo, I will show you how to create your own decorator extension to automatically enforce critical validations like malware protection, static code analysis, and policy checks. Whether you're managing a few pipelines or hundreds, decorators help you scale governance and shift security left, without slowing your teams down. By the end, you’ll walk away with practical knowledge, hands-on examples, and a fresh dose of inspiration to bring automation magic into every pipeline across your organization.

## Step-by-step guide

If you are looking for a step-by-step guide, please check out the initial blog post [here](https://www.devjev.nl/posts/2024/i-am-in-your-pipeline-decorating-it-with-compliance/).

## Prerequisites

1. Get our VS Code or any other code editor ready and create a new folder.
2. Make sure the identity you are using is a member of the `Project Collection Administrators` of your `Azure DevOps Organization`.
3. Make sure you have the [Microsoft Security DevOps](https://marketplace.visualstudio.com/items?itemName=ms-securitydevops.microsoft-security-devops-azdevops) extension installed in your `Azure DevOps Organization`.
4. Make sure you have the [Gitleaks](https://marketplace.visualstudio.com/items?itemName=Foxholenl.Gitleaks) extension installed in your `Azure DevOps Organization`.
5. Make sure you have [Node.js](https://nodejs.org/) installed on your machine.
6. Install the packaging tool (TFX) by running this command: npm install -g tfx-cli

## Sources

- [Author a pipeline decorator](https://learn.microsoft.com/en-us/azure/devops/extend/develop/add-pipeline-decorator?view=azure-devops#targets&DT-MVP-5005327)
- [Package and publish extensions](https://learn.microsoft.com/en-us/azure/devops/extend/publish/overview?view=azure-devops&wt.mc_id=DT-MVP-5005327)
- [Develop a web extension](https://learn.microsoft.com/en-us/azure/devops/extend/get-started/node?toc=%2Fazure%2Fdevops%2Fmarketplace-extensibility%2Ftoc.json&view=azure-devops&wt.mc_id=DT-MVP-5005327)
- [Extension manifest reference](https://learn.microsoft.com/en-us/azure/devops/extend/develop/manifest?toc=%2Fazure%2Fdevops%2Fmarketplace-extensibility%2Ftoc.json&view=azure-devops&wt.mc_id=DT-MVP-5005327)
