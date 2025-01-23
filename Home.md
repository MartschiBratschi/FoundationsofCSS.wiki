# Welcome to the Spotify Schlager Project

This repository contains the code and resources for our project in the Foundations of Computational Social Systems course. The goal of the project is to analyze the popularity of Schlager music over time using Spotify API data.

## Quick Links:
* [Research Question](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#research-question)
* [Data](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#data)
* [Methodology](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#methodology)
* [Results](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#results)
* [Conclusion](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#conclusion)
* [Acknowledgments](https://github.com/MartschiBratschi/FoundationsofCSS/wiki/_new#acknowledgments)

## Research Question

The research question for our project is: “How has the popularity of Schlager music evolved from 2008 to 2024, and how do collaborations impact artist popularity?”

We aim to understand:
* Popularity trends in Schlager music over time.
* The impact of artist collaborations on popularity.
* The relationship between televised events and song popularity.

## Data

### What data are we using?

We retrieved data from the Spotify API, focusing on:
* Tracks: Names, release dates, and popularity scores.
* Artists: Single vs. multiple artist collaborations.
* Events: Data linked to televised Schlager events (e.g., Schlagerboom, Starnacht).

### Data Collection
1. Data was fetched using the Spotify API for the years 2008 to 2024.
2. Each track’s popularity was analyzed before and after major Schlager events.

## Methodology

How did we analyze the data?
1. Data Retrieval:
	* Used Spotify API for fetching track and artist data by year and genre (Schlager).
2. Data Cleaning:
	*	Standardized release dates and filtered incomplete data.
	*	Categorized artists into single_artist and multiple_artists.
3. Network Analysis:
	*	Built a collaboration network using artist data.
	*	Applied the Louvain method for community detection.
4. Statistical Tests:
	*	Conducted t-tests to compare popularity scores of single vs. multiple artists.
	*	Calculated effect size (Cohen’s d) to quantify differences.
5. Visualization:
	*	Popularity changes were visualized using box plots, bar charts, and network graphs.

## Results

### What did we find?
* Popularity Trends:
* Schlager music saw a steady increase in popularity after 2015, potentially linked to televised events.
### Artist Collaborations:
* Songs with multiple artists were significantly more popular than solo performances (p < 0.05, Cohen’s d = 0.85, large effect size).
### Network Analysis:
* Community detection revealed tightly-knit collaboration clusters within the Schlager genre.
### Event Impact:
* Major Schlager events boosted track popularity by 8-12% on average.

## Conclusion

### What do the results tell us?
1. Schlager music’s popularity is influenced by televised events, with noticeable spikes in streams after such occasions.
2. Collaborations between artists positively impact song popularity, with statistical evidence supporting the trend.
3. Community structure within the Schlager genre highlights the interconnected nature of artist collaborations.

## Acknowledgments

Thanks to:
* Course Team: For guidance and resources throughout the project.
* Spotify API: For providing access to music data.
* Group Members: For their collaboration and effort in bringing this project together.

## Contributing

We welcome contributions and discussions about our project. If you find any issues or have suggestions, feel free to open an issue or fork the repository.

References
* [Spotify API Documentation](https://developer.spotify.com/documentation/)
* [Louvain Community Detection](https://python-louvain.readthedocs.io/)
* [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)

## Screenshots

### Average Popularity of Schlager per Year
![Average Popularity of Schlager per Year](https://github.com/MartschiBratschi/FoundationsofCSS/blob/main/data/Bildschirmfoto%202025-01-23%20um%2015.16.33.png)

---

### Popularity Distribution: Single vs. Multiple Artists
![Popularity Distribution: Single vs Multiple Artists](https://github.com/MartschiBratschi/FoundationsofCSS/blob/main/data/Bildschirmfoto%202025-01-23%20um%2015.16.51.png)

---

### Artist Collaboration Network (Colored by Communities)
![Artist Collaboration Network](https://github.com/MartschiBratschi/FoundationsofCSS/blob/main/data/Bildschirmfoto%202025-01-23%20um%2015.16.17.png)

---

### Popularity Change (%) After Events
![Popularity Change After Events](https://github.com/MartschiBratschi/FoundationsofCSS/blob/main/data/Bildschirmfoto%202025-01-23%20um%2015.15.59.png)
