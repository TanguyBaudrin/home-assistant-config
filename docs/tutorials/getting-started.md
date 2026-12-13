# Tutorial: Add Your First Automation

In this tutorial, we will add an automation that turns the garage light on when motion is detected, using the built-in `motion_light` blueprint. When you finish, you will have a working, validated automation and you will know the edit → validate → reload loop used for every change in this repository.

## Before you begin

- [ ] `mise` is installed and `mise install` has been run (see [Tooling reference](../reference/tooling.md)).
- [ ] A motion sensor and a light exist in the garage area of your Home Assistant instance.

## Step 1: Understand the layout

Automations live in `automations/`, split by room. The garage automations are in `automations/garage/lights.yaml`, whose first automation already uses the motion-light pattern.

Open that file and notice how the raw automations have the same shape: `id`, `alias`, `description`, `trigger`, `condition`, `action`, and `mode`. The blueprint-based entry only carries `id`, `alias`, `description`, and `use_blueprint` — the blueprint supplies the rest.

The output should look something like:

```yaml
- id: '1699802530095'
  alias: Garage - Lumières - Allumage automatique sur détection de mouvement
  description: >-
    Cette automatisation allume automatiquement les lampes du garage dès qu’un
    mouvement est détecté...
  use_blueprint:
    path: homeassistant/motion_light.yaml
    ...
```

## Step 2: Add a new automation

Append a second automation to the same file, reusing the blueprint:

```yaml
- id: 'motion_light_exemple'
  alias: Garage - Lumières - Allumage sur mouvement (exemple)
  description: Allume la lumière du garage sur détection de mouvement.
  use_blueprint:
    path: homeassistant/motion_light.yaml
    input:
      motion_entity: binary_sensor.motion_sensor_motion_detection_2
      light_target:
        area_id: garage
      no_motion_wait: 900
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

The underlying Docker command deliberately passes no `-it` flag so it works in CI as well as interactively. The check should end with `Successful config`.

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
