# Nordbank on IBM Cloud Code Engine

[Original three-cloud comparison](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm) · [IBM design](https://toddbooth.com/nordbank-ibm/)

I ported the Oracle Cloud operations desk to a single Python 3.15 function in IBM Cloud Code Engine in Frankfurt. The public demo uses synthetic data and fixed rules. A cold start can take several seconds.

On 30 December 2026, all eight sample requests returned HTTP 200 on IBM Cloud. The release checks verified that the interface and assets matched the local files, that response IDs matched the application header, and that private routes, live fleet requests, foreign origins and model selection were rejected. These checks cover sample requests and access boundaries.

## Try the demo

Choose **Open live demo** in the IBM design and use fictional examples only.

- Check a replacement card delivery policy and inspect the cited paragraph. The default example cites POL-CARD-01#2.
- Triage a customer message, draft a reply or review a lost card proposal.
- Discover services, check health, investigate an incident or triage logs. The synthetic log example produces six findings from 1,570 lines and quarantines one pattern.

## What the function does

The function serves the interface and handles eight workflows on the same origin. It checks the HTTP method and path, caps decoded request bodies at 32,000 bytes and checks the origin on POST requests. Origin checks are a browser safeguard. Anyone with access to a public endpoint could invoke it. Per-worker throttling cannot enforce an account-wide spending limit.

## Cloud services and vendors

1. **IBM Cloud Code Engine** builds the source bundle and runs the function.
2. **IBM Cloud Container Registry** stores the private bundle.
3. **IBM Cloud IAM** authenticates the operator who deploys the function.
4. **Azure Static Web Apps** hosts the portfolio and design. Demo requests go directly to IBM Cloud.

