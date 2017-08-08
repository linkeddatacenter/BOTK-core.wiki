This gateway processes the file examples/input/sample5.csv file (from an Aberdeen data source) to extract just Local Business (site) information. This file exports lot of statistics.

The sites in the file can be duplicated so the resulting rdf data field will contain duplicate data (do not worry, importing in a graph db will automatically join identical information).

See [google docs table](https://docs.google.com/a/e-artspace.com/spreadsheets/d/1Tk9n8rc0zco1N1tkXleVglwmOg1_3WhC_8rEAQjzimA/edit?usp=sharing) for an overview of all fields available (require LinkedData.Center authentication)
