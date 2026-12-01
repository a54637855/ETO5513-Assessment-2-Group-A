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

## Git history

One diagram per member. Each one is the output of `git log --oneline --graph --decorate` for `origin/main` and that member's branch, so the pull request merges that joined the branch to `main` are included. Every branch tip is already contained in `origin/main`, so the four graphs show the same commits. The branch name in parentheses is the ref the command was run with.

### Yang Liu (`yang_liu`)

```text
*   4fcb2e3 (HEAD -> yang_liu, origin/yang_liu, origin/main, origin/HEAD, main) Merge pull request #18 from a54637855/yang_liu
|\  
| * 6575e03 build(renv.lock): record the packages used by every section
|/  
*   e629f3b (tag: yang-liu-readme-authors) Merge pull request #17 from a54637855/yang_liu_hotfix_readme-authors
|\  
| * bb7fa65 (origin/yang_liu_hotfix_readme-authors, yang_liu_hotfix_readme-authors) docs(README.md): sections table — list every author on the introduction and conclusion
|/  
*   132369c Merge pull request #16 from a54637855/yang_liu
|\  
| * d8e4663 docs: A6.Rmd conclusion: add the sentences that close the theme
| * f845792 docs: A6.Rmd conclusion: add the findings from A3.Rmd
|/  
*   d69f5d9 Merge pull request #15 from a54637855/yang_liu
|\  
| * ea43b90 docs: index.Rmd introduction: add the questions this report answers
| * 28c003c docs: index.Rmd introduction: add the theme and dataset sentences
|/  
*   08db13b Merge pull request #14 from a54637855/yang_liu
|\  
| * 6b4e0e7 fix: A3.Rmd, question 2 (vulnerable employment and income): write the correlations as LaTeX minus signs so the PDF builds
|/  
*   a47587c (tag: yang-liu-build-files) Merge pull request #13 from a54637855/yang_liu_hotfix_build-files
|\  
| * dd77285 (origin/yang_liu_hotfix_build-files, yang_liu_hotfix_build-files) build(.gitignore): stop tracking Assessment_2_ETO5513_files/ and texput.log
|/  
*   c8e306b Merge pull request #12 from a54637855/yang_liu
|\  
| * adbf36d fix: A3.Rmd, question 2 (vulnerable employment and income): the line in figure a3-fig-vulnerable is a fit, not a causal effect
| *   675a3b6 Merge branch 'main' into yang_liu
| |\  
| |/  
|/|   
* |   8e836ee Merge pull request #11 from a54637855/yang_liu
|\ \  
| | * 8c8faf9 docs: README.md: acknowledge generative AI use
| | * 56983d0 docs(A3.Rmd): structural change and the quality of jobs — cite the R packages
| | * 39e7624 docs(references.bib): A3 packages — add the R package entries
| | * 2ae6553 docs(A3.Rmd): structural change and the quality of jobs — cite the World Bank data
| | * 5202f3d docs: A3.Rmd, question 1 (agriculture into services): cite McMillan and Rodrik, 2011
| | * f801166 docs: references.bib: add McMillan and Rodrik, 2011 structural change and productivity growth
| | * d8fc027 docs: A3.Rmd, question 2 (vulnerable employment and income): discuss table a3-tab-vulnerable and figure a3-fig-vulnerable
| | * b9efd92 docs: A3.Rmd, question 1 (agriculture into services): discuss table a3-tab-sector and figure a3-fig-sector
| | * d592f82 docs: A3.Rmd, question 2 (vulnerable employment and income): cite figure a3-fig-vulnerable in the text
| | * 833b228 feat: A3.Rmd, question 2 (vulnerable employment and income): add figure a3-fig-vulnerable
| | * a22b908 docs: A3.Rmd, question 2 (vulnerable employment and income): cite table a3-tab-vulnerable in the text
| | * 2f03260 feat: A3.Rmd, question 2 (vulnerable employment and income): add table a3-tab-vulnerable
| | * 4ce9e14 docs: A3.Rmd, question 1 (agriculture into services): cite figure a3-fig-sector in the text
| | * aa49911 feat: A3.Rmd, question 1 (agriculture into services): add figure a3-fig-sector
| | * 4278e57 docs: A3.Rmd, question 1 (agriculture into services): cite table a3-tab-sector in the text
| | * 34bee29 feat: A3.Rmd, question 1 (agriculture into services): add table a3-tab-sector
| | * b8b6275 feat: A3.Rmd setup chunk: read jobs_developing_2010_2023.csv with a relative path
| | * f4c59b3 feat: A3.Rmd setup chunk: load the packages for this section
| | * 868d132 docs(A3.Rmd): section headings — state the two research questions
| | * 6016432 docs: A3.Rmd, question 2 (vulnerable employment and income): add the subsection heading
| | * 6bd1ca8 docs: A3.Rmd, question 1 (agriculture into services): add the subsection heading
| | * 3bf63f9 docs: A3.Rmd heading: set the section title to "Structural change and the quality of jobs"
| |/  
| * 366f5db chore(.gitignore): ignore macOS .DS_Store files
| * 02b082f docs: index.Rmd YAML: point bibliography at references.bib and apa.csl
| * 164b007 docs(apa.csl): add the APA 7th style file
| * b272307 docs(README.md): sections table — name A3 and Yang Liu
|/  
* cd711c3 (origin/haris_m_intro_conclusion) Conclusion completed. This was an additional branch Haris created for A2 section of intro and conclusion. I will now merge this branch with the main branch.
* babf809 My portion of the introduction added which references a2.
*   2aece33 Merge haris_muhammadzai into main
|\  
| * df9474f (origin/haris_muhammadzai) Finalising A2 merge with main branch. A2 section is now complete
| * f976d93 Finalising the written component of A2 analysis section. References added and finalised, they have been referenced both in-text and in the bibliography. Last couple of touches to be made in terms of presentation of figures and tables.
| * 03d0713 Fixing duplicate table captions. Added two references to references.bib in which I can refer to in my analysis section. I also changed my introductory message.
* |   811c460 Merge pull request #9 from a54637855/update-readme
|\ \  
| * | bba8e8c (origin/update-readme) Update authors and branches in README.md
|/ /  
* |   92c6fa3 Merge pull request #8 from a54637855/A1-fixes-and-introduction
|\ \  
| * | 0a8a902 (origin/A1-fixes-and-introduction) Added the first part of the introduction, alongside overview of my topic. Also added in a reference section at the top of A1 code so it can be referenced accurately in the introduction.
| * |   8b2fa14 Merge remote-tracking branch 'origin/main' into A1-fixes-and-introduction
| |\ \  
| |/ /  
|/| |   
* | |   c49891f Merge branch 'haris_muhammadzai'
|\ \ \  
| | |/  
| |/|   
| * | c32daf0 Made some strucutral changes to my report by creating subsections for each RQ.
| * |   28b032f Merge latest main into haris branch
| |\ \  
| * | | 2faee1c Edited order of figures. Final two figures created for my section report, I have hidden the R code chunk to make the report look cleaner.
| * | | a7fbf99 Figure 1 finalised, made some adjustments regarding tables/figures to make it more presentable.
| * | | 6501c02 additonal changes
| * | |   c7d2861 additonal changes
| |\ \ \  
| * | | | 4377cc0 Adding additional changes.
* | | | | beaf2b1 Merging changes with the main branch.
| |_|/ /  
|/| | |   
| | | * c352c17 Adding my section to the conclusion, which summarises the key findings from the A1 section.
| | | * 9f3397f Fixed error with referencing tables. Also added in a citation to match the dataset included in the references section.
| |_|/  
|/| |   
* | |   f6012d4 Merge pull request #7 from a54637855/trang_nguyen
|\ \ \  
| * | | c17f422 (origin/trang_nguyen) Report template: contents on its own page, page numbers only (no running headers)
| * | | 42346af Conclusion: remove leftover empty A5 heading (group has four sections)
| * | | 62dc2f3 Report template: chapters follow on without page breaks, keep figures and tables in place
| * | | e9f2500 A4: keep figures and tables in place in the PDF, fix Figure 4.2 caption reference
| * | | 465d126 Report template: A4 paper with 2 cm margins, one-sided pages, wrap long code lines
* | | | 114232a Merge pull request #6 from a54637855/trang_nguyen
|\| | | 
| * | | ef4e937 README: list tidyverse in the packages to install
| * | | 7ab4e5a References: proper URL field for World Bank WDI
| * | | bd38e7e Report template: subtitle and date, no blank pages, hide package messages
| * | | 8358591 A4: smaller table font in the PDF so both tables fit the page
|/ / /  
* | |   ce30f7a Merge pull request #5 from a54637855/trang_nguyen
|\ \ \  
| * | | b8e50ff A4: fix Table 1 in PDF (% in caption broke LaTeX) and shorten table headers
| * | | 5052858 Stop tracking build output again (_book/, knitted HTML files)
| * | | a5a7015 Build both HTML (gitbook) and PDF output
| * | | e22fdec Conclusion: add A4 key findings and limitations
| * | | a585914 Introduction: add overview of the A4 section
| * | | e6d1f8e A4: cite World Bank, ILO and Okun (1962) in the analysis
| * | | c108438 Add shared references.bib and enable citations
|/ / /  
* | |   d9182cb Merge pull request #4 from a54637855/A1
|\ \ \  
| |_|/  
|/| |   
| * | 865ae7d (origin/A1) Adding in last analysis and making sure that formatting in PDF is consistent with the rest of the sections in bookdown.
| * |   0c6f912 Merge remote-tracking branch 'origin/main' into A1
| |\ \  
| |/ /  
|/| |   
* | | 2ac30c6 Resolving conflicts between A2 and main branch
* | |   09b3ac7 Merge haris_muhammadzai into main
|\ \ \  
| | |/  
| |/|   
| * | 86e0897 Keeping my branch up to date with the changes in the main branch.
| * | c678687 Table 2 created which looks at youth employment and unemployment rates by geographic region.
| * | c6c199f First table created. I have also loaded my dataset and packages to help create the table but I have hidden the code to make the report look more presentable. The R code for creating the table has been included however.
| * | 43153b7 Research questions created for A2. Also loaded the dataset on my end.
| * | 5a1cace Short sentence describing which section i'm working in.
| * | be9792e Structural changes made as bookdown will be used to merge our sections. I gave my section A2 the name "Youth and employment" and I added spaces in the other files to ensure that, the final book when knitted is ordered correctly.
| * | 3c60d8e Creation of separate branch to work on my portion of the project.
* | |   d1446fb Merge pull request #3 from a54637855/docs/license-readme
|\ \ \  
| * | | 755aa76 (origin/docs/license-readme) Write README: summary, data, structure and how to reproduce
| * | | a93eb6f Add MIT licence
|/ / /  
| | * fe5781e Added analysis and interpretation of the tables and figures in relation to the research questions.
| | *   7d2317e Merge remote-tracking branch 'origin/main' into A1
| | |\  
| |_|/  
|/| |   
* | |   4c456d7 Merge pull request #2 from a54637855/trang_nguyen
|\ \ \  
| * | | 097d4f9 A4: use cross-reference for Table 2 in Figure 2 caption
| * | | 19df8a8 A4: write analysis for RQ2 on GDP growth and employment
| * | | 3b7d2ea A4: add Figure 2 and Table 2 on GDP growth vs employment
| * | | 11641bf A4: write analysis for RQ1 on the COVID-19 shock and recovery
| * | | 1d187a9 A4: add Table 1 on the COVID-19 drop and recovery by region
| * | | 45db0b8 A4: add Figure 1 on employment trends by region, 2010-2023
| * | | c888e15 A4: prepare data for COVID recovery and GDP growth analysis
| * | | 6f293ef Set up A4 'Jobs and the economy': research questions, data prep and figure/table placeholders
* | | |   59b3462 Merge pull request #1 from a54637855/fix/pdf-output
|\ \ \ \  
| |/ / /  
|/| | |   
| * | | 51c0e91 (origin/fix/pdf-output) Stop tracking _book/ build output and ignore it
| * | | 2ef87e6 Switch book output to PDF (bookdown::pdf_book)
|/ / /  
| | * fe9362b Adding all the tables and figures for analysis of both research questions. Also formatting to ensure consistency.
| | * 980cef5 Added the dataset in and selected the variables that are relevant to my part of the analysis. Also added a new variable that was calculated by subtracting one of the variables from another.
| |/  
|/|   
* | 752d088 I have made structural changes in the main branch so that everyone is able to start fresh. Changed were made to the bookdown structure which allows everyone to be able to work on their own section of the final knitted report.
* | 5a86952 Add report structure and dataset to main
|/  
* 45e19f8 Setting up initial template using bookdown
* e26a486 Initial commit
```

