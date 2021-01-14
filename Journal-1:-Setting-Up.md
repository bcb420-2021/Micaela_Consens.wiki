# January 13, 2021
## Setting Up Docker
* Downloaded Docker from Quercus link successfully
* Had to log out and log back in to run Docker
* Opened terminal & ran (had to remove `$PWD`):
> `docker run -e PASSWORD=changeit --rm -v :/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2021`
* Saw R Studio at `localhost:8787`