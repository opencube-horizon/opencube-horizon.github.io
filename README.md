# OpenCUBE User Documentation

This repository contains the source code of the OpenCUBE User Documentation.

## Adding content

The documentation is auto-generated based on the Markdown-files listed in `private/` via [`properdocs`](https://properdocs.org/). If you want to modify or add new content, proceed as follows:

- create or edit the Markdown file you target
- if you created a new file:
	- edit the `SUMMARY.md` file in the directory containing your file
- (optional, but recommended): check the status by locally running properdocs via:
	- `pip install properdocs mkdocs-literate-nav properdocs-theme-readthedocs`
	- `properdocs serve --dev-addr localhost:8088`
- commit your changes and push them to the repository
	- a GitHub CI job auto-builds and deploys the page

> Note: intra-docs links must target the file name _without_ suffix
> example: linking to file `private/user/slingshot/slingshot.md` from file `private/user/hardware.md` is achieved via: `[Slingshot](../slingshot/slingshot)`