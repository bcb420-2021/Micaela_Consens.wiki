# Journal Entry One, January 13 2021

## Setting up Docker & Creating a New Image and Container
* Downloaded Docker from link in Quercus account set up (no issues)
* Logged in and out of computer
* Ran command (had to remove PWD)
>   `docker run -e PASSWORD=changeit --rm -v :/home/rstudio/projects -p 8787:8787 \ risserlin/bcb420-base-image:winter2021`
* Opened `localhost:8787` and saw RStudio