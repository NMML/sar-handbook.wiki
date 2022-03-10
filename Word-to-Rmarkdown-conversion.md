### How to convert Stock Assessment Report MS Word files to Rmarkdown.

***

1. Ensure alaska-sar and/or westcoast-sar repositories are cloned to your local computer.
1. In RStudio:
    1. Copy MS Word file (stock report of interest) from `word_files` directory to the `convert2md_watch` directory.
    1. Pull to update other recent changes, commit change, and push.
1. On Github.com, click on `Actions` tab to check that conversion worked (green circle with check); or can look for file in `converted_markdown` directory.
1. In RStudio, pull to update local repository with converted markdown file. Markdown file will be inside `converted_markdown` directory.
1. In RStudio, create a new Rmarkdown file in the `rmd_files` directory, and edit YAML header for consistency with other SAR Rmd files.
1. Copy Markdown content into body of new Rmarkdown file.
1. Save Rmarkdown, pull to update, commit changes with message "Initial creation of SAR Rmd" or similar, then push.
1. Proceed with editing Rmd file.
