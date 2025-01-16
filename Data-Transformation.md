## Apache Airflow for DLME

Introduction to what airflow is and how it is being used for DLME

### Resources

- [The dlme-airflow repository](https://github.com/sul-dlss/dlme-airflow)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [DLME-Airflow (Application)](https://airflow.dev.dlmenetwork.org/)

### Terms

- [DAG: (Directed Acyclic Graph)](https://airflow.apache.org/docs/apache-airflow/stable/concepts/dags.html?highlight=dag)

### DAG Dashboard

![DLME Airflow dashboard](https://github.com/aaron-collier/documentation/blob/ca1874859263f3c60e31f544978edd23b0cce40c/dlme-airflow/images/airflow_dashboard.png)

#### Important features

- Enable/Disable DAG: A DAG will not run (even manually) unless enabled
- DAG name & tags: Clicking on the label will display the DAG
- Runs: Displayed in Successful/Running/Failed order. Clicking each will display a list of dag runs
- Schedule: How is this DAG scheduled - following cron syntax and special commands (i.e. `@yearly`, `@once`)
- Last Run: Links to DAG view from the most recent DAG run
- Play: Manually trigger the DAG
- Reload: Refresh the DAG definition
- Delete: Delete the DAG

### Default DAG Display - Tree View

**NOTE:** This is the default display when navigating into a DAG. As a DAG grown in complexity, the task display can become hard to understand in the tree view - though the grid view of dag runs can be helpful when debugging.

![DAG Display - Default, Tree View](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_dag_tree_view.png)

### DAG Display - Graph View

This DAG view is generally more appealing and understanding. It displays and updates as a DAG runs, therefore the visual representation of where in the task list a particular dag run is can be very helfpul.

Here we see a simple DAG with five (5) tasks:

- configure_git
- validate_metadata_folder
- clone_metadata
- pull_metadata
- finished_pulling

The graph display makes it clear than `validate_metadata_folder` results in a branch between `clone_metadata` and `pull_metadata` and runs after configure_git. The final task, `finished_pulling` is a `DummyOperator` - a place holder task used for control flow.

![DAG Display - Graph View](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_dag_graph_view.png)

The border color of the tasks in this display is important, and a key is provided at the top of the display. Here we see that `configure_git`, `validate_metadata_folder`, `clone_metadata`, and `finished_pulling` each have a dark green border indicating `SUCCESS`. The `pull_metadata` task has a pink border, indicating `SKIPPED`. 

This indicates that:

1. `configure_git` ran and completed with a `SUCCESS` state.
1. `validate_metadata_folder` then ran and completed with a `SUCCESS` state. It also returned a value that forced triggering of `clone_metadata` and skipping of `pull_metadata`.
1. `finished_pulling` captured the flow between `clone_metadata` and `pull_metadata` and ended in a `SUCCESS` state.

#### Viewing Task Information

##### Hovering over a task

When displaying a DAG run, hovering over a task will display information about the task run:

![Hover over a task in graph view](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_task_hover.png)

##### Clicking on a task

Clicking on a task in graph view opens a modal to dive deeper into a task run instance. Most helpful features are:

- Log: Any log output from the individual task instance. This is very helpful as individual task logs not lost in a full DAG or application log.
- Run: Run an individual task.

![Click on a task in graph view](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_tssk_click.png)

### Browse DAG Runs

![Browse dag runs](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_dashboard_dag_runs.png)

### View a DAG Run

![View a task run with collapsed task groups](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_taskgroups_collapsed.png)

Here we see a DAG run display for a DAG that includes TaskGroups. TaskGroups represent a reusable task structure that can be included in many DAGS without code duplication.

#### Expanded TaskGroup

Here we see the `validate_metadata` DAG from above included as a task within this DAG as a TaskGroup. This allows us to reuse this set of tasks in any DAG without code duplication.

![Task view with expanded task group](https://github.com/aaron-collier/documentation/blob/a8be5f3e5fa1a8e09f9feb92d3f93386aebf7bf8/dlme-airflow/images/airflow_taskgroup_expanded.png)

#### Complex TaskGroup

TaskGroups are a very useful tool for complex sets of tasks, as well as generating tasks to make writing DAGs easier. Here we see a complex set of 20 harvest tasks that were generated based on the provider configuration and run in parallel.

![Complex task group display](https://github.com/aaron-collier/documentation/blob/ef766edaf0e21d060d83968bfd10008820970d04/dlme-airflow/images/airflow_taskgroup_complex.png)

Airflow is used to manage Extract, Transform, and Load (ETL) automation for DLME. It manages the execution and reporting around sequences of tasks called Directed Acyclic Graphs (DAGs), which are sequences of executable tasks, where there are no loops in the sequence. A diagram of a DLME ETL DAGs for one provider will make this clear:

<img width="1602" alt="Screen Shot 2022-09-23 at 1 52 50 PM" src="https://user-images.githubusercontent.com/37662787/192027897-a6e47f1d-bdae-409f-96b8-76e01eb4a187.png">

The above diagram shows the DAGs for Harvard University, which has two collections. Each box represents a task that is executed if and when the prior task succeeds. The tasks and descriptions are:
* provider_collection_harvest: triggers a harvest task to harvest metadata from the data provider and converts it to a csv file.
* sync_collection_metadata: syncs the metadata in Amazon S3; this is where the data is stored.
* transform_provider_collection: triggers a traject config to transform the csv file into a jsonnd file conforming to the DLME [application profile](https://github.com/sul-dlss/dlme/blob/main/docs/application_profile.md).
* index_provider_collection: indexes the ndjson file in the [DLME dev environment](https://dev.dlmenetwork.org/transform)
* provider_collection_harvest_report: generates a coverage and data quality report that can be used by DLME data providers to understand how we transformed their data, and surface data coverage, quality issues.
* provider_collection_harvest_send_report: sends the above report to a number of pre configured email addresses.

## Configuring the airflow catalog
DLME currently maintains the following intake drivers:
* `hathi_trust`: Used for harvesting metadata from Hathi Trust collections.
* `iiif_json`: Used for harvesting IIIF v2 collections.
* `iiif_json_v3`: Used for harvesting IIIF v3 collections.
* `json`: Used for harvesting collections from custom json APIs.
* `oai_xml`: Used for harvesting OAI-PMH collections.
* `sequential_csv`: Used for harvesting csv files.
* `xml`: Used for harvesting collections from custom xml APIs.

### Adding a new catalog

To add a new catalog, first add an entry in the [catalog.yaml file](https://github.com/sul-dlss/dlme-airflow/blob/main/catalogs/catalog.yaml), then create a new catalog file (make sure the file name matches the entry in catalog.yaml). Find another catalog entry that uses that same driver to use as a template for filling out the catalog.

## Harvesting data

To harvest data locally for the purpose of mapping, you have two options:

### Spin up Airflow & trigger the DAG

From the Airflow directory:

* run: `docker build . -f Dockerfile --tag suldlss/dlme-airflow:latest`
* run: `docker compose up`
* navigate to `https://localhost:8080/`
* login username=airflow, password=airflow
* manually trigger the DAG and look for the data in the `dlme-airflow/working` directory. You can use the csv file for easy exploration but the data will be mapped from the json file.

## Writing the Traject config file to map the data

## Quality assurance testing the Traject config