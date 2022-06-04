# Internal Docs for @whilethiscompiles/calendar

Welcome to the calendar wiki! Internal docs live here 👋 

## Branching 
- `main` - contains production code **Not accepting MRs**
- `v003` - contains the latest developer code - **Branch off me!**

**What's the difference?** 
- The `main` branch is using the latest - `@whilethiscompiles/calendar@0.0.3` 
- The `v003` branch is using relative pathing - `@whilethiscompiles/calendar@file:../calendar`

These changes would be applicable to the `/lib/calendar-tests` and `/lib/developer` directories only. 

## How are we testing the SDK?

With Mocha & Chia in the `/lib/calendar-tests/` directory. If we can observe the `@whilethiscompiles/calendar` package is being imported via relative pathing. This helps with testing what is currently up-to-date, but is not testing the deployed build. 

> ⚠️ It should be noted at this time we are only testing the pre-deploy. Once it hit's the NPM registry, we're on to the next release.. This is living on the edge & should be fixed with a semantic release schedule 



## Style Guide for calendar.whilethiscompiles.com 

- We're using https://mantine.dev/ as a general UI library and a pretty basic layout at that. Therefore in most case's we won't be doing much styling.
