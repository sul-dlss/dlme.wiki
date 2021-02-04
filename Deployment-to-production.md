Steps for deploying everything to production

## Update Solr AMI using EC2 Image builder
 Use the EC2 Image Builder to create an EC2 image. There is an existing one there use that to update things.

## Update terraform organization to use new Solr AMI
Note: This causes some amount of downtime as Solr is configured via IP address and not through AWS DNS routing

## Reindex
Reindex the content in the environment

## Cut a release
Cut a release of the project, which should trigger a build and docker image. Do this by creating a release in the GitHub UI, using a version number _**without**_ a prefix of `v`.

## Run the migrations on hosts
Using the guide here: https://github.com/sul-dlss/shared_configs/blob/dlme-dev/remote_db_migrations.md run the migrations on selected hosts.

## Update terraform with new release
Developers can update dev and stage. Ops needs to run it in prod.

## Reindex again to get new indexing for content.

## Gelato?