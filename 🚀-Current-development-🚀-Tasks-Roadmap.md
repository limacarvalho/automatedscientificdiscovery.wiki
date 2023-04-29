# Development Tasks

This document outlines the remaining open tasks that need to be done/implemented as part of the next release process. The tasks are organized into categories for better clarity and tracking.

## General Functionality

### Main Features

- [ ] Implement logic to handle small and large files based on required RAM and CPU
- [ ] Provide different execution options (local, hybrid, remote)
- [ ] Manage AWS EC2 authentication and availability zones
- [ ] Create a hidden directory for caching, execution results, and debug info
- [ ] Use SSH tunnel or Tailscale/Headscale for Ray communication and cloud communication
- [ ] Implement CLI for debugging and extensive configuration
- [ ] Check for container image availability
- [ ] Display instructions for installing Docker and other dependencies when not available
- [ ] Set `/dev/shm` size when creating the container
- [ ] Implement uniform logging across all submodules
- [ ] Normalize and convert input data (e.g., to Parquet format)
- [ ] Apply for the Docker-Sponsored Open Source Program
- [ ] Implement progress bar for container image download or local image creation
- [ ] Remove GPU support from the library
- [ ] Add support for custom code execution via Streamlit page
- [ ] Create a Python pip package with Setuptools and Twine
- [ ] Publish Python package to PyPI
- [ ] Investigate "One Hot Encoding" for categorical data parameters

### Ray Integration

- [ ] Identify all Python dependencies for Ray
- [ ] Automate Ray local head node initialization
- [ ] Automate remote setup, cluster deployment, and AWS integration
- [ ] Wrap all Ray calls across the code
- [ ] Ensure R functions are not passed to Ray execution
- [ ] Enforce matching Python and Ray versions between local and remote nodes
- [ ] Manage intermediate results using Ray's object store
- [ ] Evaluate output size and move large results to external storage if needed

## CLI/Script

### Main Aspects of CLI Interaction

- [ ] Installation should be as simple as: `pip install asd`
- [ ] Starting should be as simple as: `asd start`
- [ ] As part of each execution/run, CLI should display project name, supported platforms, and requirements
- [ ] Application should automatically gather system resource information before each execution

### Auxiliary Tools Used

Apart from Ray.io, Python3.9 and the necessary Python packages installed during the Docker image creation, it is worth mentioning that the following ones besides being crucial they still need further integration into ASD
- [ ] Typer
- [ ] Asyncer
- [ ] Prefect2
- [ ] prettytable

## Streamlit

- [ ] Display ASD submodules execution in browser window (stdout)
- [ ] Able to recover from a crash execution
- [ ] Able to move the execution to the background (eg. if the tab is reloaded the execution is still happening)

## Optimization/Profiling

- [ ] Perform load tests, big datasets tests, and code profiling

## Docker

- [ ] Create a Ray Docker image with built-in ASD Python dependencies
- [ ] Remove unused dependencies from Docker image


## Git Repo / CI-CD

### Continuous Integration and Deployment

- [ ] Add spell checking, isort, and PEP8 with black to PR build process
- [ ] Implement automated testing and coverage reporting
- [ ] Configure CI/CD pipeline for automatic deployment of the Python package to PyPI
- [ ] Use the 'pre-commit' tool (A framework for managing and maintaining multi-language pre-commit hooks).
- [ ] Set up an environment for staging and production releases

### Documentation

- [ ] Create full documentation with MkDocs (Material for MkDocs)
- [ ] Generate API documentation automatically from docstrings
- [ ] Include usage examples and tutorials
- [ ] Provide architecture diagrams and cloud resources blueprint/overview (eg. CloudCraft)
- [ ] Regularly update the documentation to reflect changes in the codebase

### Versioning and Releases

- [ ] Use semantic versioning for the project
- [ ] Maintain a clear changelog to document changes between releases
- [ ] Create and manage Git branches for different release stages (e.g., development, staging, production)
- [ ] Use Git tags for release versions

### Issue Tracking and Collaboration

- [ ] Utilize GitHub Issues or a similar platform for tracking tasks, bugs, and feature requests
- [ ] Organize issues with labels and milestones
- [ ] Establish a clear contribution guideline for external contributors
- [ ] Encourage community involvement and foster a healthy open-source ecosystem