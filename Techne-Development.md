# Authoring a new component

The workflow to implement a new component or modify an existing component.

## Developer
- Create a new branch `feature/ISSUE_NUMBER`
- Develop component template and SASS as a standalone component
- Follow development guidelines around BEM structure and SASS
- Test in multiple browsers with no CSS dependencies and with common libs like Bootstrap
- Create PR to branch `v2-review`
- Check off `[ ] Develop` workflow task in the issue
- Assign for code review
- Move issue to Dev Review column on board

## Code Reviewer
- Review code against guidelines
- Perfunctory visual review of branch `feature/ISSUE_NUMBER`
> If approved continue ⤵︎, else send back to Developer ⤴︎
- Merge PR to branch `v2-review` and delete branch `feature/ISSUE_NUMBER`
- Check off `[ ] Code review` workflow task in the issue
- Assign for design review
- Move issue to QA column on board

## Design Reviewer
- Thorough visual review in branch `v2-review`
> If approved continue ⤵︎, else send back to Developer ⤴︎
- Check off `[ ] Design review` workflow task in the issue
- Move issue to Done column on board

## Developer or Scrum Master
- Merge `v2-review` to `v2`
- Check off `[ ] Merge to dev` workflow task in the issue
- Close the issue


# Documenting a new component

> TBD

