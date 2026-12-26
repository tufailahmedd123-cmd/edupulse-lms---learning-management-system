# EduPulse LMS

An educational learning-management interface prototype using HTML, CSS, JavaScript, Chart.js and browser-local storage. Sample courses and accounts support exploration of course discovery and the student learning experience. The repository was originally exported from Google AI Studio.

## Demonstration media

**Educational prototype only.** The media below comes from an isolated, locally reviewed copy; it does not represent a verified live deployment or an accredited learning service. The currently public app source is unchanged by this documentation update; do not enter actual user credentials or student information.

- [Course catalog screenshot](docs/media/01-course-catalog.png)
- [Python search screenshot](docs/media/02-search-python.png)
- [30-second UI and JavaScript walkthrough](docs/media/Tufail_EduPulse_LMS_30s_UI_and_Code.mp4)

## Local review changes (not deployed)

The reviewed local copy replaces four absent JPG assets with new original illustrations, adds a sample-data notice and replaces unsupported accreditation, certificate and free-access wording with explicit sample/demo wording. These source and asset changes are held for separate security and privacy review and are not included in this documentation-only update.

## Browser smoke checks

- First page rendered and course catalog opened (10 course cards visible).
- Typing Python into the search returned the Advanced Python course.
- Selecting Overview opened the matching curriculum details.
- Four previously missing locally referenced images were replaced; local images loaded.
- No uncaught JavaScript errors observed in this limited workflow.

Tested against source tree 373904c plus the local proposed edits on 26 December 2026 in an isolated Chromium browser. This is a smoke test, not a security audit or full learning-system validation. External service calls were blocked; approved static assets were used. Student login, assessment, enrollment, grading, certificate validity, password reset and multiuser access are not validated.

## Limitations

The app is a client-side learning simulation, not an accredited course platform or production LMS. Do not enter real passwords, credentials, student information or private files. Production deployment requires authenticated and authorized server-side APIs, safe handling of student data, security testing, and validated academic workflows. The source includes AI-assisted tooling; this README does not claim unaided authorship.
