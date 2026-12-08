# ENV527 Earth Observation Data Programming – 2027 Unit Plan

> **Draft for the November 2027 offering.** Details may change before the unit starts. The unit outline on Learnline is the official record of assessment requirements and due dates.

## Welcome to ENV527

Every few days, satellites photograph every corner of the Northern Territory. That record holds answers to real questions: where fire has burnt, how vegetation is changing, and what is happening to the country we manage. In ENV527 you will learn to find those answers yourself, with code.

You don't need any programming experience. We start with the basics of Python and, over ten days, build up to the tools professional Earth observation analysts use today: cloud-optimised imagery, STAC catalogues, scalable processing and machine learning. You will work in the cloud on Digital Earth Australia's platform, with free and open data, so everything you learn is yours to keep using after the unit.

Every day is hands-on. You get working scripts, change them, extend them, and by the second week you are designing your own analysis of an NT site. You finish by presenting an academic poster on a project you chose, backed by a GitHub repository that shows employers exactly what you can do.

If you want skills that are in demand across environmental science, geospatial science and sustainability, this unit is a strong place to start. I look forward to working with you in November.

**Dr Richard Crabbe**, Unit Coordinator, Senior Lecturer in Remote Sensing

## Overview

ENV527 runs in 2027 as a 10-day intensive (Mon 8 Nov to Fri 19 Nov), with required pre-work beforehand and a final assessment due Fri 26 Nov. It teaches Python for Earth observation (EO) from first principles and builds towards cloud-native geospatial workflows.

