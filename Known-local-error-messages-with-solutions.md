# This is a non-extensive list of issues that more people have encountered when running the solution locally
Please add your error messages to this list, if you think they are common.

## Unhandled promise rejection
When trying to run the frontend you get the message 
`(node:17884) UnhandledPromiseRejectionWarning: Unhandled promise rejection (rejection id: 1): Error: Cannot find module './lib/fs'`

**Solution:** Update your version of node to version 8 or newer.

**Ref:** https://github.com/parcel-bundler/parcel/issues/2533 
