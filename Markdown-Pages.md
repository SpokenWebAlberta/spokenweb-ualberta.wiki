## Located:

- Exhibits and Events each have their own subfolder in the main directory.
<img width="175" alt="pages-2" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/b296ccaa-4936-475b-bca8-be4f5a1a60a2">

- All other pages are in the 'pages' subfolder.
<img width="150" alt="pages-1" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/48a42b9c-2d80-4c30-9a7f-0523d5e6fac1">

## Markdown
- All pages (including exhibits and events) are saved as Markdown (.md) files.

### What is Markdown?
- Markdown is a lightweight coding language, used to format plaintext documents.
- Markdown files can be edited directly on GitHub, like a word processor.
- When the website is generated, the Markdown files are converted into HTML.
- Markdown can also be combined with HTML and CSS stylesheets to add elements like images.
- See: [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet)

### Markdown Frontmatter
- The 'front matter' is located at the top of a Markdown page, in-between triple-dashes.
- **e.g.**

```
---
layout: event
title: Conversation on Listening Methodologies with Kit Dobson
event_date: "2022-10-12"
event_time: 3:00-4:30 PM MT
event_end:
event_location: The University of Alberta
event_room: Salter Reading Room, HC-3-95
permalink: /events/conversation-on-listening-methodologies-with-professor-kit-dobson/
featured_image: /img/Kit-Dobson.jpeg
description: "Join us for a conversation with author Kit Dobson on methodologies of listening and the ways they might open up alternative forms for scholars."
---
```
### Layouts
- While page <i>content</i> is created and edited in Markdown... the page <i>layout</i> is built as a separate html files (See: [Layouts](https://github.com/SpokenWebAlberta/spokenweb-ualberta/wiki/Layouts)).
- The 'layout' has a special field in the Markdown front matter.
- Use the 'exhibit' layout for exhibits, 'event' for events, and 'default' for all other pages.
- **e.g.**
```
layout: default
```
