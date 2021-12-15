# Describing the building workflow
## Trigger the workflow and how it works

Commit and push changes to any branch.  
CI Worflow is automatically triggered and starts the building process.  
An Ubuntu based container is created where all our commands will setup the process.  
A container is dedicated to only **1 job** which has **multiple steps**.  
Therefore, the **build** process has its own **job** as described in the .yml. The same goes for the test and deploy jobs.  
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

## Building process
### 1. Cloning repositories
We download all required repositories to build the image.  
This is done using a GitHub provided actions that _checkouts_ (clones and switches) to specified repositories inside our container.  
The benefits of using this action is that GitHub uses its own ressources to (nearly) instantly clone the repository, whereas cloning would take a few minutes.  

A checkout action looks as the following:
```yaml
    - name: Checkout riseclipse-metamodel-nsd2016
      uses: actions/checkout@v2
      with:
        path: riseclipse-metamodel-nsd2016
        repository: RiseClipse/riseclipse-metamodel-nsd2016
        ref: use-up-to-date-components
```

### 2. Installing maven
Once again, GitHub provides a specific action that automatically setups a maven environment for us using this:
```yaml
    - name: Set up JDK 11
      uses: actions/setup-java@v2
      with:
        java-version: '11'
        distribution: 'adopt'
        cache: maven
```

### 3. Build using maven
Now that everything is setup, we can start the build using a simple maven command: `mvn install`.  
Priorly, we just ensure our current working directory is at the right place, which for this project is:  
`riseclipse-developer/fr.centralesupelec.edf.riseclipse.developer.maven.validator.scl`  

This corresponds to this step in the job:  
```yaml
    - name: Build with Maven 
      run: |
        cd riseclipse-developer
        cd fr.centralesupelec.edf.riseclipse.developer.maven.validator.scl
        mvn install
```

### 4. Generated artefact
The maven plugin is configured to generate a `.jar` artefact which is our usable RiseClipse tool.  
> Please note that currently, the workflow only generates a `.jar` image of the **CLI** version of RiseClipse.  

We now have to ensure this artefact is available for the nexts jobs of our workflow using a GitHub provided actions that _uplaods_ the artifact.  
```yaml
    - name: Upload artifact
      uses: actions/upload-artifact@v2
      with:
        name: RiseClipse-cli.jar
        path: ${{ github.workspace }}/riseclipse-validator-scl2003/fr.centralesupelec.edf.riseclipse.iec61850.scl.validator/target/RiseClipseValidatorSCL-1.1.0-SNAPSHOT.jar
```
At this step which is the end of the build job, the `.jar` image can be downloaded as an artefact of this workflow in the Actions section of the repository, and is also available for next jobs.

# Customize the CI Building workflow
## Change build triggers

## Change maven version

## Change container image

## Select the artefact to upload

## Add dependent repositories