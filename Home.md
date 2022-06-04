# Internal Docs for @whilethiscompiles/calendar

Welcome to the calendar wiki! Internal docs live here 👋 

## Branching 
- `main` - contains production code **Not accepting MRs**
- `v004` - contains the latest developer code - **Branch off me!**

**What's the difference?** 
- The `main` branch is using the latest - `@whilethiscompiles/calendar@0.0.3` 
- The `v004` branch is using relative pathing - `@whilethiscompiles/calendar@file:../calendar`

These changes would be applicable to the `/lib/calendar-tests` and `/lib/developer` directories only.

## Bringing Main Up-To-Date Checklist
1. Branch off the anticipated release e.g `v004` and create a staging branch
```sh
git checkout -b v004-main-staging
``` 

2. Run the following script from the root directory, this command will uninstall the relative paths used to import `@whilethiscompiles/calendar` and will install the latest version in prod. 

```sh
npm run prod:cleaninstall
```

3. Test and send to `main`

## Creating a primary Dev branch
⚠️ for internal release prep only - not for regular MR's

1. Branch off `main` with a version specific branch

```sh
git checkout -b v005
```

2. Run the following script from the root directory, this command will uninstall the version number used to import `@whilethiscompiles/calendar` and will install the development path.

```sh
npm run dev:cleaninstall
``` 

---

## How are we testing the SDK?

With Mocha & Chia in the `/lib/calendar-tests/` directory. If we can observe the `@whilethiscompiles/calendar` package is being imported via relative pathing. This helps with testing what is currently up-to-date, but is not testing the deployed build. 

> ⚠️ It should be noted at this time we are only testing the pre-deploy. Once it hit's the NPM registry, we're on to the next release.. This is living on the edge & should be fixed with a semantic release schedule 



## Style Guide for calendar.whilethiscompiles.com 

- We're using https://mantine.dev/ as a general UI library and a pretty basic layout at that. Therefore in most case's we won't be doing much styling.
