## How to convert Stock Assessment Report MS Word files to Rmarkdown.

A common task will be converting an existing SAR MS Word document to an Rmarkdown
format for further editing and development. The best option for converting between
document formats is the [Pandoc library](https://pandoc.org/). To limit your need to
install yet another piece of software, we are leveraging GitHub Actions to handle
the conversion for you. Essentially, when an MS Word file is uploaded to the 
`convert2md_watch` folder, the GitHub robots will get to work and convert the file from
MS Word to Markdown. The instructions below walk you through the process step-by-step.

### Step-by-Step Guide
1. Ensure the `alaska-sar` and/or `westcoast-sar` repositories are cloned to your local computer. If you already have the repository cloned, be sure to do a pull from the 
repository before continuing.
    1. If you need to clone the respository to your local computer, the easiest approach is to do this while creating a new project within RStudio.
1. In RStudio:
    1. Copy MS Word file (stock report of interest) from `word_files` directory to the `convert2md_watch` directory.
    1. Pull to update any recent changes, commit change with message, and push.
1. On Github.com, click on the `Actions` tab to check that the conversion worked (green circle with check). You can also look for the file in the `converted_markdown` directory.
1. Back in RStudio, pull to update local repository and copy down the converted markdown file. Markdown file will be inside `converted_markdown` directory.
1. Still in RStudio, create a new Rmarkdown file in the `rmd_files` directory, and edit YAML header for consistency with other SAR Rmarkdown files.
1. Copy Markdown content into body of new Rmarkdown file.
1. Save Rmarkdown, pull to update, commit changes with message "Initial creation of SAR Rmd" or similar, then push.
1. Proceed with editing Rmd file.
