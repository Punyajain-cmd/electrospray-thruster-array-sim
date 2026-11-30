# electrospray-thruster-array-sim
This Repo is all about electric propulsion specifically to electrospray. We are calculating the thrust produce and using electric field solver to solve for the 3D electric field profile. So that one can optimize the geometry of the array and can come up with the optimum design in very fast and iterative manner rather going through a slow cycle of experimenting and then designing.
Currently, the Repo is only about Electrospray(Liquid metal electric Propulsion), but soon will be adding FEEP as well


## Demo

Array firing sequence from the existing simulator plots:

![Electrospray array firing sequence](firing_sequence.gif)

A longer orbit-transfer animation is in [`orbit_transfer.gif`](orbit_transfer.gif) (large file, not embedded here).

## Quick start

```bash
pip install numpy scipy matplotlib seaborn pyamg scikit-image
python test_suite.py              # self-test of the simulator modules
python examples_run.py            # single-emitter examples
python optimization_multi.py      # multi-parameter array optimisation
python electric_field_solver_2d.py
```

Run the scripts from the repo folder; the modules import each other by file name.

## Main modules

| Area | Files |
|---|---|
| Emitter physics and propellants | `electrospray_simulator.py`, `physics.py`, `advanced_physics.py`, `ionic_liquids.py`, `config.py` |
| Electric-field solvers (2D / 3D) | `electric_field_solver_2d.py`, `2D_Electric_field_solver.py`, `simple_3d_solver.py`, `3D_Electric_Solver.py`, `3D_complete_electric_field_solver.py`, `3D_ELECTRIC_FIELD_COUPLING.py` |
| Array geometry optimisation | `optimization_multi.py`, `multi_parameter_optimization.py`, `advanced_optimization_part1.py`, `master_refinement.py` |
| Thruster subsystems | `flow_system.py`, `neutralization.py`, `lifetime_model.py`, `transient_dynamics.py` |
| Spacecraft dynamics | `orbital_dynamics_part2.py`, `complete_enhanced_system_v4.py` |
| Validation, examples, plots | `experimental_validation.py`, `test_suite.py`, `examples_run.py`, `Electrospray_Examples.py`, `electrospray_visualization.py` |

## Documentation

[`QUICKSTART.md`](QUICKSTART.md) · [`COMPLETE_SYSTEM_GUIDE.md`](COMPLETE_SYSTEM_GUIDE.md) · [`COMPREHENSIVE_METHODOLOGY.md`](COMPREHENSIVE_METHODOLOGY.md) · [`INTEGRATION_GUIDE.md`](INTEGRATION_GUIDE.md) · [`MASTER_FILE_CATALOG.md`](MASTER_FILE_CATALOG.md) · [`IMPROVEMENTS.md`](IMPROVEMENTS.md) · [`Electrospray_Technical_Presentation (2).pdf`](<Electrospray_Technical_Presentation (2).pdf>)

## Author

Punya Malaiya Jain, IIT Madras · https://punya-personal-site.vercel.app


## License

MIT License, see [`LICENSE`](LICENSE). © 2026 Punya Malaiya Jain.
