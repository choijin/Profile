---
company: "State Farm"
role: "Data Scientist"
dateStart: "2024-07"
dateEnd: "Present"
---

In my current role, I work on homeowners insurance pricing models and the tooling around model development. Most of my modeling work has focused on production pricing models built on large-scale policy data. I process 10M+ policy records with SQL and PySpark in AWS SageMaker, engineer features from internal and third-party data, and use methods like GBM, LASSO, hierarchical clustering, interaction discovery, and GLM ensemble modeling to improve risk segmentation.

A lot of my recent work has also been about making the modeling workflow more reproducible, where I refactored notebook-based workflows into modular Python packages and helped automate training, validation, and experiment tracking with SageMaker Pipelines and MLflow. This has made the work easier to rerun, test, and compare across model iterations.

More recently, I have been developing agentic workflows using reusable agent skills to automate repetitive engineering tasks, including code reviews, documentation, model version updates, and repository validation. I also implemented a FastMCP server that exposes custom Python tools, enabling AI agents to retrieve and analyze feature-selection outputs during model development.

On the data engineering side, I develop automated production testing and validation pipelines using PySpark, SQL, and SageMaker Processing Jobs to ingest and transform large-scale insurance records from an enterprise data lake. These pipelines verify production rating calculations against expected model outputs and identify implementation discrepancies. This work has helped detect production rating errors, mitigate incident severity and reduce operational risk.