[Course List](https://www.w3.org/WAI/courses/list/)

### Bug fixes - May 2023
* Organize courses in different languages [#431](https://github.com/w3c/wai-course-list/pull/431)
  * Created two new fields on submission files in case English translation is needed: `english_title` and `original_lang_title`. In the case of `english_title` not empty, it creates a span with the value of `original_lang_title`. This guarantees that the title value will remain in its original and unaltered form, ensuring its integrity for features such as sorting.
* Fix sorting [#436](https://github.com/w3c/wai-course-list/pull/436)


## History of changes after Butterfly review - September 2022

* Included Content Author modules for WAI Curricula [#374](https://github.com/w3c/wai-course-list/issues/374)
* Updated readme to provide the links to the Course List and submission form [#359](https://github.com/w3c/wai-course-list/issues/359)
* Included information on the submission form about how to address courses in a language other than English [#347](https://github.com/w3c/wai-course-list/issues/347)
* Bug fixes [#342](https://github.com/w3c/wai-course-list/issues/342)


***

* Combine Cost filters for "Free of charges", and "Free, with certificates for purchase" [#336](https://github.com/w3c/wai-course-list/issues/336)
* Add scope information on the submission form [#321](https://github.com/w3c/wai-course-list/issues/321)
* Promote W3Cx accessibility course [#317](https://github.com/w3c/wai-course-list/issues/317)
* Update acknowledgments [#328](https://github.com/w3c/wai-course-list/issues/328)
* Change order of Type of resource [#303](https://github.com/w3c/wai-course-list/issues/303)
* Combine Type of resource for "Graduate program", and "Undergraduate program" [#303](https://github.com/w3c/wai-course-list/issues/303)
* Included new field for type of registration [#302](https://github.com/w3c/wai-course-list/issues/302)
* Revised date text in footer [#345](https://github.com/w3c/wai-course-list/pull/345/files)
* Added description for social media [#341](https://github.com/w3c/wai-course-list/pull/341/files)

## History of changes after Butterfly review (Course list page only)

Current version: [Course List](https://deploy-preview-293--wai-course-list.netlify.app/courses/list/)

* Page title modified
  * Originally: Course List of Digital Accessibility Education, Training, and Certification
  * New title: Course List - Digital Accessibility Education, Training, and Certification
* Disclaimer main box order
  * Moved to the end of the page to have a more meaningful headings order
  * Be consistent with other WAI resources
* "Current filter criteria" heading removed - modified to paragraph
* "Details" link heading removed - modified to paragraph
* Clearer dates: modified how the "Content updated" and "Listing updated" were displayed
* New heading level 2 "Courses" for the results column
* "Showing X from Y courses" heading removed - modified to paragraph

## History of changes since monkey review

Current version: [List of Accessibility Courses](https://wai-course-list.netlify.app/)

### Overall
* Audience
  * Included a "General" option
* Format - Changed to:
  * Face-to-face: participants are required to attend on-site teaching sessions
  * Online: participants are required to complete online teaching sessions
  * Blended: participants are required to attend on-site and online teaching sessions
  * Hybrid: participants can choose to attend on-site or online teaching sessions 

### List of Accessibility Courses
* Introduction text revised to say "digital accessibility" instead "web accessibility"
* Disclaimer note changed to:
  * "Information on this page is submitted by providers and others. W3C does not endorse specific courses. See [Important Disclaimer](https://wai-course-list.netlify.app/course-list/#disclaimer)."
* Included an additional information on the filters feature to inform users that the content will be automatically updated - based on the WCAG QuickRef:
  * “Changing filters will change the listed courses.”
* Changed search box placeholder to better inform users on the capabilities of this field:
  * "Search courses by title, provider, or topic"
* Total of courses is now always being displayed (Showing X from Y courses)
* External link icon removed
* Expired courses - Included a note to better inform users
  * "Please note that this course may no longer be available"
### Submit a course, training, or certification on web accessibility
* Information on how to update or remove courses is now provided
  * "If you wish to update any information or remove a course included in this list, please contact us via e-mail to the editors group list: [group-wai-list-courses@w3.org](mailto:group-wai-list-courses@w3.org?subject=Update%20course)"
* Change information about public information to simplify and avoid technical jargons:
  * “All information will be publicly available on our GitHub repository.”
* Country - additional information changed to:
  * In which country or countries is the provider?
* WAI-Curricula additional information changed to:
  * "WAI Curricula on Web Accessibility is a framework to help you create courses on digital accessibility, or to include accessibility in other courses. WAI Curricula provides a set of learning outcomes, topics and assessment ideas covering accessibility foundations that apply broadly, and specific skills for developers, designers and content authors. [See more information about WAI Curricula Modules](https://www.w3.org/WAI/curricula/).
If applicable, indicate the WAI Curricula modules that your resource covers."
* Scheduling - additional information changed to:
  * Indicate the attendance requirements for this resource. Choose as many as apply.
* Platform - Changed the input element from a text field to a multi-line element to make it more clear that it allows additional platforms
* Availability - changed to:
  * From: Indicate when this resource will become available
  * Until: If applicable, indicate the date this resource will no longer be available
* Form button changed to:
  * Review and submit information
* Preview window:
  * Top button to close window is now an X icon 
  * Changed labels of the two bottom buttons to:
    * Close preview and go back to the form
    * Submit information
* More information about the process is now provided:
  * Guidance comments at the end of the form is now replicated at the top of the form, and at the preview
    * "When you submit the form, we will strive to review and publish your submission within 2-4 weeks depending on the content. You will receive an email when we have reviewed your submission."
  * Success message changed to:
    * "Thank you for your submission. We strive to review and publish your submission within 2-4 weeks depending on the content. You will receive an email when we have reviewed your submission."
    * Included a link to GH Repo with the following message:
      * "We use GitHub and if you're really curious you can go to [List of Courses GitHub repository](https://github.com/w3c/wai-course-list/pulls/) to see your information (JSON format)."
  * Failure message changed to:
    * "An error has occurred. Please try again and if the error continues contact us via GitHub or via e-mail to the editors group list: [group-wai-list-courses@w3.org](mailto:group-wai-list-courses@w3.org?subject=Something%20went%20wrong)"


Open issues (enhancements or to be further discussed)
* Publication deadline
* Managing expired courses
* Export form feature
* Share link with filtered state
* Order by Level
* Included access keys:
  * r - results
  * f - filters








