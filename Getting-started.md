Download [R](https://cloud.r-project.org/), [RStudio IDE (Desktop)](https://rstudio.com/products/rstudio/download/#download), and [Git](https://git-scm.com/download/win) if necessary

### Pull Repo
If the repo already exists on your machine, you'll need to `pull` the repo to update it with the latest code:
1. Open Git
2. Navigate to the `trends-airports` directory wherever that may exist:
    * `pwd` will list the directory that you are current in
    * Use `cd` and a path with forward slashes to tell the machine where to go
        - `cd Desktop/trends-airports`
3. Type `git pull origin master`

### Installing packages
New libraries may be added with any code update. If you are unsure exactly which library is missing, you can re-install all the libraries.
1. Open RStudio IDE
2. Copy and paste the line below into the console:
    * `install.packages(c('data.table', 'tidyverse', 'DBI', 'odbc', 'openxlsx', 'plotly', 'here'), dependencies = TRUE)`

### Open the project
1. In the RStudio IDE click on `File`, `Open Project`
2. Navigate into `trends-airports` directory
3. Select the `trends-airports.Rproj` file
4. In the pane containing `Files, Plots, Packages...` tabs, click on tab `Files`.  
    * The root directory is `trends-airports` and you can see files and sub-directories

