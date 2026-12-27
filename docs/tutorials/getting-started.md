# Tutorial: Add Your First Automation

In this tutorial, we will add an automation that turns the kitchen light on when motion is detected, using the built-in `motion_light` blueprint. When you finish, you will have a working, validated automation and you will know the edit → validate → reload loop used for every change in this repository.

## Before you begin

- [ ] `mise` is installed and `mise install` has been run (see [Tooling reference](../reference/tooling.md)).
- [ ] A motion sensor and a light exist in the kitchen area of your Home Assistant instance.

## Step 1: Understand the layout

Automations live in `automations/`, split by room. The kitchen light automations are in `automations/kitchen/lights.yaml`; they currently switch the kitchen wall switch on/off from a presence sensor, as a raw automation. The motion-light blueprint pattern itself is used in `automations/garage/lights.yaml` — that is the pattern we will add for the kitchen.

Open `automations/kitchen/lights.yaml` and notice how each automation has the same shape: `id`, `alias`, `description`, `trigger`, `condition`, `action`, and `mode`.

The current kitchen automation looks like:

```yaml
- id: '1699796906579'
  alias: Cuisine - Lumières - Allumage automatique en cas de mouvement
  description: |
    Cette automatisation allume l'interrupteur mural de la cuisine lors d'une détection
    de mouvement et l'éteint automatiquement après 10 minutes d'inactivité...
  trigger:
    - platform: state
      entity_id: binary_sensor.presence_sensor_fp2_d3fe_presence_dans_le_canape
      to: 'occupied'
  condition: []
  action:
    - service: switch.turn_on
      target:
        entity_id: switch.interupteur_mural_lumieres
    # ...
  mode: restart
```

## Step 2: Add a new automation

Append a new automation to the same file, using the `motion_light` blueprint as in the garage example:

```yaml
- id: 'motion_light_exemple'
  alias: Cuisine - Lumières - Allumage sur mouvement (exemple)
  description: Allume la lumière de la cuisine sur détection de mouvement.
  use_blueprint:
    path: homeassistant/motion_light.yaml
    input:
      motion_entity: binary_sensor.motion_sensor_motion_detection
      light_target:
        area_id: cuisine
      no_motion_wait: 900
  mode: single
```

Notice that the blueprint does most of the work — we only supply the sensor, the target, and how long to wait after motion stops.

## Step 3: Validate the YAML

Run the strict syntax check:

```bash
mise run validate
```

If yamllint reports errors, fix them before continuing.

## Step 4: Check the Home Assistant configuration

Run the configuration check (this uses Docker, so it does not touch your running instance):

```bash
mise run ha-check
```

The check should end with `Successful config`. Note that the underlying Docker command deliberately omits `-it` so it also works in non-interactive environments (see [Validate, lint, and test](../how-to/validate-and-test.md)).

## Step 5: Reload and watch the logs

Reload automations so the running instance picks up the change:

```bash
ha core reload
```

Then trigger your motion sensor and confirm the light turns on. Stream the logs to catch errors:

```bash
mise run ha-logs
```

## What you've built

You have added a reusable, blueprint-based automation and completed the full edit → validate → reload loop. You now know how to extend any room file in this repository safely.

## Next steps

- [How to write automations](../how-to/automation-best-practices.md) — the required fields and modes
- [How to validate, lint, and test](../how-to/validate-and-test.md) — the full toolchain
- [YAML & style guide reference](../reference/yaml-style-guide.md) — naming and formatting rules