### Haris Muhammadzai (`haris_muhammadzai`)

`haris_m_intro_conclusion` also merged into `main`. Adding it to the same command does not add commits, because that tip is already in `origin/main`.

```text
*   4fcb2e3 (HEAD -> yang_liu, origin/yang_liu, origin/main, origin/HEAD, main) Merge pull request #18 from a54637855/yang_liu
|\  
| * 6575e03 build(renv.lock): record the packages used by every section
|/  
*   e629f3b (tag: yang-liu-readme-authors) Merge pull request #17 from a54637855/yang_liu_hotfix_readme-authors
|\  
| * bb7fa65 (origin/yang_liu_hotfix_readme-authors, yang_liu_hotfix_readme-authors) docs(README.md): sections table — list every author on the introduction and conclusion
|/  
*   132369c Merge pull request #16 from a54637855/yang_liu
|\  
| * d8e4663 docs: A6.Rmd conclusion: add the sentences that close the theme
| * f845792 docs: A6.Rmd conclusion: add the findings from A3.Rmd
|/  
*   d69f5d9 Merge pull request #15 from a54637855/yang_liu
|\  
| * ea43b90 docs: index.Rmd introduction: add the questions this report answers
| * 28c003c docs: index.Rmd introduction: add the theme and dataset sentences
|/  
*   08db13b Merge pull request #14 from a54637855/yang_liu
|\  
| * 6b4e0e7 fix: A3.Rmd, question 2 (vulnerable employment and income): write the correlations as LaTeX minus signs so the PDF builds
|/  
*   a47587c (tag: yang-liu-build-files) Merge pull request #13 from a54637855/yang_liu_hotfix_build-files
|\  
| * dd77285 (origin/yang_liu_hotfix_build-files, yang_liu_hotfix_build-files) build(.gitignore): stop tracking Assessment_2_ETO5513_files/ and texput.log
|/  
*   c8e306b Merge pull request #12 from a54637855/yang_liu
|\  
| * adbf36d fix: A3.Rmd, question 2 (vulnerable employment and income): the line in figure a3-fig-vulnerable is a fit, not a causal effect
| *   675a3b6 Merge branch 'main' into yang_liu
| |\  
| |/  
|/|   
* |   8e836ee Merge pull request #11 from a54637855/yang_liu
|\ \  
| | * 8c8faf9 docs: README.md: acknowledge generative AI use
| | * 56983d0 docs(A3.Rmd): structural change and the quality of jobs — cite the R packages
| | * 39e7624 docs(references.bib): A3 packages — add the R package entries
| | * 2ae6553 docs(A3.Rmd): structural change and the quality of jobs — cite the World Bank data
| | * 5202f3d docs: A3.Rmd, question 1 (agriculture into services): cite McMillan and Rodrik, 2011
| | * f801166 docs: references.bib: add McMillan and Rodrik, 2011 structural change and productivity growth
| | * d8fc027 docs: A3.Rmd, question 2 (vulnerable employment and income): discuss table a3-tab-vulnerable and figure a3-fig-vulnerable
| | * b9efd92 docs: A3.Rmd, question 1 (agriculture into services): discuss table a3-tab-sector and figure a3-fig-sector
| | * d592f82 docs: A3.Rmd, question 2 (vulnerable employment and income): cite figure a3-fig-vulnerable in the text
| | * 833b228 feat: A3.Rmd, question 2 (vulnerable employment and income): add figure a3-fig-vulnerable
| | * a22b908 docs: A3.Rmd, question 2 (vulnerable employment and income): cite table a3-tab-vulnerable in the text
| | * 2f03260 feat: A3.Rmd, question 2 (vulnerable employment and income): add table a3-tab-vulnerable
| | * 4ce9e14 docs: A3.Rmd, question 1 (agriculture into services): cite figure a3-fig-sector in the text
| | * aa49911 feat: A3.Rmd, question 1 (agriculture into services): add figure a3-fig-sector
| | * 4278e57 docs: A3.Rmd, question 1 (agriculture into services): cite table a3-tab-sector in the text
| | * 34bee29 feat: A3.Rmd, question 1 (agriculture into services): add table a3-tab-sector
| | * b8b6275 feat: A3.Rmd setup chunk: read jobs_developing_2010_2023.csv with a relative path
| | * f4c59b3 feat: A3.Rmd setup chunk: load the packages for this section
| | * 868d132 docs(A3.Rmd): section headings — state the two research questions
| | * 6016432 docs: A3.Rmd, question 2 (vulnerable employment and income): add the subsection heading
| | * 6bd1ca8 docs: A3.Rmd, question 1 (agriculture into services): add the subsection heading
| | * 3bf63f9 docs: A3.Rmd heading: set the section title to "Structural change and the quality of jobs"
| |/  
| * 366f5db chore(.gitignore): ignore macOS .DS_Store files
| * 02b082f docs: index.Rmd YAML: point bibliography at references.bib and apa.csl
| * 164b007 docs(apa.csl): add the APA 7th style file
| * b272307 docs(README.md): sections table — name A3 and Yang Liu
|/  
* cd711c3 (origin/haris_m_intro_conclusion) Conclusion completed. This was an additional branch Haris created for A2 section of intro and conclusion. I will now merge this branch with the main branch.
* babf809 My portion of the introduction added which references a2.
*   2aece33 Merge haris_muhammadzai into main
|\  
| * df9474f (origin/haris_muhammadzai) Finalising A2 merge with main branch. A2 section is now complete
| * f976d93 Finalising the written component of A2 analysis section. References added and finalised, they have been referenced both in-text and in the bibliography. Last couple of touches to be made in terms of presentation of figures and tables.
| * 03d0713 Fixing duplicate table captions. Added two references to references.bib in which I can refer to in my analysis section. I also changed my introductory message.
* |   811c460 Merge pull request #9 from a54637855/update-readme
|\ \  
| * | bba8e8c (origin/update-readme) Update authors and branches in README.md
|/ /  
* |   92c6fa3 Merge pull request #8 from a54637855/A1-fixes-and-introduction
|\ \  
| * | 0a8a902 (origin/A1-fixes-and-introduction) Added the first part of the introduction, alongside overview of my topic. Also added in a reference section at the top of A1 code so it can be referenced accurately in the introduction.
| * |   8b2fa14 Merge remote-tracking branch 'origin/main' into A1-fixes-and-introduction
| |\ \  
| |/ /  
|/| |   
* | |   c49891f Merge branch 'haris_muhammadzai'
|\ \ \  
| | |/  
| |/|   
| * | c32daf0 Made some strucutral changes to my report by creating subsections for each RQ.
| * |   28b032f Merge latest main into haris branch
| |\ \  
| * | | 2faee1c Edited order of figures. Final two figures created for my section report, I have hidden the R code chunk to make the report look cleaner.
| * | | a7fbf99 Figure 1 finalised, made some adjustments regarding tables/figures to make it more presentable.
| * | | 6501c02 additonal changes
| * | |   c7d2861 additonal changes
| |\ \ \  
| * | | | 4377cc0 Adding additional changes.
* | | | | beaf2b1 Merging changes with the main branch.
| |_|/ /  
|/| | |   
| | | * c352c17 Adding my section to the conclusion, which summarises the key findings from the A1 section.
| | | * 9f3397f Fixed error with referencing tables. Also added in a citation to match the dataset included in the references section.
| |_|/  
|/| |   
* | |   f6012d4 Merge pull request #7 from a54637855/trang_nguyen
|\ \ \  
| * | | c17f422 (origin/trang_nguyen) Report template: contents on its own page, page numbers only (no running headers)
| * | | 42346af Conclusion: remove leftover empty A5 heading (group has four sections)
| * | | 62dc2f3 Report template: chapters follow on without page breaks, keep figures and tables in place
| * | | e9f2500 A4: keep figures and tables in place in the PDF, fix Figure 4.2 caption reference
| * | | 465d126 Report template: A4 paper with 2 cm margins, one-sided pages, wrap long code lines
* | | | 114232a Merge pull request #6 from a54637855/trang_nguyen
|\| | | 
| * | | ef4e937 README: list tidyverse in the packages to install
| * | | 7ab4e5a References: proper URL field for World Bank WDI
| * | | bd38e7e Report template: subtitle and date, no blank pages, hide package messages
| * | | 8358591 A4: smaller table font in the PDF so both tables fit the page
|/ / /  
* | |   ce30f7a Merge pull request #5 from a54637855/trang_nguyen
|\ \ \  
| * | | b8e50ff A4: fix Table 1 in PDF (% in caption broke LaTeX) and shorten table headers
| * | | 5052858 Stop tracking build output again (_book/, knitted HTML files)
| * | | a5a7015 Build both HTML (gitbook) and PDF output
| * | | e22fdec Conclusion: add A4 key findings and limitations
| * | | a585914 Introduction: add overview of the A4 section
| * | | e6d1f8e A4: cite World Bank, ILO and Okun (1962) in the analysis
| * | | c108438 Add shared references.bib and enable citations
|/ / /  
* | |   d9182cb Merge pull request #4 from a54637855/A1
|\ \ \  
| |_|/  
|/| |   
| * | 865ae7d (origin/A1) Adding in last analysis and making sure that formatting in PDF is consistent with the rest of the sections in bookdown.
| * |   0c6f912 Merge remote-tracking branch 'origin/main' into A1
| |\ \  
| |/ /  
|/| |   
* | | 2ac30c6 Resolving conflicts between A2 and main branch
* | |   09b3ac7 Merge haris_muhammadzai into main
|\ \ \  
| | |/  
| |/|   
| * | 86e0897 Keeping my branch up to date with the changes in the main branch.
| * | c678687 Table 2 created which looks at youth employment and unemployment rates by geographic region.
| * | c6c199f First table created. I have also loaded my dataset and packages to help create the table but I have hidden the code to make the report look more presentable. The R code for creating the table has been included however.
| * | 43153b7 Research questions created for A2. Also loaded the dataset on my end.
| * | 5a1cace Short sentence describing which section i'm working in.
| * | be9792e Structural changes made as bookdown will be used to merge our sections. I gave my section A2 the name "Youth and employment" and I added spaces in the other files to ensure that, the final book when knitted is ordered correctly.
| * | 3c60d8e Creation of separate branch to work on my portion of the project.
* | |   d1446fb Merge pull request #3 from a54637855/docs/license-readme
|\ \ \  
| * | | 755aa76 (origin/docs/license-readme) Write README: summary, data, structure and how to reproduce
| * | | a93eb6f Add MIT licence
|/ / /  
| | * fe5781e Added analysis and interpretation of the tables and figures in relation to the research questions.
| | *   7d2317e Merge remote-tracking branch 'origin/main' into A1
| | |\  
| |_|/  
|/| |   
* | |   4c456d7 Merge pull request #2 from a54637855/trang_nguyen
|\ \ \  
| * | | 097d4f9 A4: use cross-reference for Table 2 in Figure 2 caption
| * | | 19df8a8 A4: write analysis for RQ2 on GDP growth and employment
| * | | 3b7d2ea A4: add Figure 2 and Table 2 on GDP growth vs employment
| * | | 11641bf A4: write analysis for RQ1 on the COVID-19 shock and recovery
| * | | 1d187a9 A4: add Table 1 on the COVID-19 drop and recovery by region
| * | | 45db0b8 A4: add Figure 1 on employment trends by region, 2010-2023
| * | | c888e15 A4: prepare data for COVID recovery and GDP growth analysis
| * | | 6f293ef Set up A4 'Jobs and the economy': research questions, data prep and figure/table placeholders
* | | |   59b3462 Merge pull request #1 from a54637855/fix/pdf-output
|\ \ \ \  
| |/ / /  
|/| | |   
| * | | 51c0e91 (origin/fix/pdf-output) Stop tracking _book/ build output and ignore it
| * | | 2ef87e6 Switch book output to PDF (bookdown::pdf_book)
|/ / /  
| | * fe9362b Adding all the tables and figures for analysis of both research questions. Also formatting to ensure consistency.
| | * 980cef5 Added the dataset in and selected the variables that are relevant to my part of the analysis. Also added a new variable that was calculated by subtracting one of the variables from another.
| |/  
|/|   
* | 752d088 I have made structural changes in the main branch so that everyone is able to start fresh. Changed were made to the bookdown structure which allows everyone to be able to work on their own section of the final knitted report.
* | 5a86952 Add report structure and dataset to main
|/  
* 45e19f8 Setting up initial template using bookdown
* e26a486 Initial commit
```

