# borno-corridor-gpr-screening

QGIS screening of road corridors in Borno State, Nigeria. The project overlays two separate layers:

1. **Incident exposure:** reported events (ACLED) near road corridors.
2. **GPR-condition difficulty:** soil texture (SoilGrids) and rainfall, which affect how well ground-penetrating radar can work.

**Status:** work in progress (methods and outputs to follow).

## Important limitations

- This is a screening method. It is not validated against GPR field data.
- ACLED data shows reported events, not the locations of buried hazards.
- SoilGrids is a coarse global product, and rainfall is only a proxy for soil moisture.
- It must not be used to declare any road safe or unsafe.

Data sources are listed in [docs/data_sources.md](docs/data_sources.md).
