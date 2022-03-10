## Browse groups and categories

## Collection review

## Data mapping review

## Syncing curatorial settings across environments

Curatorial settings should be applied in the development environment, tested, then applied in the user acceptance testing environment. Once the user acceptance testing environment is configured correctly, the curator settings can be exported and imported into the production environment. Some curatorial work will require different settings in the development environment (e.g. enabling display on some facets that should not be displayed in production). For that reason, settings cannot be exported from development and imported to the user acceptance testing and production environments. The purpose of each DLME environment is documented [here](https://github.com/sul-dlss/dlme/wiki/DLME-environments).

