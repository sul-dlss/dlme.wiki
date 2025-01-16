There are three DLME environments:
* [production](https://dlmenetwork.org/library): Our production environment that users interact with.
* [review](https://dlme-review.stanford.edu/library): Used for developing new application features and iterating on data mapping.
* [stage](https://dlme-stage.stanford.edu/library): This is not for staging features. This is a data staging environment used for staging data for partner review.

## Syncing DLME environments

Once the data manager has worked through any mapping issues, data should be loaded in the staging environment for partner review. After incorporating partner feedback, or after a month has passed with no feedback from the data provider, the data should be loaded into the production environment.

Data in the review environment should be cleared regularly. The data in this environment should represent the latest state of the data coming out of the ETL pipeline. In most cases, it should not be more than three months old.

Curatorial settings should be applied in the development environment, tested, then applied in the development environment. Some curatorial work will require different settings in the development environment (e.g. enabling display on some facets that should not be displayed in production). For that reason, settings cannot be exported from development and imported to the production environment. Full curatorial documentation is available [here](https://github.com/sul-dlss/dlme/wiki/Curatorial-work).
