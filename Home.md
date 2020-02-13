Welcome to the pl-cni_challenge wiki!

## Instructions on setting up your app.


The cni_challenge.py app is a wrapper for you to add your code/package which is then containerized by Docker.
The cni_challenge.py is a ChRIS-based application. 

An example of a python program which demonstrates how to pass in string inputs , read input and output to respective, mandatory directories and how to incorporate python code and packages for the app to retrieve and for Dockerhub to containerize.

`python cni_challenge.py                                         \`
    `[-v <level>] [--verbosity <level>]                          \`
    `[--version]                                                 \`
    `[--man]                                                     \`
    `[--meta]                                                    \`
    `<inputDir>                                                  \`
    `<outputDir>                                                 \`
    `[--run_option < python || C >]                              \`
    `[--rot <matrix_file.txt>]                                   \`


The steps to containerize your application once you fork the repo is mentioned [here](https://github.com/aichung/pl-cni_challeng)

After the build is completed , the cni_challenge barebones example is now available as a Docker image to be pulled from your Dockerhub. 

The plugin can be run in two modes:

1. **Run locally as a python package using `cni_challenge.py --man`**
2. **Using Docker run by pulling the image using `docker pull ${your_Docker_account name}/${cni_challenge_DockerRepo}`**

### App and Challenge Requirements

Python Packages that are required should be listed in requirements.txt which will be pip installed and included in the docker container. The Docker image would be run on the test data with the following command

`sudo docker run --rm -v $(pwd)/inputdir:/incoming -v $(pwd)/outputdir:/outgoing ${your_Docker_account name}/${cni_challenge_DockerRepo} cni_challenge.py /incoming /outgoing`

Input and Output directories are named inputdir and outputdir, respectively. You code should expected to read data from inputdir as is structured in the pl-cni_challenge repo as this is how your test data will be structured.

Output should be two text files in the outputdir:
* Classification.txt
* Scores.txt
