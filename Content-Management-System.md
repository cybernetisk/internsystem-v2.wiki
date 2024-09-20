# Overview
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

<img src="https://github.com/user-attachments/assets/83e0cefe-80cd-4910-8d0f-b1cf3e74d4b9" alt="available cms web pages" width=500/>

<img src="https://github.com/user-attachments/assets/4e946ad5-31e6-4182-af88-f402c7833cff" alt="cms page editor" width=500/>

<br><br>

## Development

### Datasets

The CMS offers two datasets: _production_ and _development_.

_development_ is a playground for local development, while changes to _production_ will be shown on cyb.no.

### CORS
Cross-origin resource sharing (CORS) is a mechanism to safely bypass the [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy). What this means is that it allows a web page to access restricted resources from a server on a domain different than the domain that served the web page. Go the [CORS wikipedia](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) for more information.

While the volunteer system can be configured via an environment file to be hosted on any endpoint, the CMS is only accessible via the following endpoints:
* https://cyb.no
* https://dev.cyb.no
* http://localhost:3005

Attempting to run the volunteer on any other endpoint will cause the request to be blocked.

However, this can also be configured. To update the allowed endpoints, visit the volunteer systems [Sanity Project](https://www.sanity.io/organizations/onCT2KIP5/project/p4dmwf04).



