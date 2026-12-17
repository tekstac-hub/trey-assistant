# trey-assistant

Lab B9 - GenAI Observability & Tracing (Trey Research multi-source knowledge assistant).

This repository holds only the three Python modules the lab uses:

- `trey_config.py` - the only file learners edit (UNIQUE, CATALOG = the existing workspace catalog, SCHEMA)
- `trey_sources.py` - shared source helpers and the `source_coverage` code scorer
- `trey_assistant.py` - the instrumented assistant (MLflow Tracing)

Clone it into your own Databricks Git folder named `trey-assistant` (no Git credential needed),
stay on `main`, and do not commit or push. Then create the eight lab notebooks
`01_setup_data` ... `08_release` yourself **inside this Git folder** and paste their cells from the
lab guide: the notebooks import these modules from their own folder.

The lab never creates a Unity Catalog catalog: it uses the workspace catalog that Azure Databricks
created with the workspace, and creates only the schema `trey_ops` (or uses `default`).

The planted fault is in `trey_assistant.py`, function `_load_index`: it does not filter on `status`.
Do not apply the fix before Part 5 of the guide.
