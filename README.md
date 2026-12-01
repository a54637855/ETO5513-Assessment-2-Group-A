# Jobs in Developing Economies: Employment Rates, 2010–2023

ETO5513 Assessment 2 – Group A. A reproducible report written in R Markdown with **bookdown**, version-controlled with Git and GitHub.

## Summary
How many people in developing economies have jobs, who is left out, and how do jobs move with the economy? Using World Bank data for 124 low- and middle-income countries from 2010 to 2023, each member of the group examines one angle of employment in a separate section of the report.

## Sections and authors
| Section | Topic | Author | Branch |
|---|---|---|---|
| Introduction | Background and research questions | a54637855, Haris Muhammadzai, Trang Nguyen, Yang Liu | `A1-fixes-and-introduction`, `haris_muhammadzai`, `trang_nguyen`, `yang_liu` |
| A1 | Women at work | a54637855 | `A1` |
| A2 | Youth and employment | Haris Muhammadzai | `haris_muhammadzai` |
| A3 | Structural change and the quality of jobs | Yang Liu | `yang_liu` |
| A4 | Jobs and the economy | Trang Nguyen | `trang_nguyen` |
| Conclusion | Key findings and limitations | a54637855, Haris Muhammadzai, Trang Nguyen, Yang Liu | `A1-fixes-and-introduction`, `haris_muhammadzai`, `trang_nguyen`, `yang_liu` |

## Data
- **File:** `jobs_developing_2010_2023.csv`: 124 developing countries, 2010–2023, one row per country-year (1,736 rows).
- **Source:** World Bank, *World Development Indicators*, downloaded through the World Bank API (licence CC BY 4.0). Employment indicators are ILO modelled estimates.
- **"Developing":** low, lower-middle and upper-middle income countries (current World Bank classification). World Bank regional and income aggregates are excluded.
- **Main variables:** employment-to-population ratio 15+ (`employment`, plus `employment_f`, `employment_m`, `employment_youth`), labour force participation (`lfp`), unemployment (`unemployment`, `unemp_youth`), employment by sector (`emp_agri`, `emp_industry`, `emp_services`), vulnerable employment (`vulnerable`), GDP growth (`gdp_growth`), GDP per capita PPP (`gdp_pc`), inflation, private credit and bank non-performing loans (`npl`).
- **Known gaps:** no employment data for Sudan 2023, Ukraine 2022–2023, and West Bank and Gaza 2023.

## Repository structure
```
index.Rmd                       # title page and Introduction
A1.Rmd, A2.Rmd, A3.Rmd, A4.Rmd  # one analysis section per member
A6.Rmd                          # Conclusion and References
_bookdown.yml                   # order of the chapters and output file name
_output.yml                     # output format (PDF)
jobs_developing_2010_2023.csv   # data used by every section
```
The built report goes to `_book/`, which is not tracked by Git.

## How to reproduce the report
1. Install R and RStudio.
2. From the project folder, install the locked package versions and a LaTeX distribution (needed once for the PDF). `renv::restore()` installs the versions recorded in `renv.lock`. A reader who already has LaTeX can skip `tinytex::install_tinytex()`.
   ```r
   install.packages("renv")
   renv::restore()
   tinytex::install_tinytex()
   ```
3. Clone the repository and open `ETO5513-Assessment-2-Group-A.Rproj` in RStudio.
4. In the **Build** pane click **Build Book**, or run:
   ```r
   bookdown::render_book("index.Rmd")
   ```
   The PDF is written to `_book/Assessment_2_ETO5513.pdf`.

## Git workflow
- Each member works on their own branch (see the table above) and never commits directly to `main`.
- Finished work is merged into `main` through a pull request.
- Before starting work, update your branch with `git fetch origin` and `git merge origin/main`.
- Chunk labels start with the section name (e.g. `a4-fig1`) so they stay unique when the book is merged.

## Generative AI
Yang Liu used generative AI tools while preparing Section A3 (*"Structural Change and the Quality of Jobs"*). Specifically, AI was used to refine the clarity and phrasing of the report text, as well as to assist in searching for and summarizing reference articles retrieved from Google Scholar.

## Licence
The code and text in this repository are released under the MIT License, see [LICENSE](LICENSE). The data remain under the World Bank's CC BY 4.0 licence.
