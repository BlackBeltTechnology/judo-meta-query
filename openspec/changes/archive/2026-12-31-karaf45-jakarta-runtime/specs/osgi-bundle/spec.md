## MODIFIED Requirements

### Requirement: OSGi integration tests validate container deployment

The `osgi-itest` module SHALL verify that the Query model bundle loads correctly in a Karaf container using Pax Exam.

#### Scenario: Bundle loads in Karaf
- **GIVEN** the osgi bundle is provisioned into a Karaf 4.5.1 test container
- **WHEN** the container starts
- **THEN** the bundle reaches ACTIVE state and the Query EPackage is registered
