## Useful links

- Web page: [Course List — Digital Accessibility Education, Training and Certification](https://www.w3.org/WAI/courses/list/)
- Project board: [Course list submissions board](https://github.com/orgs/w3c/projects/200/views/2)
- GitHub Wiki: [Course list scope](https://github.com/w3c/wai-course-list/wiki/Course-List-Scope)
- GitHub repo: [WAI course list](https://github.com/w3c/wai-course-list/pulls) 
- Github archive: [Accessibility course list submissions](https://github.com/orgs/w3c/projects/200/archive)
- Mail archive: [group-wai-list-courses](https://lists.w3.org/Archives/Group/group-wai-list-courses/)

## Course submissions

Course providers submit new courses using the [Submit a Course form](https://www.w3.org/WAI/courses/submission/) on the Course List web page.

If a provider opens a PR directly, ask them to use the submission form instead (see example response for Evaluation Tools List #[1065](https://github.com/w3c/wai-evaluation-tools-list/pull/1065#issuecomment-4155800739)). The form collects required information.

## Reviewers

- [Letícia](mailto:lspereira@fe.up.pt) (University of Porto, Portugal) 
- [Tamsin](mailto:tamsin@w3.org) (WAI)

## Review process

Initial review — Letícia 

- Review new submissions and clarify any questions with the course provider, copying in [group-wai-list-courses@w3.org](mailto:group-wai-list-courses@w3.org).
- Review includes checking that:
  - course and provider are legitimate
  - course meets the [Course List scope](https://github.com/w3c/wai-course-list/wiki/Course-List-Scope)
  - information submitted is accurate, reliable, and useful to users.
  - course information is consistent with the information on the provider's website.

## Handover for WAI review — Letícia 

Once a submission is ready for WAI review:

- Assign the GitHub pull request (PR) to Tamsin.
- Move the corresponding item to "Team review" on the [Accessibility Course List submissions project board](https://github.com/orgs/w3c/projects/200/views/2).
- For grey areas: Contact Tamsin to confirm if the tool should be considered out of scope.

## WAI review — Tamsin 

Review the submission to verify that the:
- course meets the Course List scope
- listing is displaying correctly

## Clarifications —  Tamsin and Letícia

If Tamsin identifies anything that needs clarification, she contacts Leticia, who follows up with the course provider.

## Approval — Tamsin

If the submission meets the review criteria:

- Add a comment in GitHub with the decision.
- Merge the PR.
- This will automatically create the PR in the wai-website repository
- Move the corresponding item to "Ready to publish" on the project board.
- Wait for publication and then move the item to “Published” on the project board.
- PRs closed/merged and not updated in the last 4 weeks are automatically archived

## Publication — Rémi

When the PR is merged in wai-course-list:

- Technically check and publish the PR in the wai-website repository 
- Notify @tamsinewing555 in the wai-website PR when the PR is published.
- **Note:** Rémi only skims the preview to make sure nothing is broken.
- Aim to publish the course listing within three business days of the PR being merged.

## Out-of-scope submissions — Letícia 

If a course is determined to be out of scope:

- Close the PR, documenting the reason for the decision.
- Change the status
 Example: Course is only available to enrolled students at a university.
- If spam, [archive the pull request](https://docs.github.com/en/communities/moderating-comments-and-conversations/archive-pull-requests) (no comment needed)
- Move the corresponding project board item to "Out of scope"