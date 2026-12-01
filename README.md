# GDAA 1001 – Project 2 data

Cleaned dataset of 271 Roman amphitheatres, made in Project 1 (ETL pipeline) and used in Project 2 (exploratory data analysis).

## File
- `amph_clean.rds`: an R `sf` object, one point per amphitheatre (WGS 84, EPSG 4326), with 21 columns including visibility, size, capacity, build period, modern country and Roman region.

## Source
Original data: The Roman Amphitheaters project (S. Heath, public domain), https://github.com/roman-amphitheaters/roman-amphitheaters

## Load it in R
url <- "https://raw.githubusercontent.com/<username>/gdaa1001-project2/main/amph_clean.rds"
download.file(url, here::here("data", "amph_clean.rds"), mode = "wb")
amph_clean <- readRDS(here::here("data", "amph_clean.rds"))
