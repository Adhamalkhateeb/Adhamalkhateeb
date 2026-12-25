# Adham Fawzy Alkhateeb

Computer Science at Mansoura University · Codeforces Specialist · Technical Coordinator at CIS Team MU

I build backend services in C# and solve optimization problems in C++. My recent projects include planning delivery loads and preventing double bookings in a clinic scheduling system.

[LinkedIn](https://www.linkedin.com/in/adham-alkhateeb-490016347/) · [Email](mailto:adhamalkhateeb.dev@gmail.com)

## Selected engineering work

### [OptiLogix](https://github.com/AbdulrahmanGhazy/Intelligent-Logistics-Fulfillment-Optimization) · Delivery load optimization

After qualifying individually through a competitive programming contest, I worked on a supply-chain challenge at the [EVA AI Hackathon](https://www.linkedin.com/feed/update/urn:li:activity:7459245252583981056/). A teammate and I later revisited that problem in OptiLogix. The planner chooses quantities that maximize expected margin within a van's volume and item limits, subject to forecast demand.

I built the [Python forecasting pipeline](https://github.com/AbdulrahmanGhazy/Intelligent-Logistics-Fulfillment-Optimization/blob/main/scripts/prepare_solver_input.py), connected the C++ bounded-knapsack solver to an ASP.NET Core API and a React 3D dashboard, and stored plan snapshots in SQL Server. I also [checked the solver against exhaustive search on 250 small cases](https://github.com/AbdulrahmanGhazy/Intelligent-Logistics-Fulfillment-Optimization/commit/0ff53f45c2b3ff9889f8e894e412436ed77f7dbd).

### [MediCare](https://github.com/essam-Mo7amed/MediCare-Clinic-Management-Appointment-System) · Clinic scheduling

I implemented appointment booking, rescheduling and cancellation for our DEPI team project. I used transaction-scoped locks to protect doctor and patient availability, and idempotency keys to handle retries. I added [integration tests for competing requests and rollback](https://github.com/essam-Mo7amed/MediCare-Clinic-Management-Appointment-System/commit/627f42516deb336089465d233da5024ab4bcae29) and [release checks in GitHub Actions](https://github.com/essam-Mo7amed/MediCare-Clinic-Management-Appointment-System/commit/1b6822bbe2c07e4305c86da46e0c0d78b5ca996b).

### [RescueOps](https://github.com/Adhamalkhateeb/RescueOps) · Ambulance dispatch simulation

I combined Dijkstra's shortest paths with bitmask dynamic programming to serve as many incidents as possible, then minimize the longest arrival time. Ambulances starting at the same location share a shortest-path tree within each plan.

### [Jogo](https://github.com/amrhesham-salem/jogo-frontend) · Football talent discovery

I worked on the [player profile backend](https://github.com/amrhesham-salem/jogo-frontend/commit/f0e1a745ae3e953b789ad0b9b6387c4f8a982c13) and [video analysis integration](https://github.com/amrhesham-salem/jogo-frontend/commit/292c84cec619901b6dd186f2ee86d325f5ffe3b6). Our team placed in the top six at the MEGA Team MU hackathon.

## Competitions and leadership

- **[ECPC 2026](https://www.linkedin.com/feed/update/urn:li:activity:7496641454270943232/)** · My team solved five problems and ranked fifth among teams from our college.
- **TICO** · I contributed to the backend of a programming education app for children. Our team won [first place at Techverse](https://www.linkedin.com/feed/update/urn:li:activity:7518001582853206017/) and [Best AI Solution at IEEE Victoris](https://www.linkedin.com/feed/update/urn:li:activity:7509299087851028480/).
- **[CIS Team MU](https://github.com/CIS-Team/2026-2027-Roadmaps)** · I coordinate the heads of 10 technical circles and contributed an [eight-module business analysis roadmap](https://github.com/CIS-Team/2026-2027-Roadmaps/pull/7).
