Welcome to the graph-dsl wiki! graph-dsl is a quick and easy way to create graphs and perform algorithms on them. It creates a traditional set of vertices and edges and provides a lot of groovy magic to deal with them.

#Status
Master
* [![Build Status](https://travis-ci.org/moaxcp/graph-dsl.svg?branch=master)](https://travis-ci.org/moaxcp/graph-dsl)

Develop
* [![Build Status](https://travis-ci.org/moaxcp/graph-dsl.svg?branch=develop)](https://travis-ci.org/moaxcp/graph-dsl)

#Continuous Integration

graph-dsl uses travis-ci to build, test, and run static code analysis for sonarqube.

* [travis-ci page](https://travis-ci.org/moaxcp/graph-dsl)
* [sonar page](https://sonarqube.com/dashboard/index?id=com.github.moaxcp%3Agraph-dsl)

# Development

## Workflow

This project uses gitflow-avh with github. Before a merge there should be a pull request made to check that it builds and to run sonar. Sonar will add comments for issues to the pull request.

# Issue with pull requests

The normal gitflow workflow [breaks pull requests in github](https://github.com/petervanderdoes/gitflow-avh/issues/201). Here is the workaround.

```
//use the -k flag to keep the feature branch
git flow feature finish test -k
//after all the merging is done, the PR should be marked as 'merged', so you can delete the remote branch
git flow feature delete test -r
```
