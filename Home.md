> Use this file to gather the content required for the pattern overview. Copy this draft-patten-template.md file, replace with your own content for each of the sections below, and attach your file to the GitHub tracking issue for your pattern.

> For full details on requirements for each section, see "Write a code pattern overview" on w3 Developer: [https://w3.ibm.com/developer/docs/content/write-overview/](https://w3.ibm.com/developer/docs/content/write-overview/)

# Short title

AI models explained using Cortex Certifai

# Long title

Build a system to generate a method for explaining Black box AI models using Cortex Certifai

# Author

> Provide names and IBM email addresses.

* Sharath Kumar RK <sharrkum@in.ibm.com>
* Manjula Hosurmath <mhosurma@in.ibm.com>

# URLs

### Github repo

> "Get the code": https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai

* GitHub URL

### Other URLs

> "View the demo": Provide the link to YouTube video of a recorded demo of the pattern. This is STRONGLY recommended. If you have other videos of demos or running apps, describe them here and add the URL below.

* Video URL - NA
* Demo URL ---NA 

# Summary

Trust is the foundation of digital systems. Without trust, AI cannot deliver on its potential value. However, machine learning models often function inside black-boxes. This has resulted in significant business risks that hampers Enterprise AI adoption. Cortex Certifai detects and scores 6 dimensions of AI business risk: performance, bias/fairness, explainability, robustness, compliance, and data drift. Cortex Certifai evaluates AI models for robustness, fairness, and explainability, and allows users to compare different models or model versions for these qualities.

# Technologies

* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/)
* [Machine Learning](https://developer.ibm.com/technologies/machine-learning/)
* [Deep Learning](https://developer.ibm.com/technologies/deep-learning/)
* [Data Science](https://developer.ibm.com/technologies/data-science/)

# Description

Cortex Certifai generates the first-ever composite trust score, the AI Trust Index, that measures data and model risks related to Performance, Data Quality, Robustness, Explainability, Fairness, and Compliance. Certifai can be applied to any black-box model including machine learning models, statistical models, business rules, and other predictive models and works with a variety of input data.

Certifai is available in three Editions:

**Certifai Toolkit**		
Everything you need to create, run, and view scans locally. 

**Certifai Pro**
Single-user deployment running in a cloud-hosted VM	

**Certifai Enterprise**
Multi-user server deployment running in Kubernetes, plus the Certifai AI Risk Assessment Questionnaire and Policy Select compliance toolset. 

This code pattern demonstrates how to use Certifai Toolkit for creating scans to evaluate the performance of multiple predictive models using IBM Watson Studio platform.

# How does Certifai work?

Data Scientists create scan definitions, which are comprised of:

One or more trained models that they want to evaluate
A single curated dataset (NOTE: For explanations a subset of the dataset may be used.)
Models are evaluated/scored for one or more of the following:

**Performance Metric:** This is a measurement that the data scientist has provided test data to calculate or pre-calculated scores for in the model definition. (e.g. Accuracy)

**Robustness:** measures how well models retain an outcome given changes to the data feature values. The more robust a model is, the greater the changes required to alter the outcome.

**Fairness by group:** measures the difference required to change the outcome for different groups implicit in a feature given the same model and dataset. For example, implicit groups male, female, and nonbinary belong to the feature, "gender". A fair model shows that all 3 groups require a similar amount of change to alter the results.

**Explainability:** measures the average simplicity of counterfactual explanations provided for each model. An explanation that requires a single changed feature will score 100%. Explanations that require more changed features will score lower.

**Explanations:** display the prediction provided through the generation of counterfactuals for the change that must occur in a dataset with given restrictions to obtain a different outcome. To alter an outcome some dataset feature values must change while others remain constant. Each observation row of the dataset is displayed in a table that shows the changed features, as well as the original values and counterfactual values for that feature. Users can explore the entire dataset one observation at a time to understand what features changed and by how much to obtain a different result.

Business decision makers and Compliance Officers are able to view the evaluation comparison visualizations and scores to select the best models for business goals and to identify whether or not models meet thresholds for robustness, fairness, and/or explainability.

Data Scientists can use the evaluation results to improve models and model training to provide more trustworthy AI models.

# Flow

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/architecture.png)

1. Log in to Watson Studio powered by spark, initiate Cloud Object Storage, and  create a project.
2. Upload the .csv data file to Object Storage.
3. Load the Data File in Watson Studio Notebook.
4. Install Cortex Certifai Toolkit in the Watson Studio Notebook.
5. Visualization for explainability and interpretability of AI Model for the three different types of Users.

# Instructions

Steps using Cortex Certifai on Watson Studio


1. [Create an account with IBM Cloud](#1-create-an-account-with-ibm-cloud)
1. [Create a new Watson Studio project](#2-create-a-new-watson-studio-project)
1. [Add Data](#3-add-data)
1. [Create the notebook](#4-create-the-notebook)
1. [Insert the data as dataframe](#5-insert-the-data-as-dataframe)
1. [Run the notebook](#6-run-the-notebook)
1. [Analyze the results](#7-analyze-the-results)

## 1. Create an account with IBM Cloud

Sign up for IBM [**Cloud**](https://console.bluemix.net/). By clicking on create a free account you will get 30 days trial account.

## 2. Create a new Watson Studio project

Sign up for IBM's [Watson Studio](http://dataplatform.ibm.com/). 

Click on New Project and select per below.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/create_prj.png)

Define the project by giving a Name and hit 'Create'.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/def_prj.png)

## 3. Add Data

[Clone this repo](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai)
Navigate to [data/assets](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/tree/main/data/assets) and save the file by name `german_credit_eval.csv` on the disk. The dataset will be available under the Certifai toolkit which was downloaded in the previous step.

Click on Assets and select Browse and add the csv file from your file system.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/add_asset.png)

## 4. Create the notebook

* Open [IBM Watson Studio](https://dataplatform.ibm.com).
* Go to the project and click on Add 
* Click on `Create notebook` to create a notebook.
* Select the `From URL` tab.
* Enter a name for the notebook.
* Optionally, enter a description for the notebook.
* Enter this Notebook URL : https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/notebooks/WS_classifier.ipynb
* Select the runtime (8 vCPU and 32GB RAM)
* Click the `Create` button.

After the notebook is imported, click on `Not Trusted` and select the option as Yes to trust the source of the notebook.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/not_trusted.png)

`This notebook has been created to demonstrate the steps for building the model using Watson Studio platform. For other usecases, the notebook has to be created from scratch.`

## 5. Insert the data as dataframe

Click on 0010 icon at the top right side which will bring up the data assets tab.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/add.png)

Click on Insert to code dropdown and select the option Insert Pandas Dataframe.

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/insert_dataframe.png)

## 6. Run the notebook

When a notebook is executed, what is actually happening is that each code cell in
the notebook is executed, in order, from top to bottom.

Each code cell is selectable and is preceded by a tag in the left margin. The tag
format is `In [x]:`. Depending on the state of the notebook, the `x` can be:

* A blank, this indicates that the cell has never been executed.
* A number, this number represents the relative order this code step was executed.
* A `*`, this indicates that the cell is currently executing.

There are several ways to execute the code cells in your notebook:

* One cell at a time.
  * Select the cell, and then press the `Play` button in the toolbar.
* Batch mode, in sequential order.
  * From the `Cell` menu bar, there are several options available. For example, you
    can `Run All` cells in your notebook, or you can `Run All Below`, that will
    start executing from the first cell under the currently selected cell, and then
    continue executing all cells that follow.

## 7. Analyze the results

After we run all cells in the notebook, the scan results are uploaded onto object storage which can be downloaded by following these steps. Login to [IBM Cloud](https://cloud.ibm.com/), navigate to `Dashboard` on the left hand side and click on `Storage`. Click on the bucket name which is an extension of the project name in Watson Studio and select the `scan_results.csv` file for downloading it.

Cloud Object Storage
![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/cos.png)

Download results file
![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/dwn_scan_results.png)

View results file
![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/scan_results.png)


## How to run the scan locally using CLI

* Create a folder in your local file system, [Download this repo](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai) into the folder and unzip it. 
* `Please make sure that you have installed Python version 3.6 or higher.`
* Open a command prompt, CD into the subfolder of notebooks and type `Jupyter Notebook`. When the notebook is launched, select the notebook by name `regressor.ipynb` and run all the cells using top down approach. 
* After we run the cells, the scan is complete and results are stored in the current directory of the notebook under `reports` folder. 
* Open a new command prompt, CD into the `reports` folder and type the command `certifai console reports`. This will start the flask server and the UI is ready for review.
* Launch the UI at http://localhost:8000/ and the scan reports along with comparitive analysis are ready for review and analysis.

### Scan results for Classification usecase - Predict Fraud

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/scan_results_c.png)

**Comparative analysis**
![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/scan_details_c.png)


### Scan results for Regression usecase - Predict Customer spend

![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/scan_res_r.png)

**Comparative analysis**
![](https://github.com/IBM/blackbox-ai-models-explained-using-cortexcertifai/blob/main/images/scan_details_r.png)

**Note :** The scan results are dependent on the input dataset. If we change the input data, the scan results change accordingly. 


# Components and services

## Included components

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market. This code pattern uses Cloud Object Storage.

* [Cortex Certifai](https://www.cognitivescale.com/certifai/)

# Runtimes

> Indicate languages or environments your pattern code requires, if applicable. (java, javascript/node, .net, swift, go, php, python, ruby, etc.)

* Python

# Related IBM Developer content

> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc..

* [title](url): description
* [title](url): description

# Related links

> Provide any non-IBM Developer resources that you need to link to that are NOT components or services

* [Red Hat Marketplace](https://marketplace.redhat.com/en-us)