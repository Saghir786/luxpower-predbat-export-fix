## Update — August 2026: PredBat control problems after previously working correctly

Several months after the original Grid Sell Back issue was resolved, I had another
problem where PredBat appeared to be planning correctly but manual charge/export
overrides did not initially appear to be controlling the LuxPower inverter.

This turned out to be a useful reminder not to assume that a PredBat planning
problem and an inverter-control problem are the same thing.

### Symptoms

PredBat was:

- running normally
- generating valid plans
- receiving Agile tariff data
- receiving battery/PV/load data
- accepting Manual Charge and Manual Export overrides

However, it initially appeared that the corresponding inverter actions were not
being performed.

### Check the Lux entities independently

Before changing PredBat configuration, test the underlying Home Assistant entities
directly and verify the result on the physical inverter.

For my installation the working percentage controls are:

    number.lux_ac_charge_power
    number.lux_forced_discharge_power

These correspond to the LuxPower AC Charge Power Rate (%) and Forced Discharge
Power Rate (%) controls.

The corresponding PredBat mappings are:

    charge_rate_percent:
      - number.lux_ac_charge_power

    discharge_rate_percent:
      - number.lux_forced_discharge_power

Changing these entities directly in Home Assistant was confirmed to change the
settings on the inverter.

### Broken discharge target SOC entity

PredBat also logged:

    Trying to write 15 to discharge_target_soc didn't complete got 0.0
    Inverter 0 write to discharge_target_soc failed

The configured entity was:

    number.lux_forced_discharge_soc_limit

Direct testing from Home Assistant showed that this entity was not functioning as
a reliable writable control.

For my installation I therefore stopped advertising this capability to PredBat:

    has_target_soc: false

and removed/commented the discharge target mapping:

    # discharge_target_soc:
    #   - number.lux_forced_discharge_soc_limit

Do not blindly copy this change: first test whether the equivalent entity on your
own LuxPower/Home Assistant installation is writable.

### Check for stale entity names

My older configuration also referenced:

    switch.lux_grid_export

This entity no longer existed in Home Assistant.

The actual Forced Discharge control was:

    switch.lux_forced_discharge

and this was independently verified using Home Assistant:

    switch.turn_on
    switch.turn_off

Both operations correctly enabled/disabled Forced Discharge on the physical
inverter.

The working discharge service was therefore simplified to:

    discharge_start_service:
      - service: switch.turn_off
        entity_id: switch.lux_fast_zero_export

      - service: switch.turn_on
        entity_id: switch.lux_forced_discharge

    discharge_stop_service:
      - service: switch.turn_off
        entity_id: switch.lux_forced_discharge

### Manual PredBat overrides may not appear instantaneous

Another source of confusion was expecting Manual Charge or Manual Export to behave
like an immediate inverter command.

PredBat first incorporates the override into its optimisation and regenerates the
plan before applying the resulting inverter settings.

Therefore allow the PredBat calculation cycle to complete before concluding that
a manual override has failed.

### Final verification

After making the above changes I left PredBat running autonomously.

PredBat subsequently scheduled a forced export window of approximately:

    17:45 - 19:01

The LuxPower inverter automatically showed:

    Forced Discharge Enable = Enable
    Forced Discharge Power Rate = 100%

During the window the observed power flow was approximately:

    Battery discharge: 3155 W
    PV generation:      184 W
    House consumption:  230 W
    Grid export:        2779 W

After the export window ended, the inverter automatically returned to normal
demand/self-consumption operation and grid export stopped.

This confirmed the complete control path:

    PredBat plan
        -> Home Assistant
        -> LuxPower controls
        -> Forced Discharge
        -> physical grid export
        -> automatic return to normal operation

### Main lesson

If a previously working PredBat/LuxPower installation stops behaving correctly,
do not immediately assume PredBat's optimiser is broken.

Check each layer independently:

1. Confirm PredBat has a valid plan and zero configuration errors.
2. Confirm the expected charge/export slot exists in the plan.
3. Allow manual overrides time to trigger a plan recalculation.
4. Check PredBat logs for failed inverter writes.
5. Test the referenced Home Assistant entities directly.
6. Confirm the change appears on the physical LuxPower inverter.
7. Check that entity names have not changed or disappeared following integration
   updates.
8. Only then change the PredBat inverter configuration.

A Home Assistant entity existing as a `number` or `switch` does not necessarily
prove that it is currently a functioning writable inverter control.