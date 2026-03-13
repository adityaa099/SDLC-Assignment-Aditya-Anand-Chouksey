# SDLC Assignment -- Smart-Attend App

## Project Overview

Smart-Attend is a mobile application designed to automate student
attendance using Geo-fencing technology. When a student enters the
classroom boundary, their attendance is automatically marked.

During development, a new requirement was introduced to improve
security: **Biometric Face ID verification** to prevent proxy
attendance.

To handle evolving requirements efficiently, the project follows the
**Agile Scrum framework** and uses **CI/CD (Continuous Integration /
Continuous Deployment)** to deliver updates quickly and reliably.

------------------------------------------------------------------------

# Why CI/CD is Used in This Project

Continuous Integration and Continuous Deployment help automate the
process of building, testing, and deploying software updates. This
ensures that new features like Geo‑fencing detection and Face ID
verification can be added without breaking the existing system.

------------------------------------------------------------------------

# Continuous Integration (CI)

Continuous Integration is the practice of automatically integrating code
changes into a shared repository multiple times a day.

### Workflow in the Smart-Attend Project

1.  Developers push code changes to the GitHub repository.
2.  The CI pipeline automatically starts.
3.  The application build process runs.
4.  Automated tests verify:
    -   Login functionality
    -   Geo‑fencing detection
    -   Attendance notifications
5.  If all tests pass, the code is approved for deployment.

### Benefits

-   Early bug detection
-   Better collaboration between developers
-   Improved code quality
-   Reduced integration problems

------------------------------------------------------------------------

# Continuous Deployment (CD)

Continuous Deployment automatically releases verified code to a testing
or production environment.

### In This Project

After successful CI testing:

-   The new application build is generated.
-   Updates are deployed to the testing environment.
-   Students and teachers receive updated features faster.

### Example Releases

**Sprint 1 (MVP Release)** - User login - Geo‑fencing attendance
detection - Attendance notification system

**Sprint 2 (Feature Update)** - Face ID biometric verification -
Improved reporting dashboard

------------------------------------------------------------------------

# CI/CD Pipeline Workflow

Developer pushes code → GitHub repository\
↓\
CI Pipeline runs automatically\
↓\
Application build and automated tests\
↓\
Code validation\
↓\
CD pipeline deploys the application\
↓\
Updated version delivered to users

------------------------------------------------------------------------

# Advantages of CI/CD in Agile Development

  Benefit                Description
  ---------------------- -------------------------------------------------
  Faster Delivery        Features are released quickly after development
  Reduced Bugs           Automated testing detects errors early
  Better Collaboration   Developers can safely integrate code changes
  Reliable Releases      Automated deployments reduce manual errors

------------------------------------------------------------------------

# Tools for CI/CD

Common tools used for implementing CI/CD:

-   GitHub Actions
-   Jenkins
-   GitLab CI/CD
-   Docker
-   Firebase App Distribution

For this project, **GitHub Actions** can be used to automate the build,
test, and deployment process.

------------------------------------------------------------------------

# Conclusion

CI/CD enables the Smart-Attend application to deliver updates quickly
and reliably. As new features like biometric verification are
introduced, CI/CD ensures that every update is automatically tested,
integrated, and deployed.

This approach supports Agile development and ensures continuous
improvement of the system.
