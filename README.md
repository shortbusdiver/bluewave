# Blue Wave Service: test drive

A test-drive version of the Blue Wave Lift & Equipment service-request portal, hosted at https://bluewave.djakers.com.

- **Customers** sign in with their email, photograph a lift's serial plate (the serial is read from the photo in the browser), describe the problem and submit a work order.
- **Owner / Dispatch** manages company profiles and technicians, reviews requests, dispatches techs, and plans day-by-day routes on a map (7:30 AM start, 2.5 h per job, 4:00 PM normal end, 5:30 PM latest).
- **Technicians** see their assigned cases and route, and update job status.

A guided walkthrough at the bottom of the screen takes a reviewer through the whole job.

## Test-drive limits

- Data is saved only in the visitor's own browser (localStorage). Nothing is shared between devices or sent anywhere.
- There are no real logins; anyone can open the owner dashboard.
- Not for production use.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript)
- `logo.png`: Blue Wave logo
- `CNAME`: custom domain for GitHub Pages