### Trang Nguyen (`trang_nguyen`)

```text
*   4fcb2e3 (HEAD -> yang_liu, origin/yang_liu, origin/main, origin/HEAD, main) Merge pull request #18 from a54637855/yang_liu
|\  
| * 6575e03 build(renv.lock): record the packages used by every section
|/  
*   e629f3b (tag: yang-liu-readme-authors) Merge pull request #17 from a54637855/yang_liu_hotfix_readme-authors
|\  
| * bb7fa65 (origin/yang_liu_hotfix_readme-authors, yang_liu_hotfix_readme-authors) docs(README.md): sections table — list every author on the introduction and conclusion
|/  
*   132369c Merge pull request #16 from a54637855/yang_liu
|\  
| * d8e4663 docs: A6.Rmd conclusion: add the sentences that close the theme
| * f845792 docs: A6.Rmd conclusion: add the findings from A3.Rmd
|/  
*   d69f5d9 Merge pull request #15 from a54637855/yang_liu
|\  
| * ea43b90 docs: index.Rmd introduction: add the questions this report answers
| * 28c003c docs: index.Rmd introduction: add the theme and dataset sentences
|/  
*   08db13b Merge pull request #14 from a54637855/yang_liu
|\  
| * 6b4e0e7 fix: A3.Rmd, question 2 (vulnerable employment and income): write the correlations as LaTeX minus signs so the PDF builds
|/  
*   a47587c (tag: yang-liu-build-files) Merge pull request #13 from a54637855/yang_liu_hotfix_build-files
|\  
| * dd77285 (origin/yang_liu_hotfix_build-files, yang_liu_hotfix_build-files) build(.gitignore): stop tracking Assessment_2_ETO5513_files/ and texput.log
|/  
*   c8e306b Merge pull request #12 from a54637855/yang_liu
|\  
| * adbf36d fix: A3.Rmd, question 2 (vulnerable employment and income): the line in figure a3-fig-vulnerable is a fit, not a causal effect
| *   675a3b6 Merge branch 'main' into yang_liu
| |\  
| |/  
|/|   
* |   8e836ee Merge pull request #11 from a54637855/yang_liu
|\ \  
| | * 8c8faf9 docs: README.md: acknowledge generative AI use
| | * 56983d0 docs(A3.Rmd): structural change and the quality of jobs — cite the R packages
| | * 39e7624 docs(references.bib): A3 packages — add the R package entries
| | * 2ae6553 docs(A3.Rmd): structural change and the quality of jobs — cite the World Bank data
| | * 5202f3d docs: A3.Rmd, question 1 (agriculture into services): cite McMillan and Rodrik, 2011
| | * f801166 docs: references.bib: add McMillan and Rodrik, 2011 structural change and productivity growth
| | * d8fc027 docs: A3.Rmd, question 2 (vulnerable employment and income): discuss table a3-tab-vulnerable and figure a3-fig-vulnerable
| | * b9efd92 docs: A3.Rmd, question 1 (agriculture into services): discuss table a3-tab-sector and figure a3-fig-sector
| | * d592f82 docs: A3.Rmd, question 2 (vulnerable employment and income): cite figure a3-fig-vulnerable in the text
| | * 833b228 feat: A3.Rmd, question 2 (vulnerable employment and income): add figure a3-fig-vulnerable
| | * a22b908 docs: A3.Rmd, question 2 (vulnerable employment and income): cite table a3-tab-vulnerable in the text
| | * 2f03260 feat: A3.Rmd, question 2 (vulnerable employment and income): add table a3-tab-vulnerable
| | * 4ce9e14 docs: A3.Rmd, question 1 (agriculture into services): cite figure a3-fig-sector in the text
| | * aa49911 feat: A3.Rmd, question 1 (agriculture into services): add figure a3-fig-sector
| | * 4278e57 docs: A3.Rmd, question 1 (agriculture into services): cite table a3-tab-sector in the text
| | * 34bee29 feat: A3.Rmd, question 1 (agriculture into services): add table a3-tab-sector
| | * b8b6275 feat: A3.Rmd setup chunk: read jobs_developing_2010_2023.csv with a relative path
| | * f4c59b3 feat: A3.Rmd setup chunk: load the packages for this section
| | * 868d132 docs(A3.Rmd): section headings — state the two research questions
| | * 6016432 docs: A3.Rmd, question 2 (vulnerable employment and income): add the subsection heading
| | * 6bd1ca8 docs: A3.Rmd, question 1 (agriculture into services): add the subsection heading
| | * 3bf63f9 docs: A3.Rmd heading: set the section title to "Structural change and the quality of jobs"
| |/  
| * 366f5db chore(.gitignore): ignore macOS .DS_Store files
| * 02b082f docs: index.Rmd YAML: point bibliography at references.bib and apa.csl
| * 164b007 docs(apa.csl): add the APA 7th style file
| * b272307 docs(README.md): sections table — name A3 and Yang Liu
|/  
* cd711c3 (origin/haris_m_intro_conclusion) Conclusion completed. This was an additional branch Haris created for A2 section of intro and conclusion. I will now merge this branch with the main branch.
* babf809 My portion of the introduction added which references a2.
*   2aece33 Merge haris_muhammadzai into main
|\  
| * df9474f (origin/haris_muhammadzai) Finalising A2 merge with main branch. A2 section is now complete
| * f976d93 Finalising the written component of A2 analysis section. References added and finalised, they have been referenced both in-text and in the bibliography. Last couple of touches to be made in terms of presentation of figures and tables.
| * 03d0713 Fixing duplicate table captions. Added two references to references.bib in which I can refer to in my analysis section. I also changed my introductory message.
* |   811c460 Merge pull request #9 from a54637855/update-readme
|\ \  
| * | bba8e8c (origin/update-readme) Update authors and branches in README.md
|/ /  
* |   92c6fa3 Merge pull request #8 from a54637855/A1-fixes-and-introduction
|\ \  
| * | 0a8a902 (origin/A1-fixes-and-introduction) Added the first part of the introduction, alongside overview of my topic. Also added in a reference section at the top of A1 code so it can be referenced accurately in the introduction.
| * |   8b2fa14 Merge remote-tracking branch 'origin/main' into A1-fixes-and-introduction
| |\ \  
| |/ /  
|/| |   
* | |   c49891f Merge branch 'haris_muhammadzai'
|\ \ \  
| | |/  
| |/|   
| * | c32daf0 Made some strucutral changes to my report by creating subsections for each RQ.
| * |   28b032f Merge latest main into haris branch
| |\ \  
| * | | 2faee1c Edited order of figures. Final two figures created for my section report, I have hidden the R code chunk to make the report look cleaner.
| * | | a7fbf99 Figure 1 finalised, made some adjustments regarding tables/figures to make it more presentable.
| * | | 6501c02 additonal changes
| * | |   c7d2861 additonal changes
| |\ \ \  
| * | | | 4377cc0 Adding additional changes.
* | | | | beaf2b1 Merging changes with the main branch.
| |_|/ /  
|/| | |   
| | | * c352c17 Adding my section to the conclusion, which summarises the key findings from the A1 section.
| | | * 9f3397f Fixed error with referencing tables. Also added in a citation to match the dataset included in the references section.
| |_|/  
|/| |   
* | |   f6012d4 Merge pull request #7 from a54637855/trang_nguyen
|\ \ \  
| * | | c17f422 (origin/trang_nguyen) Report template: contents on its own page, page numbers only (no running headers)
| * | | 42346af Conclusion: remove leftover empty A5 heading (group has four sections)
| * | | 62dc2f3 Report template: chapters follow on without page breaks, keep figures and tables in place
| * | | e9f2500 A4: keep figures and tables in place in the PDF, fix Figure 4.2 caption reference
| * | | 465d126 Report template: A4 paper with 2 cm margins, one-sided pages, wrap long code lines
* | | | 114232a Merge pull request #6 from a54637855/trang_nguyen
|\| | | 
| * | | ef4e937 README: list tidyverse in the packages to install
| * | | 7ab4e5a References: proper URL field for World Bank WDI
| * | | bd38e7e Report template: subtitle and date, no blank pages, hide package messages
| * | | 8358591 A4: smaller table font in the PDF so both tables fit the page
|/ / /  
* | |   ce30f7a Merge pull request #5 from a54637855/trang_nguyen
|\ \ \  
| * | | b8e50ff A4: fix Table 1 in PDF (% in caption broke LaTeX) and shorten table headers
| * | | 5052858 Stop tracking build output again (_book/, knitted HTML files)
| * | | a5a7015 Build both HTML (gitbook) and PDF output
| * | | e22fdec Conclusion: add A4 key findings and limitations
| * | | a585914 Introduction: add overview of the A4 section
| * | | e6d1f8e A4: cite World Bank, ILO and Okun (1962) in the analysis
| * | | c108438 Add shared references.bib and enable citations
|/ / /  
* | |   d9182cb Merge pull request #4 from a54637855/A1
|\ \ \  
| |_|/  
|/| |   
| * | 865ae7d (origin/A1) Adding in last analysis and making sure that formatting in PDF is consistent with the rest of the sections in bookdown.
| * |   0c6f912 Merge remote-tracking branch 'origin/main' into A1
| |\ \  
| |/ /  
|/| |   
* | | 2ac30c6 Resolving conflicts between A2 and main branch
* | |   09b3ac7 Merge haris_muhammadzai into main
|\ \ \  
| | |/  
| |/|   
| * | 86e0897 Keeping my branch up to date with the changes in the main branch.
| * | c678687 Table 2 created which looks at youth employment and unemployment rates by geographic region.
| * | c6c199f First table created. I have also loaded my dataset and packages to help create the table but I have hidden the code to make the report look more presentable. The R code for creating the table has been included however.
| * | 43153b7 Research questions created for A2. Also loaded the dataset on my end.
| * | 5a1cace Short sentence describing which section i'm working in.
| * | be9792e Structural changes made as bookdown will be used to merge our sections. I gave my section A2 the name "Youth and employment" and I added spaces in the other files to ensure that, the final book when knitted is ordered correctly.
| * | 3c60d8e Creation of separate branch to work on my portion of the project.
* | |   d1446fb Merge pull request #3 from a54637855/docs/license-readme
|\ \ \  
| * | | 755aa76 (origin/docs/license-readme) Write README: summary, data, structure and how to reproduce
| * | | a93eb6f Add MIT licence
|/ / /  
| | * fe5781e Added analysis and interpretation of the tables and figures in relation to the research questions.
| | *   7d2317e Merge remote-tracking branch 'origin/main' into A1
| | |\  
| |_|/  
|/| |   
* | |   4c456d7 Merge pull request #2 from a54637855/trang_nguyen
|\ \ \  
| * | | 097d4f9 A4: use cross-reference for Table 2 in Figure 2 caption
| * | | 19df8a8 A4: write analysis for RQ2 on GDP growth and employment
| * | | 3b7d2ea A4: add Figure 2 and Table 2 on GDP growth vs employment
| * | | 11641bf A4: write analysis for RQ1 on the COVID-19 shock and recovery
| * | | 1d187a9 A4: add Table 1 on the COVID-19 drop and recovery by region
| * | | 45db0b8 A4: add Figure 1 on employment trends by region, 2010-2023
| * | | c888e15 A4: prepare data for COVID recovery and GDP growth analysis
| * | | 6f293ef Set up A4 'Jobs and the economy': research questions, data prep and figure/table placeholders
* | | |   59b3462 Merge pull request #1 from a54637855/fix/pdf-output
|\ \ \ \  
| |/ / /  
|/| | |   
| * | | 51c0e91 (origin/fix/pdf-output) Stop tracking _book/ build output and ignore it
| * | | 2ef87e6 Switch book output to PDF (bookdown::pdf_book)
|/ / /  
| | * fe9362b Adding all the tables and figures for analysis of both research questions. Also formatting to ensure consistency.
| | * 980cef5 Added the dataset in and selected the variables that are relevant to my part of the analysis. Also added a new variable that was calculated by subtracting one of the variables from another.
| |/  
|/|   
* | 752d088 I have made structural changes in the main branch so that everyone is able to start fresh. Changed were made to the bookdown structure which allows everyone to be able to work on their own section of the final knitted report.
* | 5a86952 Add report structure and dataset to main
|/  
* 45e19f8 Setting up initial template using bookdown
* e26a486 Initial commit
```

