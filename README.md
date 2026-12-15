# Project 02 Proposal: Quantifying Fan Fatalism

**Team members:** Tony Fierro

See the [Project 02 instructions](https://data385.github.io/project/proj02_wholegame.html) for what goes in each section. Bullet points are great. Put any images in an `img/` folder.


## 1. Problem statement

Is team-level injury variance in the National Football League driven by random distribution (luck), or are there statistically significant structural factors that make certain franchises consistently more injury-prone?


## 2. Research question

Do certain NFL teams consistently report more player injuries than other teams, or is the variation in reported injuries primarily due to random chance?

**Response variable:** Number of reported player injuries per team per season.

**Explanatory variables:** NFL team and season (year).

**Goal:** Compare reported injury counts across NFL teams over multiple seasons to determine whether certain teams consistently experience above-average injury levels.


## 3. Data acquisition

I plan to use historical NFL injury report data from the nflverse project, accessed through the `nflreadr` package in RStudio. The dataset contains player-level injury reports, including NFL teams, seasons, weeks, and injury-related statuses. I will use this information to compare reported injuries across teams and determine whether certain franchises consistently experience higher injury levels.

### a. Confirm viability

I will download historical NFL injury report data using the `nflreadr` R package, part of the open-source nflverse project. The data originate from publicly available NFL injury reports and are distributed through nflverse for statistical analysis. I successfully imported the 2024 season into RStudio, confirming that the dataset contains 6,215 observations and 16 variables.

**Data source:** [nflreadr — Load Injury Reports](https://nflreadr.nflverse.com/reference/load_injuries.html)

### b. Variables of interest

The following variables from the NFL injury dataset will be used to analyze injury patterns across teams and seasons:

- `season` (integer): The NFL season year, used to compare injury trends over time.
- `team` (character): The NFL team's abbreviation, used to compare injuries between franchises.
- `week` (integer): The week of the NFL season when the injury was reported.
- `gsis_id` (character): Unique player identifier, used to distinguish players and avoid duplicate counts within the same week.
- `report_primary_injury` (character): The primary injury listed on the player's game injury report.
- `report_status` (character): The player's game status, such as Out, Questionable, or Doubtful.
- `practice_primary_injury` (character): The injury or reason listed on the player's practice report, used to identify and exclude non-injury-related absences.
- `position` (character): The player's position, used to explore whether injury patterns differ by position.

## 4. Data example

I successfully imported the 2024 NFL injury dataset using `nflreadr` in RStudio. The dataset contains 6,215 observations and 16 variables, including team, season, week, player position, injury type, and injury status.

[View NFL Injury Data Example](data_management.pdf)

## 5. EDA

I will use `nflreadr::load_injuries()` to import historical NFL injury reports and `dplyr` functions such as `filter()`, `group_by()`, and `summarise()` to clean and organize the data by team and season. I will exclude non-injury-related reports and account for players appearing multiple times in the dataset.

I will use `ggplot2` to create bar charts comparing reported injuries across NFL teams and line graphs showing injury trends over multiple seasons. Summary statistics, including averages and standard deviations, will help identify teams that consistently report more injuries than the league average.


## 6. Modeling

I plan to use linear regression to examine the relationship between NFL teams and reported injury counts across multiple seasons.

- **Response variable:** Number of reported player injuries per team per season.
- **Explanatory variables:** NFL team (categorical) and season (numeric).
- **Model:** Use `lm()` in R to compare injury counts across teams and examine whether injury levels change over time.

I will also use bootstrapping to calculate confidence intervals for differences between team injury averages and the league average. This will help determine whether certain teams consistently experience higher reported injury counts or whether the observed differences could be explained by random variation.

## 7. Communicate

I plan to present my findings using a combination of a slide presentation and a poster display. I will use bar charts to compare injury counts across NFL teams and line graphs to illustrate trends over multiple seasons. The presentation will focus on answering the question, "Is My Team Cursed?" by explaining whether the data suggest that certain teams consistently experience more injuries than others. I will keep the visualizations and statistical explanations simple enough for both NFL fans and people unfamiliar with football to understand.

## 8. LLM disclaimer

I plan to use AI to assist with the graphical design and layout of my final presentation and poster. I will independently review and verify AI-generated suggestions, perform the statistical analysis in RStudio, and ensure that my conclusions are supported by the data. I will use publicly available NFL injury data and will not share private or sensitive information with AI tools.


## 9. Final Project Deliverables

The completed project investigates whether reported NFL injury burden
exhibits persistent team-specific patterns across the 2021–2024 regular
seasons.

The final analysis measures injury burden as injured player-weeks per
team per regular season, rather than the number of distinct injuries.

The original proposal above has been retained to document the initial
research plan. Changes to the methodology and use of AI are discussed
in the final research report.

### Research Report

- [Final Research Report — PDF](report.pdf)
  - Research narrative with R code hidden.
  - 11 pages, including figures, tables and references.
- [Final Research Report — HTML](report.html)
  - Complete research narrative with R code visible.
- [Research Report — Quarto Source](report.qmd)

### Data Management

- [Data Management — Quarto Source](data_management.qmd)
- [Data Management — PDF](data_management.pdf)

The data management document contains the complete data acquisition,
cleaning, classification, wrangling, validation and export workflow.

### Project Presentation

- [Project Presentation — HTML](presentation/presentation.html)
- [Project Presentation — Quarto Source](presentation/presentation.qmd)

The six-slide Reveal.js presentation summarizes the research problem,
key visualizations, statistical findings, recommendations and
limitations. Speaker notes are included in the presentation.

Download the HTML files and open them in a web browser for interactive
viewing.


## 10. Project Reproduction Instructions

### Software Requirements

The following software is required to reproduce the project:

- [R](https://www.r-project.org/)
- [Quarto](https://quarto.org/)
- [RStudio](https://posit.co/download/rstudio-desktop/) (recommended)
- A LaTeX distribution, such as TinyTeX, for PDF rendering.

The following R packages are used in the project:

- tidyverse
- nflreadr
- tidymodels
- infer
- broom
- gtsummary
- knitr

Install the required R packages by running the following command in
the R console:

```r
install.packages(c(
  "tidyverse",
  "nflreadr",
  "tidymodels",
  "infer",
  "broom",
  "gtsummary",
  "knitr"
))
```

If a LaTeX distribution is not already installed, TinyTeX can be
installed using the following terminal command:

```bash
quarto install tinytex
```

### Step 1: Obtain the Repository

Clone or download this GitHub repository and open the
`proj02-FanFatalism.Rproj` file in RStudio.

Run the remaining terminal commands from the root directory of the
project.

### Step 2: Acquire and Prepare the Data

Render the data management document:

```bash
quarto render data_management.qmd --to pdf
```

This document downloads publicly available NFL injury report data
through the nflreadr package, filters the data to qualifying
regular-season physical injury reports, validates player-week
identifiers and aggregates injury burden by team and season.

The workflow automatically creates the `data/` directory if it
does not already exist and generates the following analytical datasets:

- `data/injured_player_weeks.rds`
- `data/team_season_injuries.rds`

An internet connection is required for the initial data acquisition.

### Step 3: Validate the Analytical Datasets

The data management workflow includes automated validation checks.

The expected results are:

| Validation Metric | Expected Result |
|---|---:|
| Injured player-weeks | 18,647 |
| Unique players | 2,514 |
| Team-season observations | 128 |
| NFL teams | 32 |
| Regular seasons | 4 |
| Total injury burden | 18,647 |
| Mean injury burden | 145.6797 |

These benchmarks correspond to the data used in the final analysis.
Changes to the upstream data source may affect future reproduction.

### Step 4: Render the Research Report

After successfully completing the data management workflow, render
both versions of the research report:

```bash
quarto render report.qmd --to all
```

This generates:

- `report.pdf` — R code hidden.
- `report.html` — R code visible.

Both outputs are generated from the same Quarto source document.

The report loads the locally prepared analytical datasets rather
than downloading and cleaning the original injury data again.

### Step 5: Render the Project Presentation

Generate the Reveal.js presentation:

```bash
quarto render presentation/presentation.qmd --to revealjs
```

This generates:

- `presentation/presentation.html`

Open the HTML file in a web browser.

Presentation controls include:

- Right arrow: Next slide.
- Left arrow: Previous slide.
- F: Full-screen mode.
- S: Speaker notes and presentation timer.
- Esc: Slide overview or exit full-screen mode.

### Data Storage and Reproducibility

The raw and prepared analytical datasets are intentionally excluded
from GitHub in accordance with the project requirements.

The `.gitignore` file excludes the generated RDS files from version
control. These files are recreated locally by rendering
`data_management.qmd`.

Separating data preparation from the research report and presentation
reduces duplicated code, improves maintainability and ensures that
both deliverables use the same validated analytical datasets.

The HTML report and presentation embed their supporting resources
so that they can be viewed without rerunning the analysis.

Random seeds are included in the research report to support
reproducibility of the permutation and bootstrap analyses.


## 11. Repository Structure

```text
proj02-FanFatalism/
├── .gitignore
├── README.md
├── proj02-FanFatalism.Rproj
├── data_management.qmd
├── data_management.pdf
├── report.qmd
├── report.pdf
├── report.html
├── data/
│   ├── injured_player_weeks.rds
│   └── team_season_injuries.rds
└── presentation/
    ├── presentation.qmd
    └── presentation.html
```

The `data/` directory and its RDS files are generated locally and
are not included in the GitHub repository.


## 12. Data Source

Historical NFL injury report data were obtained from the open-source
nflverse project using the nflreadr R package.

- [nflverse](https://nflverse.com/)
- [nflreadr Documentation](https://nflreadr.nflverse.com/)
- [NFL Injury Report Data Documentation](https://nflreadr.nflverse.com/reference/load_injuries.html)

Complete data source and software citations are included in the
References section of the final research report.

