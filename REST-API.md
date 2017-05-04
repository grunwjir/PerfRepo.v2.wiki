# PerfRepo 2.x REST API
_[origin [PerfRepo REST API 1.x](https://github.com/PerfCake/PerfRepo/wiki/REST-API)]_

This article describes raw REST API, for more convenient usage you can use [PerfRepo Java client](https://github.com/PerfCake/PerfRepo/wiki/PerfRepo-Java-client) [OUTDATED for PerfRepo version 2.x].

For purposes of automatization, PerfRepo comes with very simple REST API. This document should give you all necessary information for using it.

## URL's

Here comes a list of all REST URL's available in PerfRepo. **All URL addresses have prefix `/api/json`.**

### Test related methods
   * GET `/tests/{id}` - get a test with all subobjects
   * GET `/tests/uid/{uid}` - get a test with all subobjects (by it's UID)
   * POST `/tests` - create a new test
   * PUT `/tests` - update a test
   * DELETE `/tests/{id}` - delete a test and all subobjects 
   * POST `/tests/search` - search for tests
   * GET `/tests/search-criteria` - get last search criteria of tests search for logged user  
   * POST `/tests/{id}/metric-addition` - add a metric to a test
   * POST `/tests/{id}/metric-removal/{metricId}` - remove a metric from a test   
   * POST `/tests/{id}/subscriber-addition` - subscribe logged user to test alerts
   * POST `/tests/{id}/subscriber-removal` - unsubscribe logged user from test alerts
   * GET `/tests/{id}/subscriber` - return true if logged user is alert's subscriber of the test
   * GET `/tests/{id}/alerts` - get all defined alerts of a test

### Metric related methods
   * GET `/metrics/{id}` - get a metric
   * GET `/metrics` - get all metrics
   * PUT `/metrics` - update a metric

### Alert related methods
   * GET `/alerts/{id}` - get a alert
   * POST `/alerts` - create a alert
   * PUT `/alerts` - update a alert
   * DELETE `/alerts/{id}` - remove a alert

### Test execution related methods
   * GET `/test-executions/{id}` - get a test execution with all subobjects
   * POST `/test-executions/search` - search for test executions
   * GET `/test-executions/search-criteria` - get last search criteria of test executions search for logged user
   * POST `/test-executions` - create a new test execution
   * PUT `/test-executions` - update a test execution
   * DELETE `/test-executions/{id}` - delete a test execution and all subobjects
   * PUT `/test-executions/{id}/parameters` - set test execution parameters, the current parameters are removed
   * POST `/test-executions/{id}/values` - add measured values to a test executions, the current values of the metric are preserved
   * PUT `/test-executions/{id}/values` - set measured values to a test executions, the current values of the metric are removed
   * GET `/test-executions/attachments/download/{attachmentId}/{hash}` - file attachment download
   * POST `/test-executions/{id}/attachments/upload` - file attachment upload
   * POST `/test-executions/mass-operation/tags-addition` - add tags to selected test executions
   * POST `/test-executions/mass-operation/tags-removal` - remove tags from selected test executions
   * POST `/test-executions/mass-operation/parameter-addition` - add execution parameter to selected test executions
   * POST `/test-executions/mass-operation/parameter-removal` - remove execution parameter from selected test executions
   * POST `/test-executions/mass-operation/test-execution-removal` - delete selected test executions

### Report related methods
   * GET `/reports/{id}` - get a report with all properties
   * POST `/reports` - create a report
   * PUT `/reports` - update a report
   * POST `/reports/search` - search for reports
   * GET `/reports/search-criteria` - get last search criteria of reports search for logged user  
   * DELETE `/reports/{id}` - delete a report
   * GET `/reports/wizard/default-permissions` - get default permissions for report wizard
   * POST `/reports/{id}/favourite` - mark or unmark a report as favourite
   * GET `/reports/table-comparison-preview` - get report preview (test executions from comparison session)
   * POST `/reports/wizard/validate/info-step` - validation of report wizard step (name, description)
   * POST `/reports/wizard/validate/configuration-step` - validation of report configuration step
   * POST `/reports/wizard/validate/permission-step` - validation of report permission step

### User and group related methods
   * GET `/users/{id}` - get a user
   * GET `/users` - get all users
   * PUT `/users` - update a user
   * GET `/groups` - get all groups

### Dashboard and comparison list related methods
   * GET `/dashboard/content` - get dashboard content
   * GET `/comparison-session` - get all selected test executions from comparison session
   * POST `/comparison-session/addition` - add test executions to comparison session
   * POST `/comparison-session/removal` - remove test executions from comparison session

### Other methods
   * POST `/authentication` - authentication of a user, return access token
   * POST `/logout` - logout of a user, invalidation of access token
   * GET `/info` - get info about application (version)