# Victoria Road Safety Data Explorer

A D3.js data story for exploring when and where crashes occur in Victoria and how crash severity varies with lighting, speed zones, road conditions, vehicles and people.

```mermaid
flowchart LR
    A["Accident, Person and Vehicle CSVs"] --> B["pandas preprocessing"]
    A --> C["Jupyter exploratory analysis"]
    B --> D["Three processed CSVs joined by ACCIDENT_NO"]
    D --> E["D3.js charts and interactive views"]
```

## Explore the analysis

- [Finaleda.ipynb](Finaleda.ipynb) investigates temporal patterns, crash severity, lighting, speed zones and relationships across the three tables.
- [preprocess.py](preprocess.py) removes duplicate rows, derives time fields, maps severity labels and writes the three CSVs consumed by the browser.
- [index.html](index.html), [main.js](main.js), [main.css](main.css) and [d3.min.js](d3.min.js) implement the static data story.

## Local preview

Download the Accident, Person and Vehicle tables. In a disposable preview copy, place them under `data/` as `accident.csv`, `person.csv` and `vehicle.csv`. The EDA notebook uses capitalised file names in its working directory.

```sh
python -m pip install pandas
python preprocess.py
```

The HTML references a directory layout that differs from the checkout. For a browser preview, copy the tracked assets into the paths expected by the HTML, leaving the tracked files in place.

| Tracked file | Preview path |
| --- | --- |
| `d3.min.js` | `libs/d3/d3.min.js` |
| `main.css` | `styles/main.css` |
| `main.js` | `scripts/main.js` |

Start `python -m http.server 8000` in the preview copy and open `http://localhost:8000/`. Serving over HTTP lets D3 fetch the processed CSVs. This repository does not bundle the inputs.

## Data credit and interpretation

The data comes from the Victorian Department of Transport and Planning. Consult the publisher's dataset page for the current files, attribution and licence terms. Counts across the three tables describe different units, including crashes, people and vehicles. Comparisons by time or conditions are descriptive. [Victoria Road Crash Data](https://opendata.transport.vic.gov.au/dataset/victoria-road-crash-data)

*Heriot-Watt University data visualisation project. The application retains the original group attribution.*
