## Instructions for users: 
Use this if you don’t want to do any development but to test the code or plug your analyzer on top of it: 

`cmsrel CMSSW_10_6_0_pre4`
`cd CMSSW_10_6_0_pre4/src`
`cmsenv`
`git cms-init`
`git cms-merge-topic  dtp2-tpg-am:am_106X_gitlabmaster`

## Instructions for developers: 
An organization has been created in github to allow for parallel developments by different people, we should try to follow this protocol: 
* Do not push commit directly into the development branch (AM_106X_dev).
* To develop the code / add a new feature, you can use a fork of the repository and then create a PR or you could create a different branch, push it to the organization and then create a PR to the development branch. 

``cmsrel CMSSW_10_6_0_pre4``
``cd CMSSW_10_6_0_pre4/src``
``cmsenv``
``git cms-init``
``git remote add dtp2-tpg-am git@github.com:dtp2-tpg-am/cmssw.git``
``git fetch dtp2-tpg-am``
``git checkout AM_106X_dev``
``git cms-addpkg L1Trigger/DTPhase2Trigger``
``git cms-addpkg DataFormats/L1DTTrackFinder``
``git cms-addpkg DataFormats/L1DTTrackFinder``
``git cms-addpkg Phase2L1Trigger/CalibratedDigis``


`# now for your own developments:`
`git checkout -b your-branch-name`
`git add files-that-changed`
`git commit -m ‘write something there’ `
`git push dtp2-tpg-am your-branch-name`