### a54637855 (`A1-fixes-and-introduction`)

This member's other merged branch is `A1`. Adding it to the command does not add commits, because that tip is already in `origin/main`.

```text
*   4fcb2e3 (HEAD -> yang_liu, origin/yang_liu, origin/main, origin/HEAD, main) Merge pull request #18 from a54637855/yang_liu
|\  
| * 6575e03 build(renv.lock): record the packages used by every section
|/  
*   e629f3b (tag: yang-liu-readme-authors) Merge pull request #17 from a54637855/yang_liu_hotfix_readme-authors
|\  
| * bb7fa65 (origin/yang_liu_hotfix_readme-authors, yang_liu_hotfix_readme-authors) docs(README.md): sections table — list every author on the introduction and conclusion
|/  
*   132369c Merge pull request #16 from a54637855/yang_liu
|\  
| * d8e4663 docs: A6.Rmd conclusion: add the sentences that close the theme
| * f845792 docs: A6.Rmd conclusion: add the findings from A3.Rmd
|/  
*   d69f5d9 Merge pull request #15 from a54637855/yang_liu
|\  
| * ea43b90 docs: index.Rmd introduction: add the questions this report answers
| * 28c003c docs: index.Rmd introduction: add the theme and dataset sentences
|/  
*   08db13b Merge pull request #14 from a54637855/yang_liu
|\  
| * 6b4e0e7 fix: A3.Rmd, question 2 (vulnerable employment and income): write the correlations as LaTeX minus signs so the PDF builds
|/  
*   a47587c (tag: yang-liu-build-files) Merge pull request #13 from a54637855/yang_liu_hotfix_build-files
|\  
| * dd77285 (origin/yang_liu_hotfix_build-files, yang_liu_hotfix_build-files) build(.gitignore): stop tracking Assessment_2_ETO5513_files/ and texput.log
|/  
*   c8e306b Merge pull request #12 from a54637855/yang_liu
|\  
| * adbf36d fix: A3.Rmd, question 2 (vulnerable employment and income): the line in figure a3-fig-vulnerable is a fit, not a causal effect
| *   675a3b6 Merge branch 'main' into yang_liu
| |\  
| |/  
|/|   
* |   8e836ee Merge pull request #11 from a54637855/yang_liu
|\ \  
| | * 8c8faf9 docs: README.md: acknowledge generative AI use
| | * 56983d0 docs(A3.Rmd): structural change and the quality of jobs — cite the R packages
| | * 39e7624 docs(references.bib): A3 packages — add the R package entries
| | * 2ae6553 docs(A3.Rmd): structural change and the quality of jobs — cite the World Bank data
| | * 5202f3d docs: A3.Rmd, question 1 (agriculture into services): cite McMillan and Rodrik, 2011
| | * f801166 docs: references.bib: add McMillan and Rodrik, 2011 structural change and productivity growth
| | * d8fc027 docs: A3.Rmd, question 2 (vulnerable employment and income): discuss table a3-tab-vulnerable and figure a3-fig-vulnerable
| | * b9efd92 docs: A3.Rmd, question 1 (agriculture into services): discuss table a3-tab-sector and figure a3-fig-sector
| | * d592f82 docs: A3.Rmd, question 2 (vulnerable employment and income): cite figure a3-fig-vulnerable in the text
| | * 833b228 feat: A3.Rmd, question 2 (vulnerable employment and income): add figure a3-fig-vulnerable
| | * a22b908 docs: A3.Rmd, question 2 (vulnerable employment and income): cite table a3-tab-vulnerable in the text
| | * 2f03260 feat: A3.Rmd, question 2 (vulnerable employment and income): add table a3-tab-vulnerable
| | * 4ce9e14 docs: A3.Rmd, question 1 (agriculture into services): cite figure a3-fig-sector in the text
| | * aa49911 feat: A3.Rmd, question 1 (agriculture into services): add figure a3-fig-sector
| | * 4278e57 docs: A3.Rmd, question 1 (agriculture into services): cite table a3-tab-sector in the text
| | * 34bee29 feat: A3.Rmd, question 1 (agriculture into services): add table a3-tab-sector
| | * b8b6275 feat: A3.Rmd setup chunk: read jobs_developing_2010_2023.csv with a relative path
| | * f4c59b3 feat: A3.Rmd setup chunk: load the packages for this section
| | * 868d132 docs(A3.Rmd): section headings — state the two research questions
| | * 6016432 docs: A3.Rmd, question 2 (vulnerable employment and income): add the subsection heading
| | * 6bd1ca8 docs: A3.Rmd, question 1 (agriculture into services): add the subsection heading
| | * 3bf63f9 docs: A3.Rmd heading: set the section title to "Structural change and the quality of jobs"
| |/  
| * 366f5db chore(.gitignore): ignore macOS .DS_Store files
| * 02b082f docs: index.Rmd YAML: point bibliography at references.bib and apa.csl
| * 164b007 docs(apa.csl): add the APA 7th style file
| * b272307 docs(README.md): sections table — name A3 and Yang Liu
|/  
* cd711c3 (origin/haris_m_intro_conclusion) Conclusion completed. This was an additional branch Haris created for A2 section of intro and conclusion. I will now merge this branch with the main branch.
* babf809 My portion of the introduction added which references a2.
*   2aece33 Merge haris_muhammadzai into main
|\  
| * df9474f (origin/haris_muhammadzai) Finalising A2 merge with main branch. A2 section is now complete
| * f976d93 Finalising the written component of A2 analysis section. References added and finalised, they have been referenced both in-text and in the bibliography. Last couple of touches to be made in terms of presentation of figures and tables.
| * 03d0713 Fixing duplicate table captions. Added two references to references.bib in which I can refer to in my analysis section. I also changed my introductory message.
* |   811c460 Merge pull request #9 from a54637855/update-readme
|\ \  
| * | bba8e8c (origin/update-readme) Update authors and branches in README.md
|/ /  
* |   92c6fa3 Merge pull request #8 from a54637855/A1-fixes-and-introduction
|\ \  
| * | 0a8a902 (origin/A1-fixes-and-introduction) Added the first part of the introduction, alongside overview of my topic. Also added in a reference section at the top of A1 code so it can be referenced accurately in the introduction.
| * |   8b2fa14 Merge remote-tracking branch 'origin/main' into A1-fixes-and-introduction
| |\ \  
| |/ /  
|/| |   
* | |   c49891f Merge branch 'haris_muhammadzai'
|\ \ \  
| | |/  
| |/|   
| * | c32daf0 Made some strucutral changes to my report by creating subsections for each RQ.
| * |   28b032f Merge latest main into haris branch
| |\ \  
| * | | 2faee1c Edited order of figures. Final two figures created for my section report, I have hidden the R code chunk to make the report look cleaner.
| * | | a7fbf99 Figure 1 finalised, made some adjustments regarding tables/figures to make it more presentable.
| * | | 6501c02 additonal changes
| * | |   c7d2861 additonal changes
| |\ \ \  
| * | | | 4377cc0 Adding additional changes.
* | | | | beaf2b1 Merging changes with the main branch.
| |_|/ /  
|/| | |   
| | | * c352c17 Adding my section to the conclusion, which summarises the key findings from the A1 section.
| | | * 9f3397f Fixed error with referencing tables. Also added in a citation to match the dataset included in the references section.
| |_|/  
|/| |   
* | |   f6012d4 Merge pull request #7 from a54637855/trang_nguyen
|\ \ \  
| * | | c17f422 (origin/trang_nguyen) Report template: contents on its own page, page numbers only (no running headers)
| * | | 42346af Conclusion: remove leftover empty A5 heading (group has four sections)
| * | | 62dc2f3 Report template: chapters follow on without page breaks, keep figures and tables in place
| * | | e9f2500 A4: keep figures and tables in place in the PDF, fix Figure 4.2 caption reference
| * | | 465d126 Report template: A4 paper with 2 cm margins, one-sided pages, wrap long code lines
* | | | 114232a Merge pull request #6 from a54637855/trang_nguyen
|\| | | 
| * | | ef4e937 README: list tidyverse in the packages to install
| * | | 7ab4e5a References: proper URL field for World Bank WDI
| * | | bd38e7e Report template: subtitle and date, no blank pages, hide package messages
| * | | 8358591 A4: smaller table font in the PDF so both tables fit the page
|/ / /  
* | |   ce30f7a Merge pull request #5 from a54637855/trang_nguyen
|\ \ \  
| * | | b8e50ff A4: fix Table 1 in PDF (% in caption broke LaTeX) and shorten table headers
| * | | 5052858 Stop tracking build output again (_book/, knitted HTML files)
| * | | a5a7015 Build both HTML (gitbook) and PDF output
| * | | e22fdec Conclusion: add A4 key findings and limitations
| * | | a585914 Introduction: add overview of the A4 section
| * | | e6d1f8e A4: cite World Bank, ILO and Okun (1962) in the analysis
| * | | c108438 Add shared references.bib and enable citations
|/ / /  
* | |   d9182cb Merge pull request #4 from a54637855/A1
|\ \ \  
| |_|/  
|/| |   
| * | 865ae7d (origin/A1) Adding in last analysis and making sure that formatting in PDF is consistent with the rest of the sections in bookdown.
| * |   0c6f912 Merge remote-tracking branch 'origin/main' into A1
| |\ \  
| |/ /  
|/| |   
* | | 2ac30c6 Resolving conflicts between A2 and main branch
* | |   09b3ac7 Merge haris_muhammadzai into main
|\ \ \  
| | |/  
| |/|   
| * | 86e0897 Keeping my branch up to date with the changes in the main branch.
| * | c678687 Table 2 created which looks at youth employment and unemployment rates by geographic region.
| * | c6c199f First table created. I have also loaded my dataset and packages to help create the table but I have hidden the code to make the report look more presentable. The R code for creating the table has been included however.
| * | 43153b7 Research questions created for A2. Also loaded the dataset on my end.
| * | 5a1cace Short sentence describing which section i'm working in.
| * | be9792e Structural changes made as bookdown will be used to merge our sections. I gave my section A2 the name "Youth and employment" and I added spaces in the other files to ensure that, the final book when knitted is ordered correctly.
| * | 3c60d8e Creation of separate branch to work on my portion of the project.
* | |   d1446fb Merge pull request #3 from a54637855/docs/license-readme
|\ \ \  
| * | | 755aa76 (origin/docs/license-readme) Write README: summary, data, structure and how to reproduce
| * | | a93eb6f Add MIT licence
|/ / /  
| | * fe5781e Added analysis and interpretation of the tables and figures in relation to the research questions.
| | *   7d2317e Merge remote-tracking branch 'origin/main' into A1
| | |\  
| |_|/  
|/| |   
* | |   4c456d7 Merge pull request #2 from a54637855/trang_nguyen
|\ \ \  
| * | | 097d4f9 A4: use cross-reference for Table 2 in Figure 2 caption
| * | | 19df8a8 A4: write analysis for RQ2 on GDP growth and employment
| * | | 3b7d2ea A4: add Figure 2 and Table 2 on GDP growth vs employment
| * | | 11641bf A4: write analysis for RQ1 on the COVID-19 shock and recovery
| * | | 1d187a9 A4: add Table 1 on the COVID-19 drop and recovery by region
| * | | 45db0b8 A4: add Figure 1 on employment trends by region, 2010-2023
| * | | c888e15 A4: prepare data for COVID recovery and GDP growth analysis
| * | | 6f293ef Set up A4 'Jobs and the economy': research questions, data prep and figure/table placeholders
* | | |   59b3462 Merge pull request #1 from a54637855/fix/pdf-output
|\ \ \ \  
| |/ / /  
|/| | |   
| * | | 51c0e91 (origin/fix/pdf-output) Stop tracking _book/ build output and ignore it
| * | | 2ef87e6 Switch book output to PDF (bookdown::pdf_book)
|/ / /  
| | * fe9362b Adding all the tables and figures for analysis of both research questions. Also formatting to ensure consistency.
| | * 980cef5 Added the dataset in and selected the variables that are relevant to my part of the analysis. Also added a new variable that was calculated by subtracting one of the variables from another.
| |/  
|/|   
* | 752d088 I have made structural changes in the main branch so that everyone is able to start fresh. Changed were made to the bookdown structure which allows everyone to be able to work on their own section of the final knitted report.
* | 5a86952 Add report structure and dataset to main
|/  
* 45e19f8 Setting up initial template using bookdown
* e26a486 Initial commit
```
