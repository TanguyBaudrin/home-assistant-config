# About the Canicule Cover Strategy

## Background

During a heatwave, the goal is **passive cooling**: keep the heat out while the sun is up, and let the house cool down when the outside air is cooler. The house faces this problem with two template binary sensors and a set of sun-tracking cover automations.

## The canicule mode

[`binary_sensor.mode_canicule`](../../templates.yaml) is ON when *any* of the following holds:

- the manual override `input_boolean.canicule_forcee` is ON, or
- the outdoor temperature is ≥ 30 °C, or
- the indoor average temperature (`sensor.temperature_moyenne_de_la_maison`) is ≥ 26 °C.

The manual override exists because the weather forecast does not always reflect what the house actually experiences. It is reset every night when [`binary_sensor.mode_jour`](../../templates.yaml) turns off, so a forced canicule only ever applies to the day it was set.

The day mode `binary_sensor.mode_jour` is ON between the house wake-up time and `min(next_dusk, 22:00)`. The cover automations only run while both modes are active.

## Why sun azimuth and elevation

Rather than a fixed clock schedule, the automations in [`automations/global/heatwave.yaml`](../../automations/global/heatwave.yaml) use the sun's **azimuth** (compass direction) and **elevation** to decide which cover to close. Each facade is protected only while the sun actually shines on it:

| Target | Azimuth window | Elevation | Action |
| ------ | -------------- | --------- | ------ |
| Volet est (`cover.cuisine`) | 60° – 190° | > 10° | Close |
| Velux est (`cover.cover_est`) | 60° – 130° | > 10° | Set position 10% |
| Volet ouest (`cover.salle_a_manger_grand`) | 230° – 310° | > 10° | Close |
| Velux ouest (`cover.cover_ouest`) | 160° – 310° | > 10° | Set position 10% |
| Volet sud (`cover.salle_a_manger_petit`) | 140° – 220° | > 20° | Close fully |

The reuse logic reopens the covers once the sun's azimuth has moved beyond the facade's exposure window **and** the outdoor temperature is below 34 °C: shutters are opened fully, while the velux groups (east and west) are restored to ~60 % position for a little light without full exposure.

## Design rationale

- **Heat in, not light out** — the strategy trades light for cool. The velux drop to 10 % instead of fully closing to keep rooms usable; the shutters close fully.
- **No hardcoded clock** — sun angles adapt automatically to the season, unlike a fixed afternoon schedule.
- **Safety margins** — elevation gates (e.g. elevation > 10) avoid closing covers at sunrise/sunset when the sun is weak.

## Trade-offs

- Sun-angle thresholds were tuned by observation (see the git history of `heatwave.yaml`); they are approximations of when the sun actually hits each window.
- Forcing canicule manually lasts only one day by design — it must be re-armed each morning, which is intentional to prevent it from being forgotten on.

## Further reading

- [How to validate the configuration](../how-to/validate-and-test.md)
- [The override helper reference](../reference/yaml-style-guide.md)
