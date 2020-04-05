#### Table of Contents
[1. Course Setup and Docker Setup](#1-course-setup-and-docker-setup)

## 1. Course Setup and Docker Setup

### Objective
* Access and join the BCB420 course wiki
* Create my student wiki + journal pages
* install and setup docker

### Time Estimate
* **Estimated:** 2.0 hrs
* **Taken:** 1.5 hrs
* **Date Started:** 2020-01-09
* **Date Completed:** 2020-01-09

### Progress

#### 1.1 Wiki Setup
* accepted invitation to join BCB420 group after submitting issue during class
* created my main wiki page with general info
* created my course journal page
  * to use the table of contents properly must use the correct header links (hover mouse over header of section to view link if unsure)

#### 1.2 Docker Setup
* downloaded and installed Docker from web browser rather than from command line
  * had to redo and install from command line within Linux subsystem
  * `sudo apt-get install docker.io`
* using Ubuntu version 1804.2019.521.0 for Windows
Tutorial: https://www.tutorialspoint.com/docker/index.htm

Creating Docker image:
* used example docker file from lecture to create docker file for use
* must put the docker file in the same directory that docker is working in
* used command: `docker build -t test.` to create a test image
* didn't work several times, until I realized I had forgotten to add the ` .` at the end

Creating Docker container:
* Used command: `docker container create --name test_container bioconductor/release_core2:R3.6.0_Bioc3.9`
* initially was using the `-p` flag as well but didn't seem to work

### Conclusion
* May add more personal info to main wiki page
* Create page for insights
* Play around with Docker more 


## 2. Quiz Preparation


## 3. Assignment 1


## 4. Homework 1 - Allen Brain Institute

### Objective
* Find annotation dataset
* Determine further information about dataset

### Time Estimate
* **Estimated:** 2.0 hrs
* **Taken:** 1.5 hrs
* **Date Started:** 2020-01-09
* **Date Completed:** 2020-01-09

## 5. Homework 2


## 6. Assignment 2


## 7. GSEA


## 8. Assignment 3