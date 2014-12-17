# Welcome to the micro-common-release wiki!

## Introduction

`micro-common-release` is a set of release related Gradle build scripts which simplify the process of releasing the new version of a project. The key idea was to allow releasing project automatically from CI server (Travis is officially supported), but when needed the mechanism can be used to release the new version manually from the workstation.

## Getting started

`micro-common-release` covers 4 steps in the release process.

### 1. Local release of the new version - `release` task.

That step include:
 - bumping the project version number
 - making a release commit
 - creating a version tag on created commit

The implementation internally uses [Axion release plugin](https://github.com/allegro/axion-release-plugin) for Gradle.

### 2a. Upload artifacts to Bintray - `finalizeRelease` task

### 2b. Push changes back to Github - `finalizeRelase` task

### 3. Publish artifacts previously uploaded to Bintray - `publishUploadedArtifacts` task

## New project configuration

TODO

## Manual release

TODO

## Acknowledge

Some parts of build scripts are based on release mechanism created by Szczepan Faber for [Mockito](https://github.com/mockito/mockito).