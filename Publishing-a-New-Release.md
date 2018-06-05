For anyone who might need to generate and release the Java SDK in the future, here are some notes on the necessary steps from start to finish:

Things that need to be done, roughly in the order they should happen:

- [ ] Regenerate the SDK for all the services.
  - [ ] Note the git hash of the API definitions version used
  - [ ] Note the git hash of the SDK generator used
- [ ] Reapply / perform the post-generation changes as documented in the SDK generator Wiki
  - [ ] Update the post-generation changes documentation as needed
- [ ] Run the tests and make sure all are passing. Update tests as needed
- [ ] Assess coverage. Add new tests as needed
- [ ] Update main `README.md` if necessary
- [ ] Update the changelog in the wiki
  - [ ] Also update the migration guide for a major release
- [ ] Create a PR for the new release
- [ ] Create a PR for the new release
  - [ ] PR description should include the hash for API definitions and SDK generator
- [ ] When tests pass and PR review is complete, merge PR to `master`
- [ ] Follow instructions in `RELEASE.md` to push the code to Maven
- [ ] Edit Release in GitHub repo.
  - [ ] Link changelog wiki entry
  - [ ] Also link migration guide wiki entry if it's been updated
- [ ] Publish the release.

