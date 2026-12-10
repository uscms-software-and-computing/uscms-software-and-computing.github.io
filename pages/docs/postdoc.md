---
permalink: /docs/postdoc.html
layout: default
title: Information to add or update postdoc page
pagetype: doc
---

### Adding a New Research Initiative Page

#### US CMS S&C website
You should submit a pull request with the photo, a markdown file with the summary information above, and your proposal to this repo:

<https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io>

* Add a photo named `First-Last.jpg` or `.png` to the [assets/images/team folder](https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io/tree/master/assets/images/team). It should be 320x240 pixels.
* Add a pdf of your proposal named `First-Last.pdf` to the [assets/pdfs folder](https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io/tree/master/assets/pdfs).
* Add a "`<your github username>.md`" file to the [postdoc folder in the website repository](https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io/tree/master/pages/postdocs). Here is an example:

```yml
---
layout: postdoc
pagetype: postdoc
shortname: <your GitHub user id>
permalink: /postdocs/<your GitHub user id>.html
postdoc-name: <Your Name>
title: Post-doctoral researcher
active: True
dates:
  start: <start date>
  end: <end date>
photo: /assets/images/team/<First name>-<Last name>.jpg
institution: <Your institution>
e-mail: <Your email>
project_title: <Project title>
project_goal: >
    Short descrition of your project, 1-2 sentences

proposal: /assets/pdfs/<First name>-<Last name>.pdf
presentations:
  - title: "<Presentation Title"
    date: "Presentation Date"
    url: <Presentation materials link>
    meeting: <Meeting name>
    meetingurl: <Meeting url - indico link, etc.>
    recordingurl: <Recording url> (Optional)
current_status: >
  A placeholder for status updates
---
```

### Updating a Research Initiative page

You should submit a pull request with updates to this repo:

<https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io>

Generally the updates would be to the presentations (see below for details)  and the current status.  Current status can contain some html and markdown.  Here's simple example following a format from other users:

```yml
current_status: >
    <br>
    <b>2026 Q3 </b>
    <br>

    *   Findings on first item
        *   first detail
        *   second detail
    *   Findings on second item
        *   first detail
        *   second detail

    <br>
    <b>2026 Q2 </b>
    <br>

    *   Findings on first item
        *   first detail
        *   second detail
    *   Findings on second item
        *   first detail
        *   second detail

```

You can find additional examples in the [postdoc folder in the website repository](https://github.com/uscms-software-and-computing/uscms-software-and-computing.github.io/tree/master/pages/postdocs).

### Dates
Date format for start and end dates should be -- YYYY-MM-DD -- i.e. 2021-12-31

### Presentations

The meaning of the fields is the following:

  * title - the title of the talk: you made need to place it in double quotes, if certain characters like a colon (":") are included in the title
  * date - the date on which the presentation was made, in the numeric format "YYYY-MM-DD"
  * url - this should be a direct URL to the presentation file (e.g. pdf)
  * meeting - the name of the meeting
  * meetingurl - the URL for the meeting in which the presentation was made
