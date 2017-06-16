In general, people showed their interest with the following proposal:
- `/TR/shortname/ed/`: editor's draft (outside the /TR space) associated with the document returned by /TR/shortname/
- `/TR/shortname-n/` still points to the latest published version of the
level n
- `/TR/shortname/all`: cover page with list of the different versions
- `/TR/shortname/latest/`: the latest version of the highest level.
- `/TR/shortname/stable/`: points to the highest level being a REC. If there's no REC, it returns a 404 until one is published
- `/TR/shortname/highest/`: points to the first document in the following list:
     - the highest level being a REC
     - the highest level being a Note (no discontinued document)
     - the highest level being a PR
     - the highest level being a CR
     - the lowest level being a WD
- `/TR/shortname/`: the WG decides whether it should point to the latest or stable version.

This should give enough flexibility to the WGs while normalizing a few links in the TR space.

![List of redirects](https://w3c.github.io/tr-pages/redirect.svg)

Reference:
- https://w3c.github.io/tr-links/versioning/