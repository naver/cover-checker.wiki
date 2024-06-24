Cover-checker is divided by modules. Each modules connect with another library(or platform) and implement Interfaces from cover-checker-core module.

# cover-checker-core

This module has main behavior of cover-checker.

## CoverChecker

The class implements main logic. Read differences between old and new codes by `DiffParser` and read coverage report by `CoverageReportParser`. and combine them in `NewCoverageChecker` and report result by `Reporter`

 
