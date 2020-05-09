### This page contains all testing scenarios implemented or to be implemented for this application.

### Used test kinds:
- Unit testing performed with `JUnit 5` and `Mockito` frameworks
- Functional browser testing with `Selenium`
- Integration testing of the REST API

### Testing cases:
1. Service layer testing:
  - `PdfService` - create file from Playlist returns filename
  - `SongService` - read song from file

2. Controller layer - REST integration tests
  - upload / download files
  - typical tests