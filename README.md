# CamControl-Releases

Public release-asset mirror for [CamControl](https://github.com/Wumpi02/CamControl).
The application source lives in the private upstream repo; this repository only
hosts release binaries (`CamControlSetup-<version>.exe`) and the update manifest
(`latest.json`) so that the in-app updater can fetch them without GitHub auth.

Releases are pushed by `installer/build-installer.ps1 -PublishToGithub` from
the upstream repo.