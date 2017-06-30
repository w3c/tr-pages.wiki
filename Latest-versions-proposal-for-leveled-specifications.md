In general, people showed their interest with the following proposal:
- `/TR/shortname/ed/`: editor's draft (outside the /TR space) associated with the document returned by /TR/shortname/
- `/TR/shortname-n/` still points to the latest published version of the
level n
- `/TR/shortname/all`: cover page with list of the different versions
- `/TR/shortname/upcoming/`:
     - the latest version of the highest level not obsoleted/rescinded/retired
     - the obsoleted/rescinded/retired document
- `/TR/shortname/latest/`: points to the first document in the following list:
     - the highest level being a CR, a PR, or a REC that is not obsoleted or rescinded
     - the highest level being a Note if not retired
     - the lowest level being a WD
     - the obsoleted REC or the rescinded REC
     - the retired Note
- `/TR/shortname/`: the WG decides whether it should point to the `upcoming` or `upcoming` versions.

Those algorithms are ignoring deprecated drafts (ie drafts that got a new dated version).

This should give enough flexibility to the WGs while normalizing a few links in the TR space.

In terms of redirects, we would have a proxy for `/TR/shortname/`, `/TR/shortname/shortname-n/`, `/TR/shortname/upcoming/` and `/TR/shortname/latest/`.
Only `/TR/shortname/ed/` will actually redirect (307) to the editor's draft.

![List of redirects](https://rawgit.com/w3c/tr-pages/master/redirect.svg)

Reference:
- https://w3c.github.io/tr-links/versioning/