| Item | Detail |
| --- | --- |
| Unit | ENV527 Earth Observation Data Programming (master's level) |
| Delivery | 10 teaching days, 9:00–4:30 with lunch 12:30–1:30 (6.5 contact hours a day, 65 hours in total) |
| Entry assumptions | Students have completed introductory remote sensing and GIS units. No scripting background is assumed. |
| Platform | Python in Jupyter, with the DEA Sandbox as the main platform, Google Colab as backup and students' own laptops as an optional third choice |
| Teaching approach | Pre-prepared scripts with challenge questions, following a use–modify–create progression |

**Why cloud-native.** EO archives are now too large to download and process locally. Open formats and standards such as Cloud-Optimized GeoTIFF (COG), SpatioTemporal Asset Catalogs (STAC), Zarr and GeoParquet let analysts read only the data they need over HTTPS. The Cloud-Native Geospatial Forum (CNG) promotes these practices on a vendor-neutral basis. ENV527 teaches them entirely in Python, giving students platform-independent skills.

**Teaching approach.** Each day students receive working scripts. Challenge questions at three levels (core, intermediate, extension) require them to modify and then extend the scripts. Students move from using code (Days 1–4), to extending it (Days 5–8), to designing their own pipeline (Day 9 and the final project). This approach draws on the worked-example effect from cognitive load theory and on the PRIMM approach to teaching programming.

## Unit description

> Turn satellite data into answers for environmental management. In this intensive unit, you will learn to program in Python from first principles and use it to analyse Earth observation data at scale, from Sentinel-2 and Landsat imagery to climate and field records, with a focus on the Northern Territory.
>
> You will work with the cloud-native tools now used across the Earth observation sector: Cloud-Optimized GeoTIFFs, STAC catalogues and Digital Earth Australia, with imagery streamed from Amazon Web Services. You will build reproducible workflows that read only the data you need, track fire and vegetation change through time, and classify land cover with machine learning, evaluating accuracy and uncertainty as you go. Everything is done in Python, and you will use Git and GitHub to manage your code and collaborate with peers.
>
> On completion, you will be able to design, implement and evaluate computational workflows for large environmental datasets, judge data quality and model uncertainty, and communicate your findings to technical and non-technical audiences. You will finish with an academic poster on your own project and a GitHub portfolio to show employers. No programming experience is needed; introductory remote sensing and GIS knowledge is assumed.

## Learning outcomes and alignment

All five learning outcomes (LOs) are taught in the schedule and assessed at least twice. AT3 and AT4 assess all five, and AT4 includes live questions on the student's own work.

| LO | Outcome | Taught (days) | Assessed |
| --- | --- | --- | --- |
| LO1 | Evaluate the characteristics, quality, and computational challenges of large-scale environmental and Earth observation datasets. | 3–6 | AT1, AT2, AT3, AT4 |
| LO2 | Critically evaluate the performance, uncertainty, and limitations of advanced predictive models for complex environmental systems. | 5, 7–8 | AT1, AT2, AT3, AT4 |
| LO3 | Design, implement and evaluate computational solutions for processing and analysing complex environmental datasets. | 1–10 | AT3, AT4 |
| LO4 | Interpret and communicate complex environmental data insights clearly, persuasively, and appropriately to diverse technical and non-technical audiences. | 5–6, 9–10 | AT1, AT2, AT3, AT4 |
| LO5 | Work independently and collaboratively to manage and deliver complex analytical tasks and projects. | 1–10 (pair work daily; Git collaboration on Day 8) | AT1, AT2, AT3, AT4 |

## Pre-work (required, before 8 Nov)

Students complete about 8–10 hours of pre-work, released three weeks before the intensive. It is required, not assessed, and it is what makes the intensive achievable for students with no scripting background.

| Task | Time | Purpose |
| --- | --- | --- |
| Sign up to the DEA Sandbox (or open Colab) and run the check notebook, 00_check_environment.ipynb. The own-laptop install is optional | 1 h | Day 1 starts with working software on every machine |
| Python basics notebooks 1–4: variables and data types; lists and dictionaries; loops and conditionals; functions | 5–6 h | Shared starting point in core syntax |
| Set readings on COG and STAC, chosen from the Cloud-Native Geospatial Forum's free online material (cloudnativegeo.org) | 1–2 h | Concepts for Days 4–5 |
| Ungraded diagnostic quiz | 30 min | Identifies students who need support on Day 1 |

Students follow the setup guide (LAPTOP_SETUP.md in the course repo). Students without a suitable laptop arrange a CDU loan laptop before 8 Nov.

## Laptop requirements

Students bring a Windows or Mac laptop. The heavy computing runs in the cloud (DEA Sandbox or Colab), so a modest laptop is enough; more power is needed only for the optional own-laptop install.

**Minimum to take the unit (browser-based: DEA Sandbox or Colab)**

| Component | Minimum | Recommended |
| --- | --- | --- |
| Operating system | Windows 11, or a macOS version that still receives browser updates | Up to date |
| Processor | Any 64-bit dual-core from about the last 6–7 years | Quad-core |
| Memory (RAM) | 4 GB | 8 GB |
| Screen | 13-inch, 1366 × 768 | 1920 × 1080, so code and plots fit side by side |
| Browser | Current Chrome, Edge, Firefox or Safari | Chrome or Edge |
| Internet | Stable broadband | A reliable connection for streaming imagery |
| Other | Webcam and microphone (online AT1 supervision and Teams presentations); a mobile phone (DEA Sandbox login codes) | |

**Optional own-laptop install**

| Component | Minimum | Recommended |
| --- | --- | --- |
| Operating system | 64-bit Windows 10/11, or macOS (Intel or Apple Silicon) | Windows 11 or recent macOS |
| Memory (RAM) | 8 GB | 16 GB |
| Free disk space | 10 GB (environment and course data) | 20 GB, on an SSD |
| Permissions | Able to install software for your own user account | |

**Points for students**

- **Windows 10:** Microsoft stopped security updates in October 2025. It still runs the browser platforms, but Windows 11 is the safer choice.
- **iPads and tablets:** Colab and the Sandbox open in a browser, but coding all day without a proper keyboard and screen is hard. A laptop is strongly recommended.
- **Chromebooks:** these work for the DEA Sandbox and Colab, but not for the own-laptop install.
- **Work laptops:** these often block software installs or GitHub, so check before the unit starts.
- **No suitable laptop:** contact the unit coordinator before 8 November to arrange a CDU loan laptop.

## Daily timetable

Each day pairs a concept session with hands-on practice. Heavier theory sits in the morning.

| Time | Activity |
| --- | --- |
| 9:00–10:30 | Concept session and live-coding demonstration of the day's scripts |
| 10:30–10:45 | Break |
| 10:45–12:30 | Guided practical: run the scripts, then core challenge questions |
| 12:30–1:30 | Lunch |
| 1:30–3:00 | Applied practical on NT data, in pairs: intermediate challenges |
| 3:00–3:15 | Break |
| 3:15–4:30 | Extension challenges, Q&A, and a short recap or exit quiz |

Assessment days (5, 9 and 10) vary this pattern as shown in the schedule.

## Day-by-day schedule and practical activities

Each day has a pre-prepared notebook with challenge questions at three levels. Students complete the core challenges. Intermediate and extension challenges keep stronger students working across the full day. Sites are in the Northern Territory (NT).

### Week 1: Python foundations to geospatial Python

**Day 1 (Mon 8 Nov): Python foundations.** LO3. The AT4 project brief is released today.

- Scripts: `01_python_foundations.ipynb`, covering the pre-work, functions, reading error messages and debugging.
- Core: fix five scripts that contain common errors, and write a function that converts temperatures between units.
- Intermediate: write a function that converts digital numbers to reflectance using a given gain and offset.
- Extension: loop over a list of band names and build a dictionary of band metadata.

**Day 2 (Tue 9 Nov): NumPy and pandas.** LO3.

- Scripts: `02_numpy_pandas.ipynb`, with arrays as images, plus a Darwin station climate CSV and a field-plot CSV.
- Core: change the script to calculate monthly rainfall totals and plot wet against dry season.
- Intermediate: compute NDVI from small NumPy arrays of red and NIR values, and mask invalid pixels.
- Extension: group field plots by vegetation class and summarise them with pandas.

**Day 3 (Wed 10 Nov): vector data with geopandas.** LO1, LO3.

- Scripts: `03_geopandas.ipynb`, covering NT boundaries, fire scars and field plots.
- Core: reproject the layers to GDA2020 / MGA zone 52 and calculate areas in hectares.
- Intermediate: spatial join of field plots to fire scars, and a count of plots burnt in each year.
- Extension: buffer roads and calculate the fire-scar area within each buffer distance.

**Day 4 (Thu 11 Nov): rasters and Cloud-Optimized GeoTIFFs.** LO1, LO3.

- Scripts: `04_rasters_cog.ipynb`, using rasterio and rioxarray for bands, CRS, band maths and a windowed read of a COG over HTTPS.
- Core: change the window to a new NT site and compute NDVI.
- Intermediate: time a windowed read against a full-scene download, and record the file size and time for each.
- Extension: inspect the COG's internal tiling and overviews, and read at a lower overview level.

**Day 5 (Fri 12 Nov): STAC search and formative code check.** LO1, LO2, LO3, LO4, LO5.

- 9:00: each student is assigned a study site for the AT3 report. The same site is used from Day 5 to Day 8.
- 9:15–10:00: formative explain-and-modify check in pairs (not graded). Students take turns to explain a line of their Day 4 code and make a small change, while tutors observe and give feedback. This practises explaining their own code, as in the AT4 questions.
- Scripts: `05_stac.ipynb`, using pystac-client with the Digital Earth Australia and Earth Search catalogues.
- Core: search for Sentinel-2 over your AT3 site and a given date range, and filter by cloud cover.
- Intermediate: load a small time series with odc-stac and plot a single-date RGB.
- Extension: compare the Sentinel-2 and Landsat items available for the same site.
- 1:30–3:00: worked example. The class interprets a pre-trained random forest map of an NT site and its accuracy assessment: what the accuracy figures mean, where the map is uncertain, and how to explain it to a land manager (LO2, LO4). This previews Week 2.
- 3:15–4:30: **AT1 written reflection** (700 words), written in class under supervision.

### Week 2: analysis, modelling and delivery

**Day 6 (Mon 15 Nov): time series at scale.** LO1, LO3, LO4.

- Scripts: `06_timeseries.ipynb`, covering cloud masking, Dask chunking on a small area, NDVI time series and writing to COG and Zarr.
- Core: produce a cloud-masked NDVI time series for the AT3 site.
- Intermediate: change the chunk sizes and record the effect on memory and run time.
- Extension: detect fire scars from the drop in NBR before and after a fire.
- **AT3 checkpoint 1 (process evidence, not graded):** a clean time series for the student's site.

**Day 7 (Tue 16 Nov): classification.** LO2, LO3.

- Scripts: `07_classification.ipynb`, covering extraction of training samples from the stack, a scikit-learn random forest and a classified map.
- Core: train and map the classes for the AT3 site.
- Intermediate: change the predictor set (bands only against bands plus indices) and compare the results.
- Extension: tune the model's hyperparameters with cross-validation.
- **AT3 checkpoint 2 (process evidence, not graded):** a classified map of the student's site.

**Day 8 (Wed 17 Nov): accuracy, uncertainty and Git.** LO2, LO3, LO5.

- Scripts: `08_accuracy_git.ipynb`, covering an independent validation sample, a confusion matrix, overall, producer's and user's accuracy, area-adjusted estimates, and Git basics.
- Core: produce an accuracy assessment for the AT3 map.
- Intermediate: wrap repeated code into reusable functions in a `.py` module.
- Extension: read the reference data from GeoParquet and query it with DuckDB.
- In pairs: each student reviews their partner's code through a GitHub pull request.
- **AT3 checkpoint 3 (process evidence, not graded):** an accuracy assessment, committed to Git.

**Day 9 (Thu 18 Nov): AT2 proposal presentations.** LO1, LO2, LO3, LO4, LO5.

- Morning: students finalise their AT4 project question (the brief is released on Day 1) and prepare the AT2 proposal, with consultations.
- 1:30–4:30: **AT2 proposal presentations** (5 minutes plus 3–5 minutes of questions each). Once their question is approved, students set up the project repo and make a first commit.

**Day 10 (Fri 19 Nov): AT3 drafting and project studio.** LO3, LO4, LO5.

- Morning: AT3 report drafted in class, in a document with version history. Afternoon: project work with one-to-one consultations.
- A practice poster talk-through with peers, using the AT4 poster rubric.
- A plain-language summary exercise: explain the project's result to a land manager or ranger group in 150 words.

## Assessment

There are four summative items, weighted 10%, 20%, 20% and 50%. Each is personalised to the student's own data, site or question. Two are completed live or under supervision, and the other two are verified through process evidence and live questions. None of the items is a hurdle.

| Item | Weight | Timing | Format | LOs |
| --- | --- | --- | --- | --- |
| AT1 Written reflection (700 words) | 10% | Day 5, Fri 12 Nov, 3:15–4:30 | Individual, written in class under supervision | LO1, LO2, LO4, LO5 |
| AT2 Presentation of project proposal (5 minutes) | 20% | Day 9, Thu 18 Nov, 1:30–4:30 | Individual, live, followed by 3–5 minutes of questions | LO1, LO2, LO4, LO5 |
| AT3 Scientific report (1,500 words) | 20% | Drafted in class on Day 10; due Mon 22 Nov 2027, 9:00 | Individual, on the student's assigned study site (Days 5–8) | LO1–LO5 |
| AT4 Final project: academic poster presentation (15 minutes) | 50% | Poster and repo due Fri 26 Nov 2027; presentations in the following week | Individual: academic poster, talked through in 15 minutes, including questions | LO1–LO5 |

### AT1: written reflection (10%)

Students reflect on their own work from Days 1–5, quoting their own results:

- the characteristics, quality and computational challenges of the data they used, including their Day 4 read-time results and memory estimates (LO1)
- the performance, uncertainty and limitations of a classification model, using the worked example and its accuracy assessment from Day 5 (LO2)
- how they would explain the worked-example map, or their own Day 4 NDVI result, to a land manager or ranger group (LO4)
- what they learnt from working in pairs during the afternoon practicals (LO5)

**Authorship:** written in class in 75 minutes under supervision (online students on camera), with access only to their own notebooks. Generic text cannot supply each student's own numbers. Generative AI tools are not permitted during AT1.

### AT2: presentation of project proposal (20%)

Each student presents the proposal for their AT4 project in 5 minutes. The AT4 brief is released on Day 1, so students develop their question during the intensive. The proposal covers:

- the question and NT study site
- the data, its quality and computational challenges, with a memory estimate (LO1)
- the proposed method, and how its performance and uncertainty will be evaluated (LO2)
- clear communication pitched to a mixed audience (LO4)
- a work plan to 26 Nov, with risks and fallbacks (LO5)

The marker asks 3–5 minutes of questions, then approves or adjusts the question.

**Authorship:** delivered live, with individual questioning.

### AT3: scientific report (20%)

A 1,500-word report on the classification of the student's assigned site, built during Days 5–8: introduction, data (LO1), methods with a link to the student's code repo (LO3), results with accuracy and uncertainty (LO2), and a discussion that includes a plain-language summary (LO4). The work is completed independently (LO5).

**Authorship:**

- Each student has a unique assigned site.
- In-class checkpoints at the end of Days 6, 7 and 8 record the work in progress. They are process evidence, not graded.
- The report is drafted in class on the morning of Day 10, in a document with version history.
- Every figure and number must match the student's repo. Markers may ask about any figure or number in the report during the AT4 questions.

### AT4: final project, academic poster presentation (50%)

Students produce an academic poster on their final project and talk it through.

- **Project:** the student's own NT Earth observation question, approved at AT2. It must use a different site or question from the student's AT3 report.
- **Submission (Fri 26 Nov 2027):** an A0 academic poster (PDF), plus the project's Git repo (environment file, README and documented code) as the evidence behind the poster.
- **Presentation (15 minutes, in person or on Teams, week of 29 Nov):** about 10 minutes talking through the poster, then about 5 minutes of questions.
- **Questions** cover the student's own data, methods and results, for example how a figure on the poster was produced. The marker may ask the student to open their repo and show the code behind it.
- **Process evidence:** regular Git commits from Day 9 onwards. A single last-minute commit prompts further questions.
- **Authorship check:** if a student cannot explain how their own results were produced, the marker records this, and the work is referred to CDU's Academic Integrity process.
- **Marking:** against the AT4 poster rubric below.

### Authorship safeguards

| Safeguard | AT1 | AT2 | AT3 | AT4 |
| --- | --- | --- | --- | --- |
| Completed live or under supervision | Yes | Yes | Drafting on Day 10 | Presentation and questions |
| Personalised | Own results | Own question | Assigned site | Own question |
| Process evidence | Own notebooks | No | Checkpoints and version history | Git commits from Day 9 |
| Live explanation of own work | No | Questions | No | Questions on own data, methods and code |

Suspected misconduct, such as near-identical submissions, is referred to the Academic Integrity process, with the evidence above (supervised work, checkpoints, version history, Git commits and the recorded AT4 presentation). Use of generative AI follows the CDU policy below.

### Use of generative AI

CDU policy on referencing the output of artificial intelligence language models applies to every assessment item in this unit. Output text of an AI language model (such as a chatbot) is not treated as the student's own work.

- **Quoted output:** any output text used must be quoted in italics and referenced (AI language model or chatbot name, developer or organisation, date accessed).
- **Paraphrased ideas:** any output ideas used and paraphrased must be referenced in the same way.
- **Prescribed use:** where the lecturer prescribes AI output as an integral part of an assessment item, it must be referenced in the same way.

How this applies in ENV527:

- **AT1:** generative AI tools are not used, because AT1 is written in class under supervision from the student's own notebooks.
- **AT2, AT3 and AT4:** any AI output text or ideas are quoted or referenced as above.
- **Code:** any code generated or substantially changed by an AI tool is marked with a comment that names the tool, its developer and the date accessed. Students must be able to explain all code they submit, including any AI-assisted code, in the AT4 questions.

## AT4 poster rubric

AT4 is marked out of 50, against six criteria. Each criterion is graded in CDU's bands (HD, D, C, P, F); the right-hand column describes HD-level work.

| Criterion | LOs | Marks | HD-level work |
| --- | --- | --- | --- |
| 1. Question and context | LO4 | 5 | A focused, relevant NT question, clearly motivated for the intended audience |
| 2. Data | LO1 | 10 | Evaluates the data's characteristics, quality and computational challenges, including how memory and scale were managed |
| 3. Methods and implementation | LO3 | 10 | A clear, reproducible workflow, shown as a diagram on the poster and matched by documented code in the repo |
| 4. Results, performance and uncertainty | LO2 | 10 | Results with accuracy and uncertainty, critically evaluated, with limitations stated |
| 5. Poster design and talk-through | LO4 | 5 | Clear layout and figures; the talk suits a mixed technical and non-technical audience and keeps to time |
| 6. Questions and project management | LO3, LO5 | 10 | Explains own data, methods and code confidently, including in the repo; the work followed the AT2 plan, with steady Git commits |

Total: 50 marks (50% of the unit).

Students practise explaining their own code in the formative check on Day 5, and practise the poster talk-through with peers on Day 10.

**Fairness provisions**

- Reasonable adjustments (extra time, written prompts) under the student's Access Plan.
- Presentations are recorded with consent, and any Academic Integrity referral is reviewed by a second marker first.
- A rescheduled presentation for students who miss theirs because of illness or other approved circumstances.

## Data, software and infrastructure

All data and software are free and open, so no student needs a commercial account.

| Component | Choice |
| --- | --- |
| Imagery | Sentinel-2 and Landsat through the Digital Earth Australia and Earth Search (AWS) STAC catalogues |
| Core libraries | numpy, pandas, geopandas, rasterio, rioxarray, xarray, pystac-client, odc-stac, dask, scikit-learn, matplotlib |
| Extension libraries | zarr, pyarrow (GeoParquet), duckdb |
| Environment | Main: DEA Sandbox (2 cores, 16 GB RAM). Backup: Google Colab. Optional: own laptop with the course environment file (Miniforge) |
| Laptop access | Students bring their own laptops. Those without a suitable laptop arrange a CDU loan laptop before 8 Nov |
| Version control | GitHub (Classroom or organisation), used for AT3 and AT4; learning materials are also in the unit's public repo as an alternative to Learnline |
| Course data | NT boundaries, roads, fire scars, field plots, validation points and a Darwin station climate CSV, prepared in advance |

## Platform setup and memory design

Every notebook runs unchanged on all three platforms, including free Google Colab. Setup steps are in `setup/LAPTOP_SETUP.md`.

| Order | Platform | Resources | Role |
| --- | --- | --- | --- |
| 1 | DEA Sandbox (Geoscience Australia) | 2 cores, 16 GB RAM, 10 GB storage; SMS code at every login | Main platform |
| 2 | Google Colab (free) | About 12 GB RAM; limits unpublished and variable; resets after idle periods | Backup |
| 3 | Own laptop (Miniforge and the course environment file) | Depends on the laptop; 8 GB RAM or more recommended | Optional offline backup |

### Memory design rules (all notebooks)

1. Peak memory stays under 4 GB, tested on a free Colab account before release.
2. Study areas stay small, and students calculate array size before loading. For example, 4 bands × 50 dates over 10 × 10 km at 10 m is about 400 MB as `uint16` but 1.6 GB as `float64`.
3. Data load lazily with chunks and are reduced (for example, to a median) before `.compute()`. Exploratory steps use 20–30 m resolution.
4. Integer data types are kept until decimals are needed.
5. A `check_size()` cell estimates memory before each heavy step and stops if it is over budget.
6. One setup cell detects the platform and installs anything missing, with pinned versions.
7. Outputs are saved as work progresses (to GitHub, and to Google Drive in Colab), so a disconnect never loses work.
8. Course data files stay small enough to load from the repo in seconds.

### Student setup materials (course repo, setup folder)

- `LAPTOP_SETUP.md`: step-by-step guide for the DEA Sandbox, Colab and own laptop.
- `environment.yml`: the course environment for the own-laptop option.
- `00_check_environment.ipynb`: platform check, memory check and a small Sentinel-2 test read.
