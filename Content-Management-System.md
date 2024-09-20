# CMS Overview
The volunteer system uses [Sanity.io](https://www.sanity.io) as the content management system (CMS), with a non-profit growth plan.

The content on cyb.no is editable through Sanity Studio.

Contact easvebak@uio.no to request access.

<br>

## Sanity Studio

Sanity Studio allows editing CYB's information pages, such as the _Home_ or _About CYB_ pages. A page contains the following:

| field | description |
| -- | -- |
| Title | The text to be displayed on the top of a page |
| Header | An optional sub-title which can be displayed on a page, under the title (WIP) |
| Page content | A list of page-block information. The page-block contains fields for rich-text* and images |

<sub>*Currently, there are limited rich-text options for these pages, but bold text and bullet points are included.</sub>

<img src="https://github.com/user-attachments/assets/83e0cefe-80cd-4910-8d0f-b1cf3e74d4b9" alt="available cms web pages" height=500/>

<img src="https://github.com/user-attachments/assets/4e946ad5-31e6-4182-af88-f402c7833cff" alt="cms page editor" height=500/>

<br><br>

## Development

### Datasets

The CMS offers two datasets: _production_ and _development_.

_development_ is a playground for local development, while changes to _production_ will be shown on cyb.no.

## CORS origins

The CMS is only accessible via the following endpoints:
* https://cyb.no
* https://dev.cyb.no
* http://localhost:3005

Attempting to run the volunteer on any other endpoint will cause the request to be blocked.



