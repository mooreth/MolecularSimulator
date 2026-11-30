# Force-driven motors

Force-driven motors apply forces to LAMMPS atom groups using `fix addforce`. Unlike the `linear` and `rotate` motor modes, which use `fix move` to prescribe a trajectory, force motors let the atoms respond dynamically to the applied force and the active interatomic potential.

## Configuration

A force motor is configured in `IMD_client/config.toml`:

```toml
[motors.motor1]
group = "motor1"
fix_id = "push_x"
motion = "force"
force = 60.0
force_units = "nN"
axis = [1.0, 0.0, 0.0]
forward_key = "w"
stop_key = "e"
reverse_key = "r"
```

- `group` is the exported LAMMPS group receiving the force.
- `fix_id` must be unique across all configured motors.
- `motion` must be `"force"`.
- `force` is the total force applied to the complete group, in nanonewtons (nN), not force per atom.
- `force_units` is currently `"nN"`.
- `axis` is a global LAMMPS XYZ direction and is normalized by the configuration loader.
- Forward applies force along the positive axis, reverse applies force along the negative axis, and stop removes that motor's active force fix.

For LAMMPS `units metal`, the controller uses the conversion:

\[
1\ \mathrm{nN} = 0.6242\ \mathrm{eV/\mathring{A}}
\]

The total group force is divided evenly by the number of atoms in the configured group before the corresponding `fix addforce` command is issued. The actual atomic response depends on the molecular geometry, force field, constraints, and other active fixes.

## Multiple force motors on one atom group

Multiple force motors may intentionally reference the same LAMMPS group. For example, three motors can apply forces along perpendicular X, Y, and Z axes to the same molecule. Each motor must have a distinct `fix_id`. LAMMPS permits multiple `fix addforce` fixes on the same atoms and sums their force contributions.

This does **not** mean the atoms should be integrated multiple times. Every atom must be advanced by exactly one time-integration fix. If `motor1`, `motor2`, and `motor3` are aliases for the same 60-atom C60 molecule, the simulation input can use one of those group names for a single integrator:

```lammps
fix integrate_C60 motor1 nve
```

Do not add `fix integrate_motor1 motor1 nve`, `fix integrate_motor2 motor2 nve`, and `fix integrate_motor3 motor3 nve` when all three groups contain the same atoms. LAMMPS will warn that atoms are time integrated more than once, and the simulation will be incorrect.

The supplied example's `free` group contains atoms outside all exported motor/anchor groups, so it is integrated separately:

```lammps
fix integrate_free free nve
fix integrate_C60 motor1 nve
```

## Tested three-axis C60 configuration

The current test configuration has three SAMSON/LAMMPS group names—`motor1`, `motor2`, and `motor3`—each containing the same 60 atom IDs (241–300). They are aliases for the same C60 molecule, not three separate molecules.

| Motor | Axis | Forward | Stop | Reverse | Configured group force |
|---|---|---|---|---|---:|
| `motor1` | +X | W | E | R | 60 nN |
| `motor2` | +Y | T | Y | U | 60 nN |
| `motor3` | +Z | P | O | I | 60 nN |

The three perpendicular forces can be active simultaneously. With all three set to 60 nN, the ideal vector resultant is approximately 103.9 nN. This is the vector sum of the configured group forces; it is not a claim about the net force on any individual atom after all other interactions and constraints are considered.

The configuration and simulation input are a working research test, not a validated physical actuator model. The user observed stable C60 behavior in the AIREBO carbon test after correcting the pair-coefficient mapping to `pair_coeff * * CH.airebo C C` for the two carbon atom types in the data file.

## Force motors versus prescribed-motion motors

- `linear` and `rotate` motors issue LAMMPS `fix move` commands. These prescribe atom trajectories; do not also integrate those same atoms with NVE.
- `force` motors issue `fix addforce` commands. Their atoms must be time-integrated exactly once, typically with `fix nve` in the supplied example.
- Do not treat multiple overlapping `fix move` commands as independent actuators. Shared groups are supported for force motors because their force contributions add.

See [CONFIGURATION.md](CONFIGURATION.md) and [MULTI_MOTOR_SETUP.md](MULTI_MOTOR_SETUP.md) for the broader motor configuration and setup workflow.
