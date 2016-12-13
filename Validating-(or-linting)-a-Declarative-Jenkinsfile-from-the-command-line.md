You can validate, or lint, your Declarative Jenkinsfile from the command line before running a build, using a Jenkins CLI command. See [the Jenkins wiki](https://wiki.jenkins-ci.org/display/JENKINS/Jenkins+CLI) for more information on the Jenkins CLI, but note that we recommend using [the SSH interface](https://wiki.jenkins-ci.org/display/JENKINS/Jenkins+SSH) for running the linter.

You can also use `curl` to post the Jenkinsfile directly, but again, we recommend the SSH approach.

## How to use
```
ssh -p [sshd port on master] [Jenkins master hostname] declarative-linter < Jenkinsfile
```

or

```
curl -X POST -H `curl 'JENKINS_URL/crumbIssuer/api/xml?xpath=concat(//crumbRequestField,":",//crumb)'` -F 'jenkinsfile="@Jenkinsfile"' JENKINS_URL/pipeline-model-converter/validate
```
(the `crumbIssuer` bit is needed if your Jenkins master has CRSF enabled, as it should)

## Example output

### Invalid
```
ssh -p 8675 localhost declarative-linter < src/test/resources/errors/emptyAgent.groovy
Errors encountered validating Jenkinsfile:
WorkflowScript: 25: Not a valid section definition: 'agent'. Some extra configuration is required. @ line 25, column 1.
   pipeline {
   ^

WorkflowScript: 25: Missing required section 'agent' @ line 25, column 1.
   pipeline {
   ^
```

### Valid
```
ssh -p 8675 localhost declarative-linter < src/test/resources/basicWhen.groovy
Jenkinsfile successfully validated.
```
