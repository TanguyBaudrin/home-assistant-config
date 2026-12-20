# Tutorial: Add Your First Automation

In this tutorial, we will add an automation that turns the garage lights on when motion is detected, using the built-in `motion_light` blueprint. When you finish, you will have a working, validated automation and you will know the edit → validate → reload loop used for every change in this repository.

## Before you begin

- [ ] `mise` is installed and `mise install` has been run (see [Tooling reference](../reference/tooling.md)).
- [ ] A motion sensor and the garage lights exist in your Home Assistant instance.

## Step 1: Understand the layout

Automations live in `automations/`, split by room. The garage automations are in `automations/garage/lights.yaml`, which already uses the motion-light blueprint.

Open that file and notice the shape of the first automation: `id`, `alias`, `description`, and `use_blueprint` (a blueprint-based automation delegates `trigger`/`condition`/`action` to the blueprint):

```yaml
- id: '1699802530095'
  alias: Garage - Lumières - Allumage automatique sur détection de mouvement
  description: >-
    Cette automatisation allume automatiquement les lampes du garage dès qu'un
    mouvement est détecté par le capteur spécifique et les éteint après trois
    minutes sans détection.
  use_blueprint:
    path: homeassistant/motion_light.yaml
    input:
      motion_entity: binary_sensor.motion_sensor_motion_detection_2
      light_target:
        device_id:
        - 685cca589003fea87012385c34573ea8
        - 8855561d2919d86e2b6523cc86983ee2
      no_motion_wait: 180
```

Hand-written automations (like the other two in the same file) follow the full
`id`, `alias`, `description`, `trigger`, `condition`, `action`, `mode` shape
instead.

## Step 2: Add a new automation

Append a second motion-light automation to the same file, reusing the blueprint
and your own sensor/target (the example below reuses the garage motion sensor
and the garage area, with a longer wait):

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
      no_motion_wait: 300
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

The check should end with `Successful config`.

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
